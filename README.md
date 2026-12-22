# IA-16 GCC 6.3.0 (2026-06-12 build)

GCC, libi86 and newlib packages for segmented 16-bit x86, built by TK Chia for
Ubuntu 24.04 (amd64) in the `tkchia/build-ia16` Launchpad PPA.

Release `2026-06-12` holds the files byte for byte as the PPA served them, so
every sha256 below is the one recompile-toolchains pins for
`ia16-gcc-6.3.0-20260612`. Only the names differ: GitHub does not accept `~` in
an asset name, so `~noble` is `.noble`.

| Asset | Upstream URL | sha256 | Bytes |
|---|---|---|---|
| `gcc-ia16-elf_6.3.0-20260612.00-ppa260612104.noble_amd64.deb` | https://ppa.launchpadcontent.net/tkchia/build-ia16/ubuntu/pool/main/g/gcc-ia16-elf/gcc-ia16-elf_6.3.0-20260612.00-ppa260612104~noble_amd64.deb | `4a23a16d38366398b9c540745ccc46537d152517f96a324cf69c3d71db67e62d` | 33,425,142 |
| `libi86-ia16-elf_20260727-stage1gcc6.3.0-20260612.00-binutils2.39-20260423.22-ppa260727151.noble_amd64.deb` | https://ppa.launchpadcontent.net/tkchia/build-ia16/ubuntu/pool/main/libi/libi86-ia16-elf/libi86-ia16-elf_20260727-stage1gcc6.3.0-20260612.00-binutils2.39-20260423.22-ppa260727151~noble_amd64.deb | `233605e2175b8a30446f9acc6cef5b610d3c65b8ce091e7495269aa142b0d14c` | 246,666 |
| `libnewlib-ia16-elf_2.4.0-20260316.15-stage1gcc6.3.0-20260612.00-binutils2.39-20260423.22-ppa260612104.noble_amd64.deb` | https://ppa.launchpadcontent.net/tkchia/build-ia16/ubuntu/pool/main/libn/libnewlib-ia16-elf/libnewlib-ia16-elf_2.4.0-20260316.15-stage1gcc6.3.0-20260612.00-binutils2.39-20260423.22-ppa260612104~noble_amd64.deb | `b6e88fbd5cd6cb40cebba748e6c39efb41f13b466ba71ebef77412bd2b81b0ba` | 14,981,624 |

## Source & provenance

- Retrieved 2026-11-10 from the upstream URLs above; each file's sha256 matched
  its pin. The PPA drops a build once a newer upload supersedes it, and all
  three URLs returned 404 by 2026-12-21.
- Source code: [gcc-ia16](https://gitlab.com/tkchia/gcc-ia16),
  [libi86](https://gitlab.com/tkchia/libi86) and
  [newlib-ia16](https://github.com/tkchia/newlib-ia16), the homepages the
  packages name.
- Licence: GPL compiler with runtime exceptions, and component terms; each
  package carries its own `usr/share/doc/<package>/copyright`.
- The matching binutils package (`2.39-20260423.22`) is still served by the PPA
  and is not copied here.
