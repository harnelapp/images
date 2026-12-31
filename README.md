# Harnel VM images

The files that Harnel's local Linux VMs start from, for ARM64 and x86_64. Each release holds files whose names carry a hash of their build; Harnel checks the SHA-256 of every file it downloads.

| File | What it is | Source |
|---|---|---|
| `kernel-<version>-*` | Linux kernel | [kernel.org](https://cdn.kernel.org/pub/linux/kernel/v6.x/) |
| `base-*.erofs` | Debian trixie, read-only | [snapshot.debian.org](https://snapshot.debian.org/archive/debian/20261201T000000Z/) |
| `passt-*` | User-mode network | `passt-*.tar.xz` in the same release |

Each part keeps its own licence. The Linux kernel is GPL-2.0, and passt is GPL-2.0-or-later and BSD-3-Clause.
