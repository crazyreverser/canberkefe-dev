---
title: "Same FortiOS build, two different init binaries"
description: "Two FortiOS 7.6.6 VM packages carried build number 3652. Their /bin/init files differed by 265,824 bytes. The boot manifests explained why both hashes checked out."
pubDate: 2026-12-11
tags: [fortios, firmware-analysis, memory-forensics]
---

I had two copies of `/bin/init` on my desk. One came from the memory of a running FortiGate VM. The other came out of a decrypted FortiOS root filesystem. Both sets of lab notes said **7.6.6, build 3652**. Before comparing the hashes I checked the file sizes. They were already 265,824 bytes apart.

That left me with a fairly expensive question. Did I need to go back through nearly 99 MB of reconstructed memory, or had I picked the wrong file to compare it with?

## What the VM remembered

The first copy came from the VMware distribution. Linux keeps file contents in physical memory in pages. Those pages can sit far apart, so the lab reconstruction used the page cache's file offsets to put them back in order. A readable ELF header would tell me something about the first page. It would tell me very little about the last one.

Fortunately the original lab notes included a SHA-256 digest reported by the running FortiGate for `/bin/init`. I rehashed the saved reconstruction. All 98,691,816 bytes produced the recorded digest. There was a second reference available on disk, too. The VMware boot partition carried a file called `hash_bin.sha256`, and its entry for that path agreed with the VM.

## What the archive contained

For the other copy, I went back to the saved decrypted archive. Inside the gzip stream was a CPIO filesystem, and inside that was `bin.tar.xz`. I read the `bin/init` member directly from the tar archive. That detail matters in a directory full of files with names like `init_FINAL`. It ties the measurement to a specific archive member.

This file was 98,425,992 bytes. Its SHA-256 matched the entry for `/bin/init` in the boot manifest alongside the unpacked cloud firmware. The package filename on that side of the lab contained three letters the shorthand in my notes had dropped: `ALI`.

| Firmware package, both build 3652 | Source of measured bytes | Bytes | SHA-256 prefix | Reference that matched |
| --- | --- | ---: | --- | --- |
| VM64 VMware OVF | Saved page-cache reconstruction | 98,691,816 | `96dca696760e` | VMware boot manifest and recorded VM digest |
| VM64_ALI | File inside the saved decrypted rootfs | 98,425,992 | `2cf91564de26` | Cloud image boot manifest |

The manifests settled the question I started with. Both recovered files matched the reference for their own package. Comparing them across packages would have made a good extraction look broken. Why the two executables differ internally is a separate question. A digest can't answer it.

## Where the public tools stand

Anyone looking into FortiOS decryption now has several places to start. Bishop Fox documented root filesystem encryption on earlier x86 releases. For 7.6.6 specifically, the fgx project lists five appliance models in its tested-firmware table, including four on build 3652. That makes the model column worth reading alongside the version. [Bishop Fox's research](https://bishopfox.com/blog/further-adventures-in-fortinet-decryption) · [fgx tested firmware](https://github.com/hackintoanetwork/fgx#tested-firmware)

Fortitool makes a distinction I appreciate as a reader. Its coverage table identifies which paths were checked against real firmware and which have synthetic round-trip tests. It places its 7.6.x rootfs implementation in the latter group. My measurements here concern two saved lab artifacts. I didn't benchmark either public tool on these packages. [Fortitool verification matrix](https://github.com/mosajjal/fortitool)

## The two reference values

For anyone comparing a lab copy, these are the full SHA-256 values for `/bin/init` in the two manifests I checked. They identify that individual file. They don't authenticate the distribution package or verify every other file in the archive.

```text
VM64 VMware OVF
96dca696760e7874d7b089421ad8af55a0ebd9f9aa48cffe5a6b7ea3209d7eff

VM64_ALI
2cf91564de26bcde7c7a9c4d24b0a76a9d98ae43fe8816ca0ab4df0798077427
```

If I handed another researcher a disassembly labeled only “FortiOS 7.6.6 build 3652,” they could spend an afternoon explaining differences I'd introduced by handing them the other VM package. The three letters in the filename belong in the lab notebook. So does the hash.
