---
title: "Recovering FortiOS /bin/init from a VMware memory snapshot"
description: "I needed the FortiOS 7.6.6 executable for fuzzing research. A VMware snapshot gave me 24,095 cached pages, two convincing ELF headers, and one reconstruction that matched the guest."
pubDate: 2026-04-27
tags: [fortios, memory-forensics, reverse-engineering]
---

My page-cache extractor produced a file of exactly the right size. Every byte in it was zero.

```text
[*] collected 24095 page pointers (expected ~24095)
[*] populated 0/24095 pages
```

I was working on FortiGate-VM64, FortiOS 7.6.6 build 3652. I wanted to fuzz parts of FortiOS, and first I needed to see the code I’d be feeding inputs to. Several programs on this image resolved to `/bin/init`. Getting that executable into a disassembler would let me inspect the code and choose a fuzzing target.

In my April 2026 tests, FortiCrack got me through the outer firmware layer. I still had an encrypted `rootfs.gz`. The RandoriSec and noways-io tools I tried didn’t recover the inner filesystem on this build. Meanwhile, the VMware guest had already booted. It had access to the executable I wanted. [FortiCrack](https://github.com/BishopFox/forticrack) · [RandoriSec’s rootfs tool](https://github.com/randorisec/decrypt-fortigate-rootfs) · [noways-io’s fortigate-crypto](https://github.com/noways-io/fortigate-crypto)

Before suspending the guest, I asked FortiGate to hash the file by pathname:

```text
diagnose sys filesystem hash sha256 file /bin/init
```

I saved the result, suspended the VM in VMware, and worked from its 2 GiB `.vmem` file. The guest digest gave me a useful degree of freedom: I could try several interpretations of that memory and check the output without trusting any of them in advance.

## What happened to the hash scan?

The first idea was to search for the file directly. I had an approximate size from the FortiGate directory listing and offsets in the snapshot where I’d found recognizable FortiOS strings. My scanner tried candidate starting pages in that region, took a file-sized window at each one, and calculated its SHA-256. On a match it would save the window to disk.

Looking at the script now, there’s a problem before fragmentation even enters the picture. The listing gave the size in KiB. The script tried several lengths around that figure, but none was **98,691,816 bytes**, the exact length I later recovered from the inode. SHA-256 covers the last byte as surely as the first. A window that began at the right address and ran a little too long would still be rejected.

I also tried to narrow the search using the executable itself. That scanner looked for a 64-bit x86 ELF header, then required an interpreter string and a FortiOS version string in the following 4 MiB. Its recorded run said:

```text
[*] scanning ELF candidates with FortiOS fingerprint...
[*] 0 ELF candidates pass fingerprint
[*] hash-checking each candidate against target...

[!] No contiguous hit among ELF candidates.
```

Zero candidates reached the hash check. There were plenty of ELF headers in the capture, as I would shortly discover. The filter had asked a fairly specific question about the four megabytes of *physical RAM* following each header. I had no good reason to expect that stretch of RAM to preserve four megabytes of file layout.

## Four entries named `init`

Linux already had a way to describe a file whose pages were scattered around memory. Its page cache associated each cached page with a position in the file. To use that information I first had to find the kernel object for the particular `init` I wanted.

A search for the null-terminated string `init` gave me 4,273 hits. Most could be discarded by inspecting the surrounding fields. A directory entry for that short name should record a name length of four and have plausible kernel pointers to its parent and inode. Four candidates survived:

```text
'init\0' candidates: 4273

Dentries with name_len=4 'init': 4
```

Reading the inode mode made the list more interesting. One `init` was a directory. One was a symlink. The remaining two were both regular files, down to the same recorded permissions. Had I taken the first regular file named `init`, I would have followed the wrong one.

| Regular-file candidate | Inode size |
|---|---:|
| A | 19,504 bytes |
| B | 98,691,816 bytes |

Candidate B fit the size I’d seen in the guest. Its page-cache mapping also had a back-pointer to B’s inode, a useful check that I was reading the intended structures. At this point the evidence supported a fairly narrow claim: I had found a regular file named `init`, of the expected size, with a consistent mapping. I still had the guest’s pathname-based digest to establish whether its contents were the ones I wanted.

The inode reported 24,095 cached pages. The radix tree under its mapping yielded 24,095 page descriptors. The number fit the file exactly: 24,094 full 4 KiB pages, followed by 2,792 bytes in the final page.

That was where the zero-filled output came from. I’d found the entries and their file indices, but the tree held pointers to kernel **page descriptors**. A descriptor is metadata about a physical page. Reading bytes at the descriptor’s address gives you that metadata; it doesn’t give you the corresponding 4 KiB of executable. My translation from descriptor address to physical page number put every source read outside the capture. The extractor skipped them all and wrote the buffer it had allocated before the walk.

## Every page was in range

I needed one observation that connected a descriptor to a known physical page. The tree supplied the descriptor for **file index zero**. If I could identify the first page of `/bin/init` in the capture, I could use the pair to calculate the base of the kernel’s page-descriptor array for this snapshot.

I went back to the ELF headers. This time I checked page-aligned headers and looked for the interpreter in the first page alone. Several qualified. One was at physical offset `0x5f815000`. It had the ELF magic, the right architecture, and the expected interpreter. Pairing it with the descriptor for file index zero produced a candidate array base. I applied that base to the complete set of descriptors:

```text
vbase=0xfffff791c02421c0  valid_pfns=24095/24095  invalid=0
  -> ALL valid, reconstructing...
```

Its SHA-256 was wrong.

The difference between this run and the zero-filled one was real. This time the extractor had read 24,095 pages and assembled 98,691,816 bytes. But all 24,095 source addresses depended on the same initial choice. Changing the base shifted the whole set of calculated page numbers together. As long as the shifted addresses stayed inside the capture, the range check passed every one of them.

The hash rejected the reconstruction. It couldn’t tell me whether I’d chosen the wrong first page, misread the tree, or made another mistake in the translation. The first-page assumption was cheap to inspect: I had the header bytes in front of me.

## A 338 KiB clue in a 94 MiB search

I printed the ELF program headers at `0x5f815000`. This entry had the furthest-reaching loadable segment:

```text
ph[5] type=0x1 offset=0x52150 vaddr=0x52150 filesz=0x27b4
```

For this question, the interesting fields were `offset` and `filesz`. Adding them gives the file offset immediately after the segment:

```text
0x52150 + 0x27b4 = 0x54904
```

About **338 KiB**. The inode said **94.1 MiB**. An ELF can carry data after its last loadable segment, so the header didn’t give me an exact file length. Still, treating this page as the head of `/bin/init` meant accepting that nearly the entire 94 MiB file lay beyond its loadable segments. That made it worth checking what the other headers said.

This was something I could ask of each candidate using only the program headers. A segment’s eventual location in physical RAM didn’t matter. The `p_offset` and `p_filesz` fields described its extent in the original file. For each page-aligned ELF I examined, I took the largest `p_offset + p_filesz` across its loadable segments and kept candidates extending beyond 50 MiB. Fifty was a coarse filter for a roughly 94 MiB target. On this capture, it was enough:

```text
Large ELFs (>50MB by program headers):
  phys=0x6889c000  computed_size=98,689,544 (94.1MB)
```

One header survived. Its last loadable segment ended **2,272 bytes** before the inode’s end of file. I kept the inode’s exact length for the extraction. The segment extent had served its purpose: it gave me a reason to try this particular physical page as the start of `/bin/init`.

## The recovered file

I paired `0x6889c000` with the radix-tree descriptor for file index zero and recalculated the descriptor-array base. From there the extractor translated each descriptor, read the corresponding page from the VMware image, and wrote it at the offset given by its file index. For the last page it kept only the 2,792 bytes belonging to the file.

```text
[*] populated 24095/24095 pages, 0 out-of-range
```

I ran the extractor again against the same saved snapshot and wrote a separate output. Both runs produced the same 98,691,816-byte file. All of its pages had been present in this capture.

The independent check came from the guest. In the successful run below, `target` is the value FortiGate reported for `/bin/init` before suspension. `reconstructed` is the digest calculated over the bytes recovered on the host.

```text
[*] reconstructed: 96dca696760e7874d7b089421ad8af55a0ebd9f9aa48cffe5a6b7ea3209d7eff
[*] target:        96dca696760e7874d7b089421ad8af55a0ebd9f9aa48cffe5a6b7ea3209d7eff
```
