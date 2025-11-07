# Windows Development Files for Wireshark (x64)

## Overview

This repository contains the libraries necessary to compile Wireshark
for Windows. You can download and unpack them by hand, but it's much
easier to run `cmake` from the main Wireshark source directory, which
automatically downloads the files your local library directory and
unpacks them.

## Packages

The packages in this repository came from a number of locations and have
been released under different licenses. Most of them were built using CI
jobs defined at https://gitlab.com/wireshark/wireshark-vcpkg-scripts.

### Package: vcpkg-export-2025.04.09-arm64-windows-ws.zip / vcpkg-export-2025.04.09-x64-windows-ws.zip

Location: https://github.com/Microsoft/vcpkg  
Description: Windows library bundle created using `vcpkg export`  
Included libraries, versions, and licenses:
  * Dirent 1.24, MIT
  * Gettext 0.22.5 (provides intl, LGPL-2.1-or-later)
  * GLib2 2.83.4, LGPL-2.1-or-later
  * Libffi 3.4.7, MIT
  * Libiconv 1.18, GPL-3.0-or-later & LGPL-2.1-or-later
  * Libxml2 2.13.5, MIT
  * PCRE2 10.45, BSD
  * Zlib 1.3.1, zlib/libpng
  
CRT: Universal CRT  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts  

### Package: asciidoctor-bundle-2.0.23-1-x64-windows-ws.7z

Location: https://asciidoctor.org/  
Description: Asciidoctor, Asciidoctor PDF, and Asciidoctor EPUB3 bundle  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: bcg729-1.1.1-1-win64ws.zip

Location: http://www.belledonne-communications.com/bcg729.html  
Description: bcg729 is a G.729A decoder / encoder  
License: GNU GPLv2  
CRT: MSVCRT.DLL  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts  

### Package: brotli-1.2.0-1-win64ws.zip

Location: https://github.com/google/brotli  
Description: Brotli is lossless compression algorithm  
License: MIT  
CRT: Universal CRT  
Local Change: Compiled using vcpkg and Visual Studio 2022  

### Package: c-ares-1.34.5-arm64-windows-ws.zip, c-ares-1.34.5-x64-windows-ws.zip

Location: http://c-ares.haxx.se/  
Description: Asynchronous DNS resolver library.  
License: MIT  
CRT: Universal CRT  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts  

### Package: falcosecurity-libs-0.21.0-1-arm64-ws.7z, falcosecurity-libs-0.21.0-1-x64-ws.7z

Location: https://github.com/falcosecurity/libs  
Description: System call capture and inspection  
License: Apache 2.0  
CRT: Universal CRT  
Local Change: Compiled using Visual Studio 2022  

### Package: falcosecurity-plugins-2025-09-09-1-arm64-ws.7z falcosecurity-plugins-2025-08-20-1-x64-ws.7z

Location: https://github.com/falcosecurity/plugins  
Description: Data source plugins for Falco libs
Included libraries, versions, and licenses:
* cloudtrail 3916d85377a5ead47081451af2e4238aea2fdcec, Apache-2.0
* gcpaudit 3916d85377a5ead47081451af2e4238aea2fdcec, Apache-2.0
* k8saudit 3916d85377a5ead47081451af2e4238aea2fdcec, Apache-2.0
Local Change: Compiled using go and LLVM+MinGW

### Package: gnutls-3.8.10-2-arm64-mingw-dynamic-ws.7z, gnutls-3.8.10-2-x64-mingw-dynamic-ws.7z

Location: https://gnutls.org/
Description: GnuTLS built with MSYS2 dependencies including gmp, nettle, p11-kit, libffi, libtasn1 and winpthreads.  
License: GNU LGPL  
CRT: Universal CRT  
Local changes: [Compiled using MSYS2](https://gitlab.com/wireshark/wireshark-vcpkg-scripts/-/blob/main/gnutls/gitlab-ci.yml)  

### Package: krb5-1.22.1-1-arm64-windows-ws.zip, krb5-1.22.1-1-x64-windows-ws.zip

Location: https://web.mit.edu/kerberos/  
Decription: Kerberos 1.22.1 built using Visual C++ 2022  
Licence: MIT  
CRT: Universal CRT  
Local changes: The package was created as described in README.Wireshark.  

### Package: libgcrypt-bundle-1.11.2-1-arm64-mingw-dynamic-ws.zip, libgcrypt-bundle-1.11.2-1-x64-mingw-dynamic-ws.zip

Location: https://packages.msys2.org/base/mingw-w64-libgcrypt
Description: Libgcrypt encryption library plus libgpg-error.
License: GNU LGPL and GPL
CRT: Universal CRT
Local changes: The package was created from MSYS2 packages as described in README.Wireshark.

### Package: libilbc-2.0.2-4-*-windows-ws.zip

Location: https://github.com/ShiftMediaProject/libilbc/releases  
Description: iLBC decoder / encoder  
License: BSD  
CRT: Universal CRT  
Local changes: The package was created as described in README.Wireshark.  

### Package: libmaxminddb-1.4.3-1-win64ws.zip

Location: https://github.com/maxmind/libmaxminddb  
Description: GeoIP2 geolocation and database lookup library.  
License: Apache License 2.0  
CRT: Universal CRT (static)  
Local Change: Compiled using vcpkg and Visual Studio 2019  

### Package: libsmi-2021-01-15-2-*-windows-ws.zip

Location: http://www.ibr.cs.tu-bs.de/projects/libsmi/  
Description: a library that allows management applications to access SMI MIB module definitions.  
License: libsmi (http://www.ibr.cs.tu-bs.de/projects/libsmi/COPYING.html)  
CRT: Universal CRT  
Local changes: The package was created as described in README.Wireshark.  

### Package: libssh-0.11.3-1-*-mingw-dynamic-ws.zip

Location: https://www.libssh.org  
Description: Multiplatform C library implementing the SSHv2 and SSHv1 protocol on client and server side  
License: GNU LGPL  
CRT: Universal CRT  
Local Change: [Compiled using MinGW-w64](https://gitlab.com/wireshark/wireshark-vcpkg-scripts/-/blob/main/libssh/gitlab-ci.yml)  

### Package: libpcap-1.10.4-1-arm64-windows-ws.zip, libpcap-1.10.4-1-x64-windows-ws.zip  

Location: https://www.tcpdump.org/  
Description: Packet capture library  
License: BSD-3-Clause  
CRT: Universal CRT  
Local Change: Compiled using vcpkg and Visual Studio 2022

### Package: lua-5.4.6-unicode-arm64-windows-vc14.zip, lua-5.4.6-unicode-win64-vc14.zip

Location: https://github.com/Lekensteyn/lua-unicode  
Description: The Lua scripting language (patched for UTF-8 support on Windows).  
License: MIT  
CRT: Universal CRT  
Local changes: Compiled using Visual Studio as described in README.Wireshark  

### Package: lz4-1.10.0-1-arm64-window-ws.zip, lz4-1.10.0-1-x64-windows-ws.zip

Location: https://lz4.github.io/lz4  
Description: LZ4 is lossless compression algorithm  
License: BSD  
CRT: Universal CRT  
Local Change: Compiled using vcpkg and Visual Studio 2019  

### Package: minizip-1.3-1-arm64-windows-ws.zip, minizip-1.3-1-x64-windows-ws.zip

Location: https://github.com/madler/zlib
Description: minizip is a zip manipulation library written in C
License: zlib/libpng
CRT: Universal CRT
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: minizip-ng-4.0.9-arm64-windows-ws.zip, minizip-4.0.9-x64-windows-ws.zip

Location: https://github.com/zlib-ng/minizip-ng
Description: Fork of the popular zip manipulation library found in the zlib distribution.
License: zlib/libpng
CRT: Universal CRT
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: nghttp2-1.65.0-arm64-windows-ws.zip, nghttp2-1.65.0-x64-windows-ws.zip

Location: https://www.nghttp2.org  
Description: nghttp2 is an implementation of HTTP/2 and its header compression algorithm HPACK in C  
License: MIT  
CRT: Universal CRT  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts  

### Package: nghttp3-1.8.0-arm64-windows-ws.zip, nghttp3-1.8.0-x64-windows-ws.zip

Location: https://github.com/ngtcp2/nghttp3  
Description: nghttp3 is an implementation of RFC 9114 HTTP/3 mapping over QUIC and RFC 9204 QPACK in C  
License: MIT  
CRT: Universal CRT  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts  

### Package: opencore-amr-0.1.6-1-arm64-mingw-dynamic-ws.zip, opencore-amr-0.1.6-1-x64-mingw-dynamic-ws.zip

Location: https://packages.msys2.org/base/mingw-w64-opencore-amr  
Description: OpenCORE AMR codecs
License: GNU LGPL and GPL  
CRT: MSVCRT.DLL  
Local changes: The package was created from MSYS2 packages as described in README.Wireshark.  

### Package: opus-1.5.2-1-arm64-windows-ws.zip, opus-1.5.2-1-x64-windows-ws.zip

Location: https://github.com/microsoft/vcpkg/tree/master/ports/opus
Description: Opus is a codec for interactive speech and audio transmission over the Internet.
License: BSD
CRT: Universal CRT
Local changes: None

### Package: pcre2-10.40-1-win64ws.zip

Location: https://www.pcre.org/  
Description: Perl Compatible Regular Expression library  
License: BSD  
CRT: Universal CRT  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts  

### Package: sbc-2.0-1-*-windows-ws.zip

Location: https://www.kernel.org/pub/linux/bluetooth  
Description: SBC is a digital audio encoder and decoder used to transfer data to Bluetooth audio output devices like headphones or loudspeakers  
License: GNU GPLv2  
CRT: Universal CRT  
Local changes: None  

### Package: snappy-1.2.1-1-*-windows-ws.zip

Location: https://google.github.io/snappy  
Description: Snappy is a compression/decompression library  
License: BSD  
CRT: Universal CRT  
Local Change: Compiled using vcpkg and Visual Studio 2019  

### Package: spandsp-0.0.6-5-*-windows-ws.zip

Location: http://www.soft-switch.org/  
Description: SpanDSP is a library of DSP functions for telephony  
License: GNU LGPLv2.1  
CRT: Universal CRT  
Local changes: Removed FAX related files to decrease library size. See README.Wireshark file in archive for details  

### Package: speexdsp-1.21.1-1-win64ws.zip

Location: https://www.speex.org
Description: Speex is an Open Source/Free Software patent-free audio compression format designed for speech.
License: BSD
CRT: Universal CRT
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: AirPcap_Devpack_4_1_0_1622.zip

Location: http://www.cacetech.com/  
Description: The AirPcap developer's pack  
License: BSD  
CRT: MSVCRT.DLL  
Local changes: None.  

### Package: npcap-1.82.exe

Location: https://nmap.org/npcap/  
Description: Windows packet capture driver  
License: Npcap. https://raw.githubusercontent.com/nmap/npcap/master/LICENSE  
Local changes: None  

### Package: USBPcapSetup-1.5.4.0.exe

Location: https://github.com/desowin/usbpcap  
Description: Windows USB packet capture driver  
License: GPLv2 for USBPcapDriver and BSD 2-Clause for USBPcapCMD  
Local changes: None  

### Package: WinSparkle-0.9.2-1-arm64-windows-ws.7z, WinSparkle-0.9.2-1-x64-windows-ws.7z

Location: http://www.winsparkle.org/  
Description: Windows software update library  
License: MIT  
Local changes: Built without OpenSSL.

### Package: xxhash-0.8.3-1-arm64-windows-ws.zip, xxhash-0.8.3-1-x64-windows-ws.zip
Location: https://github.com/Cyan4973/xxHash
Description: xxHash - Extremely fast hash algorithm.
License: BSD 2-Clause License
CRT: Universal CRT
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: zlib-ng-2.2.3-1-arm64-windows-ws.zip, zlib-ng-2.2.3-1-x64-windows-ws.zip
Location: https://github.com/zlib-ng/zlib-ng
Description: zlib replacement with optimizations for "next generation" systems.
License: zlib/libpng
CRT: Universal CRT
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts

### Package: zstd-1.5.7-arm64-windows-ws.zip, zstd-1.5.7-x64-windows-ws.zip

Location: https://github.com/microsoft/vcpkg/tree/master/ports/zstd  
Description: Zstandard is a real-time compression algorithm, providing high compression ratios.  
License: BSD  
CRT: Universal CRT  
Local changes: The package was created as described in README.Wireshark  
