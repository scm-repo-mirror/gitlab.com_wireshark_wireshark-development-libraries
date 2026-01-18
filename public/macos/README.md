# macOS Development Files for Wireshark

## Overview

This repository contains the libraries necessary to compile Wireshark for macOS.
You can download and extract them by hand, but it's much easier to run `cmake` from the main Wireshark source directory, which automatically downloads the files your local library directory and extract them.

## Packages

The packages in this repository came from a number of locations and have been released under different licenses.
Most of them were built using CI jobs defined at https://gitlab.com/wireshark/wireshark-vcpkg-scripts.

### Package: asciidoctor-bundle-2.0.23-1-macos-x86_64.tar.xz

Location: https://asciidoctor.org/  
Description: Asciidoctor, Asciidoctor PDF, and Asciidoctor EPUB3 bundle  
Target: macOS 12.0 x86_64  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: bcg729-1.1.1-1-macos-universal.tar.xz

Location: http://www.belledonne-communications.com/bcg729.html  
Description: bcg729 is a G.729A decoder / encoder  
License: GNU GPLv2  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: brotli-1.2.0-1-macos-universal.tar.xz

Location: https://github.com/google/brotli  
Description: Brotli is lossless compression algorithm  
License: MIT  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: c-ares-1.34.6-1-macos-universal.tar.xz

Location: http://c-ares.haxx.se/  
Description: Asynchronous DNS resolver library.  
License: MIT  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: glib-bundle-2.84.1-1-macos-universal.tar.xz

Description: GLib library bundle  
Included libraries, versions, and licenses:
* Libxml 2.14.2, MIT
* Gettext 0.25 (provides intl, LGPL-2.1-or-later)
* PCRE2 10.45, BSD
* GLib2 2.84.1, LGPL-2.1-or-later

Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: gnutls-bundle-3.8.11-1-macos-universal.tar.xz

Description: GnuTLS library bundle  
Included libraries, versions, and licenses:
* GMP 6.3.0, LGPL-3.0-or-later, GPL-2.0-or-later
* Nettle 3.10.2, LGPL-3.0-or-later, GPL-2.0-or-later
* Libtasn1 4.20.0, LGPL-2.1-or-later  
* p11-kit 0.25.10, BSD-3-Clause
* GnuTLS 3.8.11, LGPL-2.1-or-later

Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: falcosecurity-libs-bundle-0.23.1-1-macos-universal.tar.xz

Description: Falco libraries (libscap and libsinsp) bundle  
Included libraries, versions, and licenses:
* uthash 1.9.8, BSD-1-Clause
* JsonCpp 1.9.6, MIT
* oneTBB 2022.1.0, Apache-2.0
* RE2 2022-06-01, BSD-3-Clause
* Falco libs 0.22.2, Apache-2.0

Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: falcosecurity-plugins-2025-11-24-1-macos-universal.tar.xz

Location: https://github.com/falcosecurity/plugins  
Description: Data source plugins for Falco libs
Included libraries, versions, and licenses:
* cloudtrail ce0b941f51c0114a2c012b516e654e9f8332925f, Apache-2.0
* gcpaudit ce0b941f51c0114a2c012b516e654e9f8332925f, Apache-2.0
* k8saudit ce0b941f51c0114a2c012b516e654e9f8332925f, Apache-2.0

Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: libgcrypt-bundle-1.11.2-1-macos-universal.tar.xz

Description: GnuTLS library bundle  
Included libraries, versions, and licenses:
* Libgpg-error 1.55.0, LGPL-2.1-or-later
* Libgcrypt 1.11.2, LGPL-2.1-or-later

Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: libilbc-2.0.2-1-macos-universal.tar.xz

Location: https://github.com/ShiftMediaProject/libilbc/releases  
Description: iLBC decoder / encoder  
License: BSD  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: libmaxminddb-1.12.2-1-macos-universal.tar.xz

Location: https://github.com/maxmind/libmaxminddb  
Description: GeoIP2 geolocation and database lookup library.  
License: Apache License 2.0  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: libsmi-0.4.8-1-macos-universal.tar.xz

Location: http://www.ibr.cs.tu-bs.de/projects/libsmi/  
Description: a library that allows management applications to access SMI MIB module definitions.  
License: libsmi (http://www.ibr.cs.tu-bs.de/projects/libsmi/COPYING.html)  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: libssh-0.11.3-1-macos-universal.tar.xz

Location: https://www.libssh.org  
Description: Multiplatform C library implementing the SSHv2 and SSHv1 protocol on client and server side  
License: GNU LGPL  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package:lz4-1.10.0-1-macos-universal.tar.xz packages/lz4

Location: https://lz4.github.io/lz4  
Description: LZ4 is lossless compression algorithm  
License: BSD  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: lua-5.4.7-1-macos-universal.tar.xz

Location: https://github.com/Lekensteyn/lua-unicode  
Description: The Lua scripting language.  
License: MIT  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: minizip-ng-4.0.10-1-macos-universal.tar.xz

Location: https://github.com/zlib-ng/minizip-ng  
Description: minizip is a zip manipulation library written in C  
License: Zlib  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: nghttp2-1.65.0-1-macos-universal.tar.xz

Location: https://www.nghttp2.org  
Description: nghttp2 is an implementation of HTTP/2 and its header compression algorithm HPACK in C  
License: MIT  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: nghttp3-1.9.0-1-macos-universal.tar.xz

Location: https://github.com/ngtcp2/nghttp3  
Description: nghttp3 is an implementation of RFC 9114 HTTP/3 mapping over QUIC and RFC 9204 QPACK in C  
License: MIT  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: opus-1.5.2-1-macos-universal.tar.xz

Location: https://github.com/microsoft/vcpkg/tree/master/ports/opus  
Description: Opus is a codec for interactive speech and audio transmission over the Internet.  
License: BSD  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: opencore-amr-0.1.6-1-macos-universal.tar.xz

Location: https://sourceforge.net/projects/opencore-amr/
Description: OpenCORE AMR codecs
License: GNU LGPL and GPL  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: sbc-2.1-1-macos-universal.tar.xz

Location: https://www.kernel.org/pub/linux/bluetooth  
Description: SBC is a digital audio encoder and decoder used to transfer data to Bluetooth audio output devices like headphones or loudspeakers  
License: GNU GPLv2  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: snappy-1.2.2-1-macos-universal.tar.xz

Location: https://google.github.io/snappy  
Description: Snappy is a compression/decompression library  
License: BSD  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: spandsp-0.0.6-1-macos-universal.tar.xz

Location: http://www.soft-switch.org/  
Description: SpanDSP is a library of DSP functions for telephony  
License: GNU LGPLv2.1  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts. Removed FAX related files to decrease library size. See README.Wireshark file for more details.

### Package: speexdsp-1.21.1-1-macos-universal.tar.xz

Location: https://www.speex.org
Description: Speex is an Open Source/Free Software patent-free audio compression format designed for speech.
License: BSD
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: xxhash-0.8.3-1-macos-universal.tar.xz
Location: https://github.com/Cyan4973/xxHash
Description: xxHash - Extremely fast hash algorithm.
License: BSD 2-Clause
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: zlib-ng-2.2.4-1-macos-universal.tar.xz

Location: https://github.com/microsoft/vcpkg/tree/master/ports/zstd  
Description: zlib data compression library for the next generation systems  
License: Zlib  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: zstd-1.5.7-1-macos-universal.tar.xz

Location: https://github.com/microsoft/vcpkg/tree/master/ports/zstd  
Description: Zstandard is a real-time compression algorithm, providing high compression ratios.  
License: BSD  
Target: macOS 12.0  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts
