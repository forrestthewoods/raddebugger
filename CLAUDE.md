# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

The RAD Debugger is a native, user-mode, multi-process, graphical debugger for Windows x64 with PDB support. The project includes three main components:
- **raddbg** - The main graphical debugger
- **radlink** - A high-performance x64 PE/COFF linker
- **radbin** - Binary utility for debug info conversion (PDB/DWARF to RDI) and inspection

## Build Commands

Build from the repository root in a terminal with MSVC in PATH (use "x64 Native Tools Command Prompt"):

```batch
build                      # Build raddbg (debug mode, MSVC)
build release              # Build raddbg (release mode)
build raddbg clang         # Build with Clang
build radlink release      # Build the linker
build radbin release       # Build the binary utility
build raddbg asan          # Build with address sanitizer
build mule_main            # Build test executable
build tester               # Build automated test runner
```

Build options can be combined: `build raddbg clang release asan`

For Linux (WSL): `./build.sh [target] [clang|gcc] [debug|release]`

**Claude Code build commands** (use `cmd /c` since Bash tool runs in WSL):
```bash
# Run metagen to regenerate code from .mdesk files (required after modifying .mdesk)
cmd /c "build.bat meta"

# Build raddbg
cmd /c "build.bat raddbg"

# Run metagen AND build raddbg in one command
cmd /c "build.bat meta raddbg"
```

## Running Tests

```batch
run_tests.bat              # Requires local/test_data_path.txt pointing to test data
```

## Architecture

### Layered Design

The codebase uses ~55 layers organized as a DAG (no circular dependencies). Each layer has a namespace prefix (1-3 chars):

**Foundation:**
- `base` - Universal constructs (strings, math, allocators, command-line parsing)
- `lib_rdi` (`RDI_`) - Standalone RDI format library (relocatable)
- `lib_rdi_make` (`RDIM_`) - Standalone RDI construction library (relocatable)

**Debug Format Parsing:**
- `pdb` (`PDB_`) - PDB format parsing
- `dwarf` (`DW_`) - DWARF format parsing
- `codeview` (`CV_`) - CodeView format
- `coff` (`COFF_`) - COFF object format
- `elf` (`ELF_`) - ELF format
- `rdi_from_pdb` (`P2R_`) - PDB to RDI conversion
- `rdi_from_dwarf` (`D2R_`) - DWARF to RDI conversion (in progress)

**Process Control:**
- `demon` (`DMN_`) - Low-level process control abstraction (platform-specific: `demon/win32`, `demon/linux`)
- `ctrl` (`CTRL_`) - Async process control, stepping, breakpoints
- `dbg_engine` (`D_`) - Core debugger system
- `dbg_info` (`DI_`) - Debug info loading and conversion management

**Evaluation:**
- `eval` (`E_`) - Expression compiler (lexer, parser, type-checker, IR)
- `eval_visualization` (`EV_`) - Watch tables and visualization engine

**UI/Graphics:**
- `ui` (`UI_`) - Immediate-mode hierarchical UI system
- `raddbg` (`RD_`) - Debugger frontend and visualizers
- `render` (`R_`) - GPU rendering abstraction (D3D11 on Windows)
- `draw` (`DR_`) - High-level drawing API
- `font_cache` (`FNT_`) / `font_provider` (`FP_`) - Font rasterization

**OS Abstraction:**
- `os/core` (`OS_`) - Threading, memory, sync primitives (implementations: `win32`, `linux`)
- `os/gfx` (`OS_`) - Windows, input events (implementations: `win32`, `linux`, `stub`)

**Linker:**
- `linker` (`LNK_`) - RAD Linker implementation

### Namespace Convention

- Types and enums: `CAPITALIZED_PREFIX_` (e.g., `RDI_Arch`, `DMN_Event`)
- Functions and globals: `lowercase_prefix_` (e.g., `rd_window_open`, `ctrl_run`)

### Compilation Model

- Unified translation unit compilation (sources included via `#include`)
- Metagen preprocesses `.mdesk` files to generate code tables before compilation
- Third-party code embedded directly in `src/third_party/`

### Key Entry Points

- `src/raddbg/raddbg_main.c` - Debugger entry
- `src/linker/lnk.c` - Linker entry (225KB)
- `src/radbin/radbin_main.c` - Binary utility entry
- `src/raddbg/raddbg_core.c` - Core debugger logic (761KB)

### Data Flow

1. Debug info (PDB/DWARF) → converted to RDI format on-demand via `rdi_from_*` layers
2. `demon` layer provides low-level process control → wrapped by `ctrl` for async stepping/breakpoints
3. `eval` compiles expressions → `eval_visualization` presents results
4. `ui` + `draw` + `render` handle all graphical output

## Code Generation

The `metagen` tool processes `.mdesk` (Metadesk) configuration files to generate C code tables, enums, and embedded data. Generated code is included by hand-written C code.

## Third-Party Dependencies

All in `src/third_party/`: blake3, xxHash, zydis (x86/x64 decoder), stb libraries, sinfl (decompression), radsort
