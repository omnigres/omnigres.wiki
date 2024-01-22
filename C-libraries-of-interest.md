This wiki page is a shared place for libraries that may/will be useful for building Omnigres.

# Containers

## [STC](https://github.com/stclib/STC)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

A modern, user friendly, generic, type-safe and fast C99 container library: String, Vector, Sorted and Unordered Map and Set, Deque, Forward List, Smart Pointers, Bitset and Random numbers.


## [libsrt](https://github.com/faragon/libsrt) 

[![License](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

C library for writing fast and safe C code, faster. It provides string, vector, bit set, set, map, hash set, and hash map handling. Suitable for soft and hard real-time. Allows both heap and stack allocation.

## [Verstable](https://github.com/JacksonAllan/Verstable)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Verstable is a versatile generic hash table intended to bring the speed and memory efficiency of state-of-the-art C++ hash tables such as [Abseil/Swiss](https://abseil.io/about/design/swisstables), [Boost](https://bannalia.blogspot.com/2022/11/inside-boostunorderedflatmap.html), and [Bytell](https://probablydance.com/2018/05/28/a-new-fast-hash-table-in-response-to-googles-new-fast-hash-table/) to C.

## [CC](https://github.com/JacksonAllan/CC)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Convenient Containers (CC) is a small, usability-oriented generic container library for C that provides vectors, doubly linked lists, unordered maps, and unordered sets.

**Note**: It requires C23, or C11 and compiler support for typeof, or C++11. This buys it a much simpler API than that of template-based libraries (which require pre-declaration)

## [M*LIB](https://github.com/P-p-H-d/mlib)

[![License](https://img.shields.io/badge/License-BSD_2--Clause-blue.svg)](https://opensource.org/licenses/BSD-2-Clause)

M*LIB (M star lib) is a C library enabling to define and to use generic and type safe container in C, aka handling generic [containers](https://en.wikipedia.org/wiki/Container_%28abstract_data_type%29) in in pure C language.

# Filesystem

## [cwalk](https://github.com/likle/cwalk)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Path library for C/C++. Cross-Platform for Windows, MacOS and Linux. Supports UNIX and Windows path styles on those platforms.

*Notes: does not allocate*

## [cpath](https://github.com/BraedonWooding/cpath) 

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

A simple and nice looking cross platform C FileSystem.

*Notes: no updates since 2019*

# Web

## [h2o](https://github.com/h2o/h2o/)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

H2O - the optimized HTTP/1, HTTP/2, HTTP/3 server

## [lexbor](https://github.com/lexbor/lexbor)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

HTML parser (and more)

## [gumbo-parser](https://github.com/google/gumbo-parser)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)


HTML parser. Haven't been updated since 2016 and ([allegedly](https://github.com/google/gumbo-parser/issues/427)) doesn't compile on aarch64 macOS

## [uriparser](https://github.com/uriparser/uriparser)

[![License](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

uriparser is a strictly [RFC 3986](http://tools.ietf.org/html/rfc3986) compliant URI parsing and handling library written in C89 ("ANSI C"). uriparser is cross-platform, fast, supports both char and wchar_t

*Notes:*

* Support query string parsing.

# Dynamic Libraries (Shared Objects)

## [LIEF](https://lief-project.github.io/)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

The purpose of this project is to provide a cross platform library which can parse, modify and abstract ELF, PE and MachO formats.

*Notes:*

* C API is limited.

# Messaging

## [nanomsg-nng](https://github.com/nanomsg/nng)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

A lightweight, broker-less library, offering a simple API to solve common recurring messaging problems, such as publish/subscribe, RPC-style request/reply, or service discovery. 

# Parsers

## [wuffs](https://github.com/google/wuffs)

Wuffs is a memory-safe programming language (and a standard library written in that language) for Wrangling Untrusted File Formats Safely. Wrangling includes parsing, decoding and encoding. Example file formats include images, audio, video, fonts and compressed archives.

# Memory Allocator

## [Heap Layers](https://github.com/emeryberger/Heap-Layers)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Heap Layers provides a flexible infrastructure for composing high-performance memory allocators out of C++ layers. Heap Layers makes it easy to write high-quality custom and general-purpose memory allocators. Heap Layers has been used successfully to build a number of high-performance allocators, including [Hoard](http://www.hoard.org/) and [DieHard](http://www.diehard-software.org/).

## [KanameShiki](https://github.com/EmuraDaisuke/MemoryAllocator.KanameShiki)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Kaname-Shiki is a lightweight and fast memory allocator.

_Notes: revolver atomic is interesting_