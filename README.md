# LuaJIT-2.1

This repository is a fork of **LuaJIT 2.1** (`v2.1`, based on `b82d612f`) carrying KOReader's build/runtime patches and RISC-V 64 (`RV64GC`) Linux support.

## Changes from Upstream LuaJIT

- **KOReader patches** (from [koreader/koreader-base](https://github.com/koreader/koreader-base) `thirdparty/luajit/`):
  - **Cross-compilation Makefile tweaks** (`koreader-luajit-makefile-tweaks.patch`): adds `TARGET_RANLIB`, passes `--strip-unneeded` when stripping on Linux, and forwards `HOST_ACFLAGS` / `TARGET_ACFLAGS` to link commands.
  - **`table.pack` / `table.unpack`** (`koreader-luajit-enable-table_pack.patch`): exposes `table.pack` and `table.unpack` unconditionally without enabling `-DLUAJIT_ENABLE_LUA52COMPAT`. That build flag is intentionally left disabled because it changes `os.execute()` exit codes from raw integers to Lua 5.2+ booleans and makes `coroutine.running()` return a thread/boolean pair on the main thread instead of `nil`, breaking KOReader and third-party plugins.
  - **`ffi.libc`** (`ffi.libc.patch`): passes `LJ_LIBC_NAME` via `TARGET_XCFLAGS` and exposes it as `ffi.libc` (carried for upstream KOReader's `ffi/posix_h` musl detection).
- **RISC-V 64 (`RV64GC`) Linux support** (from [PLCT Lab / LuaJIT PR #1267](https://github.com/plctlab/LuaJIT/tree/v2.1-riscv64-pr), commit `29fbd67b`, 21 commits based on `1edc3e52b`):
  - Adds RV64GC Linux interpreter VM, JIT compiler, DynASM assembler, FFI calling convention and callbacks, GDBJIT, bytecode listing, and disassembler (`src/jit/dis_riscv.lua`, `src/jit/dis_riscv64.lua`).
  - Baseline static code targets RV64GC (RVA20); `Zba`, `Zbb`, `Zicond`, and `Zfa` are probed at runtime via `riscv_hwprobe`, while `XThead` is compile-time only.
- **Post-merge JIT bugfixes**:
  - `09fe8594` (RV64): fixed `lj_asm_patchexit` bounds checking, `JAL` opcode matching, `RISCV_NOPATCH_GC_CHECK` guard skipping (preventing side traces from overwriting `asm_gc_check` exits), `checki32auipc` range checks, and `lj_mcode_sync`.
  - `2242ca90` (RV64): fixed LP64D variadic and overflow FP argument passing via a `TREF_NIL` vararg-start marker and `fmv.x.d` / `fmv.x.w` moves into GPRs.
  - `08cc9a08` (RV64): switched `emit_call` from `checki32` to `checki32auipc`.
  - `6594d541` (ARM32): aligned double stack-argument slots to even boundaries in `asm_setup_call_slots` for softfp and variadic calls, matching `asm_gencall` and preventing spill-slot overwrites.

## Building

Build with `make amalg` and `LJ_LIBC_NAME=GNU` (add `-DLUAJIT_SECURITY_STRHASH=0 -DLUAJIT_SECURITY_STRID=0` to `TARGET_CFLAGS` for cross-compiled targets). For RISC-V 64, compile with `-march=rv64gc -mabi=lp64d`.

---

## About LuaJIT

LuaJIT is a Just-In-Time (JIT) compiler for the Lua programming language.

Project Homepage: https://luajit.org/

LuaJIT is Copyright (C) 2005-2026 Mike Pall.
LuaJIT is free software, released under the MIT license.
See full Copyright Notice in the [COPYRIGHT](COPYRIGHT) file or in `src/luajit.h`.
