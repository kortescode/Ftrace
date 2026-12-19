# Ftrace

![Language: C](https://img.shields.io/badge/language-C-555555)
![Platform: Linux x86-64](https://img.shields.io/badge/platform-Linux%20x86--64-informational)
![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)

Ftrace is a function call tracer for Linux written in C. It runs a program (or attaches to a running process) under `ptrace`, follows it instruction by instruction, and records every function call, system call and signal. The result is a call graph in Graphviz format, opened in the `dotty` viewer when the program ends. The name is a nod to the Linux kernel tracing framework [ftrace](https://en.wikipedia.org/wiki/Ftrace), but this tool works entirely in user space.

<img src="img/preview.png" width="700" alt="Call graph of the fct_test program in the dotty viewer: _start calls system calls in red and __libc_start_main in green, which leads to main, toto and tutu in blue, then puts and exit in green and write, brk and exit_group in red">

## Features

- **Two ways to trace**: start a program with its arguments, or attach to a running process by PID.
- **Function calls** of the traced executable, named from its ELF symbol table.
- **Calls to shared library functions** (for example `puts` or `exit` from the C library), detected through the PLT and named from the ELF relocation entries.
- **System calls**, named from a table generated from the kernel headers.
- **Signals** that stop or kill the traced process.
- **Call graph output** in Graphviz DOT format (`graph.dot`), with the number of calls on each edge and one colour per kind of node:

  | Colour | Node |
  |--------|------|
  | Blue | Function of the traced executable |
  | Green | Shared library function |
  | Red | System call |
  | Black | Signal |

## How it works

1. **Starting the trace** (`process_follow.c`): without `-p`, Ftrace forks; the child calls `ptrace(PTRACE_TRACEME)` and executes the command. With `-p`, it attaches with `ptrace(PTRACE_ATTACH)` and finds the executable through `/proc/<pid>/exe`.
2. **Reading the symbols** (`call.c`): the executable is opened with libelf. Function addresses come from the symbol table (`SHT_SYMTAB`), and library functions from the jump slot relocations, which give the address of each function's GOT entry.
3. **Single-stepping** (`ftrace.c`): the process is advanced one instruction at a time with `PTRACE_SINGLESTEP`. After each step, Ftrace reads the registers (`PTRACE_GETREGS`) and the bytes at the instruction pointer (`PTRACE_PEEKTEXT`), then decodes them:
   - `call rel32` (opcode `E8`): the target is computed from the relative offset;
   - `call r/m` (opcode `FF /2` and `FF /3`): the target is computed by decoding the ModR/M and SIB bytes (`modrm.c`, `sib.c`);
   - `jmp [rip+disp32]` (opcode `FF 25`), the jump used by PLT stubs: identifies a call to a shared library function;
   - `syscall` (opcode `0F 05`): the system call number is read from `rax` and looked up in `syscalls_tab.c`;
   - `ret` (opcodes `C2`, `C3`, `CA`, `CB`): the return address is read from the stack to move back to the calling function.
4. **Watching signals** (`ftrace.c`): every `wait4` status is checked. A signal other than `SIGTRAP` or `SIGSTOP` is added to the graph and ends the trace.
5. **Drawing the graph** (`dotty.c`): nodes are written to `graph.dot` during the trace. When the process ends, the edges are added with their call counts and Ftrace runs `dotty graph.dot`.

## Requirements

- Linux on x86-64
- `gcc` and `make`
- libelf development files
- Graphviz with the `dotty` viewer, and an X11 display, to view the graph

On Debian or Ubuntu:

```bash
sudo apt-get install build-essential libelf-dev graphviz
```

Recent Graphviz releases no longer include `dotty`. Ftrace still writes `graph.dot` before trying to start it, so you can render the graph with the `dot` command instead (see [Viewing the graph](#viewing-the-graph)).

The `lib/libelf.so` file in the repository is a 32-bit build, so on x86-64 the system libelf is the one used.

## Build

```bash
make all
```

This builds two executables:

- `ftrace`, the tracer;
- `fct_test`, a small test program built from [`test/main.c`](test/main.c), where `main` calls two functions, `toto` and `tutu`, that each print a line.

Other targets: `make clean` (remove object files), `make fclean` (also remove the executables and `graph.dot`), `make re` (rebuild from scratch).

## Usage

```bash
./ftrace <command> [arg ...]
./ftrace -p <pid>
```

| Form | Description |
|------|-------------|
| `./ftrace <command> [arg ...]` | Run the command with its arguments and trace it until it exits. Give the path to the executable (for example `./fct_test` or `/bin/ls`): Ftrace opens that file to read its symbols. |
| `./ftrace -p <pid>` | Attach to the running process `<pid>` and trace it until it exits. Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to detach and quit (no graph is shown in that case). |

Attaching to a running process requires the permission to trace it. On many distributions, this means running as root or relaxing `kernel.yama.ptrace_scope`.

### Example

```bash
make all
./ftrace ./fct_test
```

The program prints its two lines, then the call graph opens in `dotty`, as in the preview above: `_start` leads to `__libc_start_main`, then `main`, `toto` and `tutu`, the `puts` and `exit` library calls, and the system calls they make (`write`, `brk`, `exit_group`...).

### Viewing the graph

The graph is saved to `graph.dot` in the current directory. If `dotty` is not available, render it as an image with Graphviz:

```bash
dot -Tpng graph.dot -o graph.png
```

### Updating the system call table

[`syscalls_tab.c`](syscalls_tab.c) maps system call numbers to names. To regenerate it from the kernel headers installed on your machine, run this from the repository root:

```bash
bash syscalls_tab.sh
make re
```

The script searches `/usr` for `unistd_64.h` and the system call prototype headers, then rewrites `syscalls_tab.c`:

```c
#include	<asm/unistd_64.h>
#include	<stdlib.h>
#include	"ftrace.h"

t_tab         syscalls_tab[] =
  {
    {__NR_read, "read"},
    {__NR_write, "write"},
    {__NR_open, "open"},
    {__NR_close, "close"},
    ...
    {END, NULL}
  };
```

## Limitations

- x86-64 only: registers, instruction decoding and ELF parsing assume 64-bit code.
- Only the `syscall` instruction is recognised as a system call (not `int 0x80` or `sysenter`).
- Call targets are compared with the addresses stored in the ELF file, with no load address added. Position-independent executables (the default output of most current compilers) are therefore not resolved; build the programs you want to trace with `-no-pie`, as the Makefile does for `fct_test` (for example `gcc -no-pie -o my_program my_program.c`).

## Project structure

```text
.
├── main.c             Argument parsing
├── process_follow.c   Start a command or attach to a PID
├── ftrace.c           Single-step loop, instruction decoding, signal handling
├── call.c             ELF symbol and relocation reading (libelf)
├── modrm.c, sib.c     ModR/M and SIB decoding for indirect calls
├── syscall.c          System call name lookup
├── signal.c           Signal name lookup
├── syscalls_tab.c     System call table (generated by syscalls_tab.sh)
├── signals_tab.c      Signal table
├── dotty.c            graph.dot generation and dotty launch
├── xfunctions.c       Checked wrappers around system and library calls
├── include/           Headers
├── lib/               Prebuilt libelf.so (32-bit)
├── test/main.c        Test program (fct_test)
├── img/               Preview image
└── Makefile
```

## License

Distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0). See [`LICENSE`](LICENSE) for more information.
