# Third-Party Notices

This file covers both code vendored into this repository and third-party
runtime dependencies used by PodBuddy. Components that are not distributed
with official release archives (the NetEase API service) are marked
explicitly.

## iOpenPod (vendored subset)

The `src/iopenpod/` directory in this repository is a **trimmed subset** of
[iOpenPod](https://github.com/TheRealSavi/iOpenPod) by John Gibbons, used under
the MIT License.

Files under `src/iopenpod/` are copied from upstream with a small number of
deliberate modifications (each documented at the change site):

- `device/__init__.py` — rewritten to expose only the handful of entry points
  this project needs instead of importing the whole device layer.
- `device/scanner.py` — upstream file that was missing from the initial trimmed
  copy; restored with the macOS probe (`diskutil` + `ioreg`).
- `device/info.py` — `has_safe_device_profile()` now accepts a
  cross-generation USB PID when every variant shares one write profile, so an
  iPod whose `SysInfo` was cleared (e.g. by Rockbox) can still be activated.
  Recovery-mode PIDs are still rejected.
- `itunesdb_writer/mhbd_writer.py` — the written database version now follows
  the device capability table instead of `max(reference, capability)`. An old
  database written by another device/version (`0x75`) made Classic firmware
  ignore the playlist datasets; Classic expects `0x30`.
- `artworkdb_writer/art_extractor.py` — the per-format tag extractors now read
  through tinytag, with an ffmpeg fallback for containers tinytag does not
  parse; the ffmpeg lookup also checks Homebrew / MacPorts paths, because a
  GUI-launched `.app` inherits a minimal `PATH`.

These changes are part of the macOS port and the playlist-visibility fix; they
are listed here because the original notice described the vendored tree as
unmodified.

Vendored scope:
- `sqlitedb_writer/` — SQLite side databases for iPod nano 5/6/7
  (`Library.itdb`, `Locations.itdb`, `Dynamic.itdb`, `Extras.itdb`,
  `Genius.itdb`, `Locations.itdb.cbk`), copied from `a202424`.
- `itunesdb_shared/`, `itunesdb_parser/`, `itunesdb_writer/` — iTunesDB
  binary format read/write and HASH58/HASH72/HASHAB signing
- `artworkdb_shared/`, `artworkdb_parser/`, `artworkdb_writer/` — ArtworkDB
  and `.ithmb` cover-art encoding
- `device/` — subset: device model tables, capabilities, SysInfo parsing,
  HASH58 checksum wiring, and the FAT32-safe write path
  (`durability.py`, `write_guard.py`, `filesystem_profile.py`, `path_safety.py`)

Upstream commit this was trimmed from:
`a202424` (iOpenPod v1.68.1)

iOpenPod is licensed under the MIT License:

```
MIT License

Copyright (c) John Gibbons

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## wasmtime

PodBuddy uses [wasmtime](https://github.com/bytecodealliance/wasmtime) to run
the bundled `calcHashAB.wasm` for HASHAB database signing on iPod nano 6/7.
It is a runtime dependency and is included in the embedded Python environment
of desktop release archives.

wasmtime is licensed under the Apache License 2.0 with LLVM exceptions.
See https://github.com/bytecodealliance/wasmtime/blob/main/LICENSE for the
full text.

## tinytag

PodBuddy uses [tinytag](https://github.com/tinytag/tinytag) to read audio tags
and stream properties (MP3/ID3, FLAC/Vorbis comments, MP4 atoms, Ogg Vorbis,
Opus, WMA, AIFF). It is a runtime dependency and is included in the embedded
Python environment of desktop release archives.

Tags and artwork are **written** by the bundled ffmpeg (see the FFmpeg section
below), which runs as a separate process and copies the audio stream unchanged.
Containers tinytag does not parse (Monkey's Audio, WavPack, MusePack) are read
through ffmpeg as well.

tinytag is licensed under the MIT License:

```
MIT License

Copyright (c) 2014-2026 Tom Wallroth, Mat (mathiascode), et al.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## PyCryptodome

PodBuddy uses [PyCryptodome](https://github.com/Legrandin/pycryptodome) for the
AES operations used when deriving and applying the HASH58 key. It is a runtime
dependency and is included in the embedded Python environment of desktop
release archives.

PyCryptodome is distributed partly into the **public domain** (code originating
from PyCrypto) and partly under the **BSD 2-Clause license** (direct
PyCryptodome contributions). Its full license text follows below.

```
PyCryptodome license
====================

The source code in PyCryptodome is partially in the public domain
and partially released under the BSD 2-Clause license.

Public domain
-------------

All code originating from PyCrypto is free and unencumbered software
released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or
distribute this software, either in source code form or as a compiled
binary, for any purpose, commercial or non-commercial, and by any
means.

In jurisdictions that recognize copyright laws, the author or authors
of this software dedicate any and all copyright interest in the
software to the public domain. We make this dedication for the benefit
of the public at large and to the detriment of our heirs and
successors. We intend this dedication to be an overt act of
relinquishment in perpetuity of all present and future rights to this
software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

BSD 2-Clause license
--------------------

All direct contributions to PyCryptodome are released under the following
license. The copyright of each piece belongs to the respective author.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

## FFmpeg (bundled in release archives)

[FFmpeg](https://ffmpeg.org/) converts formats the iPod does not play natively.
Official release archives contain an `ffmpeg` executable at
`PodBuddy.app/Contents/Resources/ffmpeg`, built from **unmodified FFmpeg 9.1
source** with the configure line recorded in `tools/build_ffmpeg.py`.

**License: LGPL-2.1-or-later.** The build is deliberately *not* configured with
`--enable-gpl`, and no GPL-only component (x264, x265, libmp3lame, …) is
included. To verify or rebuild:

```bash
uv run python tools/build_ffmpeg.py --force   # ~10 min, produces a universal binary
./PodBuddy.app/Contents/Resources/ffmpeg -L   # prints the licence
```

FFmpeg source: <https://github.com/FFmpeg/FFmpeg/tree/n9.1> (tag `n9.1`), also
available as a tarball from <https://ffmpeg.org/releases/>. The complete
corresponding source for the bundled binary is that upstream release plus the
configure flags in `tools/build_ffmpeg.py`.

**How PodBuddy relates to it.** PodBuddy executes ffmpeg as a **separate
program** and communicates through command-line arguments and files. It does not
link against FFmpeg libraries, so the two are separate works; the proprietary license of
this project is unaffected, and FFmpeg's LGPL does not extend to PodBuddy's own
code. The bundled binary is distributed as an independent LGPL work, with the
licence text below and the source location above.

Only these components are compiled in: the `file` protocol; demuxers for flac,
wav, aiff, ape, wavpack, tta, dsf, iff, ogg, asf, musepack, mov, mp3 and aac;
decoders for those plus ALAC, AAC, MP3, Vorbis, Opus, Speex, WMA (all variants),
Musepack, and PCM; the **ALAC and AAC encoders**; the ipod/mp4/mov muxers.

A user who prefers their own build can point the app at it with the
`IPOD_MANAGER_FFMPEG` environment variable; the bundled copy is then ignored.

### GNU Lesser General Public License, version 2.1

The bundled ffmpeg is distributed under the GNU Lesser General Public License,
version 2.1 or (at your option) any later version. The full licence text is
available at <https://www.gnu.org/licenses/old-licenses/lgpl-2.1.txt> and is
reproduced in the release archive next to this file as
`FFMPEG-LICENSE.txt`.

## calcHashAB.wasm

`src/iopenpod/itunesdb_writer/wasm/calcHashAB.wasm` comes from
[dstaley/hashab](https://github.com/dstaley/hashab) (clean-room HASHAB
implementation). It is unused by this project's Classic-only code path but is
retained alongside the vendored writer for completeness.

## Node.js runtime (only in `--with-node` developer builds)

**Official release archives do not contain Node.js.** Only developer/self-test
builds made with `tools/build_macos_release.py --with-node` embed an
**unmodified** official Node.js build inside `node_api/`. The version is pinned
in `tools/bundle_node_api.py`; the licence text that ships inside the official
archive is redistributed alongside it as `node_api/NODE-LICENSE`.

Node.js is licensed under the MIT License:

```
Copyright Node.js contributors. All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to
deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
IN THE SOFTWARE.
```

Node's own licence file also carries the licences of the third-party libraries
compiled into the binary — see `node_api/NODE-LICENSE`.

## NeteaseCloudMusicApi / api-enhanced — not distributed

**Official release archives do not contain this project.** The NetEase feature
connects to a service the user prepares and runs locally; the application only
declares the endpoint (loopback only) and never ships the implementation.

The upstream project is
[Binaryify/NeteaseCloudMusicApi](https://github.com/Binaryify/NeteaseCloudMusicApi)
(MIT). PodBuddy does not include it in official releases. The compatible local
service used in development is `api-enhanced`, a fork of the upstream project.

What follows applies **only** to `--with-node` developer builds, which may embed
`node_api/api/` — a **file-trimmed copy** of that project together with its
`node_modules`, so the "download from NetEase Cloud Music" feature works out of
the box in those self-test builds. Those builds are not the official release
form.

The copy keeps the runtime plus **only the modules this project actually calls**:
QR/cookie login, playlist listing, song detail, play URL, search, and one
bootstrap module. Every other endpoint module — comments, MV, cloud drive,
upload, `song/download/url`, `unblock` — is removed. The exact list is written
into `node_api/api/NOTICE.txt` in each release; the upstream `LICENSE` is
redistributed as `node_api/api/LICENSE`.

This project does **not** claim any affiliation with NetEase. The bundled API is
an unofficial, community-maintained client; users are responsible for complying
with NetEase's terms of service. `node_api/` can be deleted as a whole — that
disables NetEase features only, and leaves local import / iPod sync intact.

NeteaseCloudMusicApi / api-enhanced is licensed under the MIT License:

```
The MIT License (MIT)

Copyright (c) 2013-2022 Binaryify

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## CPython runtime (bundled in desktop releases)

Desktop release archives embed a CPython runtime via
[serious-python](https://github.com/flet-dev/serious-python) (Apache-2.0), which
in turn bundles a `python-build-standalone` CPython build (PSF licence). The
licence files for both live inside
`PodBuddy.app/Contents/Resources/serious_python_darwin_*.bundle/`.
