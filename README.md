# Wireshark Development Libraries

This repository contains various libraries required to [build Wireshark](https://wiki.wireshark.org/Development/Support_library_version_tracking) on Windows and macOS.

It's exposed to the internet at https://dev-libs.wireshark.org/.

Most of the packages were built using https://gitlab.com/wireshark/wireshark-vcpkg-scripts.

## macOS-specific notes

macOS libraries are built as universal (x86_64 and Arm64) binaries.
They are built with macOS 12.0 as a minimum target.