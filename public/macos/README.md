# macOS Development Files for Wireshark

## Overview

This repository contains the libraries necessary to compile Wireshark for macOS.
You can download and extract them by hand, but it's much easier to run `cmake` from the main Wireshark source directory, which automatically downloads the files your local library directory and extract them.

## Packages

The packages in this repository came from a number of locations and have been released under different licenses.
Most of them were built using CI jobs defined at https://gitlab.com/wireshark/wireshark-vcpkg-scripts.

### Package: glib-bundle-2.84.1-1-macos-universal.tar.xz

Description: GLib library bundle
Included libraries, versions, and licenses:
  * Gettext 0.24.1 (provides intl, LGPL-2.1-or-later)
  * PCRE2 10.45, BSD
  * GLib2 2.84.1, LGPL-2.1-or-later  
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts  

### Package: falcosecurity-libs-bundle-0.20.0-1-macos-universal.tar.xz

Description: Falco libraries (libscap and libsinsp) bundle
Included libraries, versions, and licenses:
  * JsonCpp 1.9.5, MIT
  * oneTBB 2022.1.0, Apache-2.0
  * RE2 2022-06-01, BSD-3-clause
  * Falco libs 0.20.0, Apache-2.0
Local changes: Created using https://gitlab.com/wireshark/wireshark-vcpkg-scripts  
