此页面为英文版，[中文版点此查看](https://github.com/VeryBaaad/ZNNext/wiki/%E5%9F%BA%E7%A1%80%E7%9F%A5%E8%AF%86%E5%92%8C%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

# Basics

## What is ZNNext?

ZNNext, formerly known as ZygiskNextNext, was initially created to implement the ZygiskNext API functionality—specifically the ability to inject code into processes forked from `init` (the process responsible for spawning all native system processes)—in the form of a Magisk module.

Currently, the primary focus of ZNNext is to explore superior injection methods ~~and to collect every open-source hooking framework in existence~~.

## What is "ZNN"?

The abbreviation of ZNNext. "ZNN" is refering to ZNNext in the following text.

## What is the abbreviation of ZNNext?

ZNN. Please do not invent unrecognizable abbreviations such as "zn" and "next" when discussing or giving feedback.

## What environment can ZNNext run in?

### Root implementation

Currently, ZNNext can run on KernelSU, Magisk and APatch as a Magisk module.

~~It may be presented in a form other than the Magisk module in the future.~~

### Processor architecture

Running ZNN requires arm64, x86_64, RISC-V64 or armeabi-v7a, x86 architectures. Therefore, ZNN can run on arm64, arm32(armv7l, armv8l) real machines and x86_64, x86, riscv64 emulators.

ZygiskNextAPI function supports arm64/arm32/x64/x86/riscv64, which means that it supports injecting code into 64-bit and 32-bit the process forked by init.

Some pure 64-bit systems that use translation to simulate 32-bit can also be supported. It is currently known that tango translator is supported.

## What is ZNNext for?

Currently, its main use is to implement better ZygiskNextAPI features in the three major root implementations (Magisk, KernelSU, APatch). Popular ZN modules include LSPosed, ZN-AuditPatch, ZN-hostsredirect, etc.

## What are the advantages of ZNNext? Why use ZNNext on Magisk?

As an open-source module, ZNNext features code that is easier to audit than that of ZygiskNext. Furthermore, its developers are actively exploring superior injection methods and building new features—such as a "tracking mode selector" (which, in reality, packs in a whole host of hooking libraries). Additionally, while ZNNext does not currently focus on stealth or concealment, you are welcome to submit a request to the developers—provided you can demonstrate that ZNNext is detectable by standard applications or system process checks.

## What is the use of the "Root Implementation" in ZygiskNext?

In order to run the "root manager status display" function consistent with the built-in in ZygiskNext, ZNNext needs to know whether the current root implementation is Magisk, KernelSU or APatch, and get their "module property editor" depend on circumstances.

# FAQ

## Inline Hook

### [Dobby](https://github.com/LSPosed/Dobby)

In ZNNext, the version of Dobby used is a fork maintained by the LSPosed team.

It is lightweight and supports a wide range of processor architectures, including arm64, arm32, x64, and x86_64. Furthermore, it serves as the default hooking library in ZNNext (provided the architecture is supported).

### [rv64hook](https://github.com/eirv/riscv64-inline-hook)

An inline hook library for RISC-V 64, developed by eirv.

It is lightweight and stands as the first such hooking library for RISC-V 64 within the community. Features:
- Support multiple `hook` operations on the same function, with all user's `hook` functions taking effect
- Inline instrumentation support to read/modify register context before/after function calls
- Simultaneous inline hook and inline instrumentation on the same function (Similar to `Xposed` framework behavior)

### [ShadowHook](https://github.com/bytedance/android-inline-hook)

A general-purpose Android inline hook library developed by ByteDance, supporting Thumb, ARM32, and ARM64 architectures.

- **Stability** - Can be stably used in production apps.
- **Compatibility** - Always maintains backward compatibility of API and ABI in new versions.
- **Performance** - Continuously reduces API call overhead and additional runtime overhead introduced by hooks.
- **Functionality** - Besides basic hook functionality, provides general solutions for "hook-related" issues.

- Supports armeabi-v7a and arm64-v8a.
- Supports Android `4.1` - `17` (API level `16` - `37`).
- Supports hook and intercept.
- Supports specifying hook and intercept target locations via "address" or "library name + function name".
- Automatically completes hook and intercept for "newly loaded ELFs", with optional callbacks after execution.
- Automatically prevents recursive circular calls between proxy functions.
- Supports hook and intercept operation recording, which can be exported at any time.
- Supports registering callbacks before and after linker calls `.init` + `.init_array` and `.fini` + `.fini_array` of newly loaded ELFs.
- Supports bypassing linker namespace restrictions to query symbol addresses in `.dynsym` and `.symtab` of all ELFs in the process.
- Compatible with CFI unwind and FP unwind in hook proxy functions and interceptor functions.
- Licensed under the MIT license.

### [And64InlineHook](https://github.com/Rprop/And64InlineHook)

A lightweight inline hook library for arm64.

### [frida-gum](https://github.com/frida/frida-gum)

The hooking engine of frida-core.

### [HookZz](https://github.com/jmpews/HookZz/tree/2b48240203c95eb4164eded8f2b31f4bc846528a)

As for Dobby’s predecessor—no need to go into further detail.

### [urHook](https://github.com/SMlc666/urhook)

UrHook is an Android hooking library focused on the aarch64 architecture. It is designed to provide a stable, efficient, and user-friendly API for reuse by other projects, while supporting both inline and PLT hooking.

### [Whale](https://github.com/asLody/whale)

Whale is a cross-platform Hook Framework, allowed to run Android、IOS、Linux、MacOS. Whale support both ARM/THUMB, ARM64, X86, X86_64 (AMD64), This covers almost all the major devices available today.

### [BaaadHook](https://github.com/VeryBaaad/BaaadHook)

An inline/PLT hooking library developed by the author of ZNNext.

~~Reportedly created to provide an additional hooking library for ZNNext.~~

## PLT Hook 类

### [LSPlt](https://github.com/LSPosed/LSPlt)

A PLT hook library developed by the LSPosed team. It is currently widely used in [Magisk](https://github.com/topjohnwu/Magisk) and [ZygiskMeta](https://github.com/LSPosed/ZygiskMeta) (formerly ZygiskNext, prior to becoming closed-source).

### [ByteHook](https://github.com/bytedance/bhook)

A general-purpose Android PLT hook library developed by ByteDance, supporting armeabi-v7a, arm64-v8a, x86, and x86_64 architectures.

- **Stability** - Can be stably used in production apps.
- **Compatibility** - Always maintains backward compatibility of API and ABI in new versions.
- **Performance** - Continuously reduces API call overhead and additional runtime overhead introduced by hooks.

* Support Android 4.1 - 17 (API level 16 - 37).
* Support armeabi-v7a, arm64-v8a, x86 and x86_64.
* Multiple hooks and unhooks for the same function do not conflict with each other.
* Hook a single, partial or all of the dynamic libraries in the process.
* Hook the newly loaded dynamic libraries automatically.
* Avoid recursive-calls and circular-calls between proxy functions automatically.
* Support unwinding backtrace in proxy function.
* MIT licensed.

### [xHook](https://github.com/iqiyi/xHook)

An Android PLT hook library developed by iQIYI.

* Support Android 4.0 - 10 (API level 14 - 29).
* Support armeabi, armeabi-v7a, arm64-v8a, x86 and x86_64.
* Support **ELF HASH** and **GNU HASH** indexed symbols.
* Support **SLEB128** encoded relocation info.
* Support setting hook info via regular expressions.
* Do not depends on any third-party shared libraries.

### [PLTI](https://github.com/PerformanC/PLTI)

A PLT Hook library developed by the PerformanC organization.

- C99 compliant
- Low complexity
- Simple API
- Minimal traces left

### [PLTHook](https://github.com/metacall/plthook)

A utility library to hook library function calls issued by specified object files (executable and libraries).

### [urHook](https://github.com/SMlc666/urhook)

UrHook is an Android hooking library focused on the aarch64 architecture. It is designed to provide a stable, efficient, and user-friendly API for reuse by other projects, while supporting both inline and PLT hooking.

### [BaaadHook](https://github.com/VeryBaaad/BaaadHook)

An inline/PLT hooking library developed by the author of ZNNext.

~~Reportedly created to provide an additional hooking library for ZNNext.~~

## tracking mode

### ptrace mode

Cannot be used with Zygisk.

### proc mode

Low performance, low efficiency, but the best compatibility.

### kernel events

Highly recommended.

### late mode

Highly recommended when kernel events are unavailable.

## gnu_debugdata

### LZMA SDK

1. Compression speed: 2-8 MB/s on 4 GHz CPU using two cpu threads.
2. Decompression speed on single cpu thread: 30-100 MB/s on modern 4 GHz CPU (Intel, AMD, ARM). 5-15 MB/s on simple 1 GHz RISC CPU (ARM, MIPS, PowerPC).
3. Small memory requirements for decompression: 8-32 KB + DictionarySize
4. Small code size for decompression: 2-8 KB (depending on speed optimizations)

### XZ Embedded

XZ Embedded is a relatively small, limited implementation of the .xz file format. Currently only decoding is implemented.