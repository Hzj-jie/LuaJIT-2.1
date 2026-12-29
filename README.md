# LuaJIT-2.1

This repository is a fork of **LuaJIT 2.1** (`v2.1`, based on `b82d612f`) carrying KOReader's build/runtime patches and RISC-V 64 (`RV64GC`) Linux support.

## Changes from Upstream LuaJIT

- **KOReader patches** (from [koreader/koreader-base](https://github.com/koreader/koreader-base) `thirdparty/luajit/`):
  - **Cross-compilation Makefile tweaks** (`koreader-luajit-makefile-tweaks.patch`): adds `TARGET_RANLIB`, passes `--strip-unneeded` when stripping on Linux, and forwards `HOST_ACFLAGS` / `TARGET_ACFLAGS` to link commands.
  - **`table.pack` / `table.unpack`** (`koreader-luajit-enable-table_pack.patch`): exposes `table.pack` and `table.unpack` unconditionally without enabling the rest of `-DLUAJIT_ENABLE_LUA52COMPAT`.
  - **`ffi.libc`** (`ffi.libc.patch`): passes `LJ_LIBC_NAME` via `TARGET_XCFLAGS` and exposes it as `ffi.libc`.
- **RISC-V 64 (`RV64GC`) Linux support** (from [PLCT Lab / LuaJIT PR #1267](https://github.com/plctlab/LuaJIT/tree/v2.1-riscv64-pr), commit `29fbd67b`, 21 commits based on `1edc3e52b`):
  - Adds RV64GC Linux interpreter VM, JIT compiler, DynASM assembler, FFI calling convention and callbacks, GDBJIT, bytecode listing, and disassembler (`src/jit/dis_riscv.lua`, `src/jit/dis_riscv64.lua`).
  - Baseline static code targets RV64GC (RVA20); `Zba`, `Zbb`, `Zicond`, and `Zfa` are probed at runtime via `riscv_hwprobe`, while `XThead` is compile-time only.

## Building

Build with `make amalg` and `LJ_LIBC_NAME=GNU` (add `-DLUAJIT_SECURITY_STRHASH=0 -DLUAJIT_SECURITY_STRID=0` to `TARGET_CFLAGS` for cross-compiled targets). For RISC-V 64, compile with `-march=rv64gc -mabi=lp64d`.

---

## About LuaJIT

LuaJIT is a Just-In-Time (JIT) compiler for the Lua programming language.

Project Homepage: https://luajit.org/

LuaJIT is Copyright (C) 2005-2026 Mike Pall.
LuaJIT is free software, released under the MIT license.
See full Copyright Notice in the [COPYRIGHT](COPYRIGHT) file or in `src/luajit.h`.
