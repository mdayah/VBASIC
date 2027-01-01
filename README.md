# VBASIC - Microsoft Visual Basic for MS-DOS Professional Edition

## Overview

This is a complete installation of **Microsoft Visual Basic for MS-DOS Professional Edition v1.00** (1992). This is the development environment and runtime used to build [the DOS business software in MCS](https://github.com/mdayah/MCS).

## Directory Structure

```
VBASIC/
├── SYSTEM/           # IDE, compiler, linker, and development tools
├── LIBRARY/          # Pre-compiled runtime libraries (.LIB, .QLB)
├── INCLUDE/          # Source code, forms, and header files
└── HELP/             # Documentation and help files
```

## Key Components

### SYSTEM/ - Development Tools

| File | Size | Purpose |
|------|------|---------|
| VBDOS.EXE | 543K | Visual Basic IDE |
| BC.EXE | 148K | BASIC Compiler |
| LINK.EXE | 199K | Microsoft Linker |
| LIB.EXE | 58K | Library Manager |
| CV.EXE | 458K | CodeView Debugger |
| FD.EXE | 314K | Form Designer |
| LEARN.EXE | 76K | Interactive Tutorial |
| PROFILE.EXE | 61K | Code Profiler |
| TRACE.EXE | 25K | Execution Tracer |

### Database Tools (ISAM)
- PROISAM.EXE, PROISAMD.EXE - Professional ISAM utilities
- ISAMIO.EXE - ISAM I/O operations
- ISAMPACK.EXE - Database compaction
- ISAMREPR.EXE - Database repair
- ISAMCVT.EXE - Format conversion

### LIBRARY/ - Runtime Libraries

| Library | Purpose |
|---------|---------|
| VBDOS.LIB/QLB | Core VB runtime |
| CHART.LIB/QLB | Presentation graphics |
| FONT.LIB/QLB | Font management |
| HELP.LIB/QLB | Help system |
| MATH.LIB/QLB | Mathematical functions |
| FINANCE.LIB/QLB | Financial calculations |
| CMNDLG.LIB/QLB | Common dialogs |
| SPIN.LIB/QLB | Custom controls |
| VBDA10.LIB | Database access (624K) |
| VBDCL10E.LIB | Extended classes (632K) |

### INCLUDE/ - Source and Examples

Contains sample applications demonstrating VB features:
- **BOOKLOOK** - ISAM database application
- **CHRTDEMO** - Charting demonstration
- **FONTDEMO** - Font rendering
- **CALC** - Calculator
- **NOTEPAD** - Text editor
- **TORUS** - 3D graphics

### HELP/ - Documentation

| File | Size | Content |
|------|------|---------|
| VBDOS.HLP | 963K | Complete VB reference |
| VBDPSS.HLP | 218K | Quick reference |
| CV.HLP | 165K | CodeView debugger help |
| ADVISOR.HLP | 27K | Tips and guidance |

## Usage

MCS includes it as a submodule, providing:
1. Compilation toolchain for building .EXE files
2. Runtime libraries for application execution
3. Form designer for UI development
4. Debugging and profiling tools

## Running on Modern Systems

Use DOSBox-X emulator:
```bash
flatpak run com.dosbox_x.DOSBox-X
```

## Platform Requirements (Original)

- MS-DOS 3.x or later
- 1-3+ MB RAM
- 80286/386/486 processor
- CGA, EGA, VGA, or Hercules graphics

## License

Microsoft Visual Basic for MS-DOS Professional Edition
Copyright (c) Microsoft Corporation 1982-1992
