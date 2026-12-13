# zpaq 7.15

zpaq is Matt Mahoney's journaling archiver. It compresses extremely well, keeps every version of what is added to an archive, and checks what it extracts. Version 7.15, of 2016-08-17, is its last release. Few systems ship it, so this repository keeps it, unchanged, and publishes ready-built programs of it for the systems that need one.

MageSuite's ControlMage uses it to archive each stage of a corpus once
nothing later reads it (`controlmage_archive_stage.py`). ControlMage's
installer installs it from this repository's latest release.

## What is here

- `zpaq.cpp`, `libzpaq.cpp`, `libzpaq.h`, `zpaq.pod`, `readme.txt`,
  `Makefile` and `COPYING` are unchanged from
  [github.com/zpaq/zpaq](https://github.com/zpaq/zpaq), commit
  9ab539f644e364f0d92e2918b90ce2534c75653f (2016-08-17). They are also
  kept in ControlMage, in `sources/zpaq-7.15/`.
- `.github/workflows/release.yml` builds the programs, tests each one, and
  publishes them as a release.

## The releases

Each release holds one archive per system. Each archive contains a folder
with `bin/zpaq` (`bin/zpaq.exe` on Windows), `COPYING`, this README and
`VERSION`:

| file | system | built with |
|---|---|---|
| `zpaq-linux-x86_64.tar.gz` | Linux, x86-64 | g++, static (runs on any distribution) |
| `zpaq-linux-aarch64.tar.gz` | Linux, 64-bit ARM | g++, static, `-DNOJIT` |
| `zpaq-macos-arm64.tar.gz` | macOS, Apple silicon | clang++, `-DNOJIT` |
| `zpaq-macos-x86_64.tar.gz` | macOS, Intel | clang++ |
| `zpaq-windows-x86_64.zip` | Windows, x86-64 | MSVC, static runtime |

Before it is published, every program is tested. It archives a folder,
extracts it again, and the result must be identical to the folder. Every
archive is published with its sha256.

On other systems (FreeBSD, OpenBSD, NetBSD, and other processors), build it
from source:

```bash
c++ -O3 -DNDEBUG -Dunix -pthread zpaq.cpp libzpaq.cpp -o zpaq
```

On a processor that is not x86-64, add `-DNOJIT`. ControlMage's installer
does this by itself where no release fits.

## Licence

zpaq is in the public domain. The part of `libzpaq.cpp` taken from
libdivsufsort-lite is under the MIT license, whose notice `COPYING` carries.
`COPYING` is in every release archive.

## Versions

The releases are tagged `7.15-N`: zpaq 7.15, published for the Nth time.
The source does not change between releases; only how it is built does.
A release is made by changing `RELEASE` to the next tag on main: the
workflow builds and tests every program, then creates the tag and the
release.
