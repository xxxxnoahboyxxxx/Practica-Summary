# SHP: Debugging and Sniffing Study Guide

This guide summarizes the syllabi **“Debugging with GDB and Ghidra”** and **“Sniffing with strace and ltrace.”** It covers observing program behavior and runtime state in authorized course exercises. General exam preparation is kept in [SHP Practical Exam Preparation](./SHP_Practical_Exam_Preparation.md).

**Quick reference:** See [SHP Tool Cheat Sheet — GDB Commands](./SHP_Tool_Cheat_Sheet.md#gdb-cheat-sheet) for a condensed GDB command reference during the exam.

## 1. Choose the observation tool

| Question | Tool | What it shows |
|---|---|---|
| Which operating-system services does a program request? | `strace` | System calls, arguments, and return values |
| Which dynamically linked library functions does it call? | `ltrace` | Library calls and their arguments/return values, when interceptable |
| What instruction or function is executing, and what is in memory/registers at that point? | GDB/GEF or the Ghidra Debugger | A controllable, paused view of execution |
| Where is the behavior in the binary, and how does it relate to code and data? | Ghidra CodeBrowser and Debugger | Static listing/decompilation connected to live execution |

Tracing is useful for observing a run with relatively little interaction. A debugger is useful when you need to pause at a selected point, step through execution, or inspect a specific part of the process state.

## 2. Tracing system and library calls

### `strace`

`strace` intercepts system calls made by a process. It prints the calls and arguments, together with the return value. The syllabus demonstrates running an ordinary program under `strace` and redirecting its diagnostic output, which is written to standard error:

```bash
strace ls 2> trace.log
```

Useful interpretation points:

- Startup traces include work done to load the executable and its shared libraries; not every line represents application-level behavior.
- Look for file-opening calls and subsequent memory-mapping calls when investigating how shared libraries are loaded.
- `mmap()` arguments describe the requested mapping; consult `man mmap` to interpret them rather than guessing.
- A system call made by a Linux program may originate in a library wrapper such as one in `libc`, even if the application itself did not issue the low-level operation directly.
- The syllabus exercise asks you to look up the `strace` option that prints the instruction pointer and compare the resulting trace.

Start with a short, representative run. Use the man page (`man strace`) to find options for the specific information you need; broad traces can be noisy.

### `ltrace`

`ltrace` reports calls to dynamically linked libraries. It can expose useful call boundaries and argument values, for example when a program delegates a comparison or file operation to a library routine.

Important limitations:

- It is not a system-call tracer; use `strace` for kernel interface activity.
- It works by intercepting library calls and depends on suitable dynamic-linking information, including PLT relocations in the setup described by the syllabus.
- Linking choices such as eager binding can affect whether the calls are available to `ltrace`.
- Absence of a call in the output is not proof that the behavior is absent: the routine may be statically linked, inlined, or otherwise not intercepted.

Try `ltrace` on simple programs first, then compare its output with the system-call trace and the course binaries.

## 3. Debugger concepts

A debugger controls a running process (the **debuggee**) so you can pause it, resume it, execute one instruction or procedure at a time, and inspect its state. It can start a new process or attach to a running one, subject to operating-system permissions.

Key features:

- **Software breakpoint:** stops at a selected instruction by temporarily replacing it with a trap instruction. This changes code while the breakpoint is active.
- **Hardware breakpoint:** uses processor debug support without replacing the instruction. Hardware resources are limited and may not be available in virtualized environments.
- **Watchpoint:** stops when a selected memory location is read, written, or either. Watchpoints can also be limited by hardware support.
- **Stepping:** advances by instruction or, when debug information permits, by source line; stepping can enter or step over calls.
- **Process control:** stop, resume, or switch between threads.
- **Inspection:** examine registers, memory, stack, and the current instruction.
- **Signals/exceptions:** observe how execution responds to them.

Debugger attachment changes aspects of the process environment and can affect behavior. This is why a program may behave differently under a debugger. The syllabus discusses anti-debugging as a limitation and security topic; for practical analysis, record the observed behavior and avoid assuming that a paused run is identical to an uninstrumented run.

## 4. GDB and GEF quick reference

The course VM's GDB includes GEF. Commands such as `context` and `pie break` are GEF-specific; ordinary GDB installations may not provide them. Use `help <command>` and `help gef` in the course environment.

### Start and control execution

```text
gdb PATH_TO_EXECUTABLE
gdb --pid PID
run [arguments]
set args ARGUMENTS
start
continue
stepi [count]       # execute instruction(s), stepping into calls
nexti [count]       # execute instruction(s), stepping over calls
finish              # run until the current function returns
quit
```

Use the program's expected arguments and working directory. When attaching, identify the intended process and check that the current thread is the one you want to inspect.

### Inspect state and set stops

```text
context
print /x $register
x /FMT ADDRESS
break *ADDRESS
break FUNCTION
info break
disable N
enable N
watch *ADDRESS      # stop on writes
rwatch *ADDRESS     # stop on reads
awatch *ADDRESS     # stop on reads or writes
info threads
thread ID
```

- `context` is a GEF summary of runtime context.
- In `print`, formats include hexadecimal (`x`), decimal (`d`), and binary (`t`).
- `x` examines memory; choose a format and type suited to the data.
- `pie break OFFSET` is a GEF convenience for setting a breakpoint by binary offset in position-independent code. It is not standard GDB syntax.
- A watchpoint generally reports the stop after the instruction that triggered it; the instruction pointer may therefore already refer to the next instruction.
- Watchpoint behavior and available count depend on the target and hardware.

The syllabus also describes commands for changing registers, memory, instruction flow, or code. Those are state-modification features rather than observation commands; understand their effects and use them only in the designated, disposable course exercises.

## 5. Debugging in Ghidra

The Ghidra Debugger connects a live process to the program's static analysis. Its central advantage is that the Listing, Decompiler, and other CodeBrowser information can be viewed alongside the running state.

### Launching and attaching

- Open the Debugger tool for the program, then configure a debugger connection (the course lab uses GDB).
- When launching, set the program arguments in the launch configuration.
- Ghidra's debugger process may start in a different working directory from the one used to launch Ghidra. Use appropriate paths for input files.
- The embedded Terminal may display GEF colors/formatting poorly. The syllabus recommends disabling automatic GEF loading in `~/.gdbinit` before using that terminal if its display is problematic.
- For an already-running process, establish a GDB session without a target, find the process in the model, and attach; alternatively, use the process ID with GDB.

### Views and breakpoint terminology

- **Registers:** current register values and flags.
- **Listing / Decompile:** static code views connected to the active execution location.
- **Stack / Watches / Bytes:** inspect relevant memory and values.
- **Breakpoints:** manage and enable/disable execution stops.
- **Models / Objects / Connections:** inspect the debugger session and target process.

Ghidra labels data watchpoints as **READ**, **WRITE**, or **READ,WRITE breakpoints**; these correspond to GDB's `rwatch`, `watch`, and `awatch`. **eXecute breakpoints** correspond to ordinary instruction breakpoints and may be hardware or software breakpoints.

Confirm that a breakpoint is enabled in the Breakpoints window. Ghidra distinguishes the program's static address view from runtime addresses: the Listing address includes the image base chosen in Ghidra and may not equal the loaded address. Check the image base and debugger mapping before using an address in a command. The syllabus demonstrates setting the image base to zero to make file offsets easier to use with GEF's `pie break`.

### Inspecting a value

1. Use static analysis to identify the relevant function, instruction, or variable.
2. Set an execution breakpoint at an appropriate point and run the target with the expected inputs.
3. When execution pauses, inspect registers, stack, memory, or a typed watch.
4. Relate the runtime value to the Listing/Decompiler, and check its type and location.
5. Remember that a local variable may only have a meaningful location while its containing function is active.

Ghidra watches can display typed expressions. Global symbols can be used directly; local decompiler variables may need to be resolved to their current register or memory location. Arrays require an appropriate pointer and size interpretation.

## 6. A practical observation workflow

1. **State the question:** system call, library call, branch, value, or execution point?
2. **Choose the narrowest view:** `strace`, `ltrace`, GDB, or the Ghidra Debugger.
3. **Run with known inputs and environment:** record arguments, working directory, and any relevant file paths.
4. **Reduce noise:** focus a trace or set one useful breakpoint instead of browsing an entire run.
5. **Correlate evidence:** connect a trace event to a function, or a debugger value to a static instruction.
6. **Verify:** repeat with a controlled input or check the relevant return value, memory mapping, or instruction.

## 7. Syllabus exercises to rehearse

- Run `strace` on a simple program, inspect loader/library activity, look up the instruction-pointer option, and save standard-error output to a log.
- Use the `openat()` and `mmap()` sequence to identify where a shared library is opened and its executable mapping is established.
- Compare library-call traces from `ltrace` on simple programs and course binaries; consider why a call may not appear.
- Repeat the GDB lab using Ghidra's Debugger. Explore Breakpoints, Registers, Watches, Stack, and Models.
- Practice setting a stop, resuming, stepping, and confirming which static instruction corresponds to the current runtime location.

## Source

- [Debugging with GDB and Ghidra - Syllabus.pdf](./PDF%27s/Debugging%20with%20GDB%20and%20Ghidra%20-%20Syllabus.pdf)
- [Sniffing with strace and ltrace - Syllabus.pdf](./PDF%27s/Sniffing%20with%20strace%20and%20ltrace%20-%20Syllabus.pdf)
