# SHP Practical Exam: All-Tools Command Quick Reference

One place to look up the commands, commonly used options, Ghidra actions, and Frida APIs covered by the practical-exam study materials. This is a task-focused reference, not a replacement for `man <command>` or the tool's built-in help. Options can vary slightly between Linux distributions and tool versions.

Use only with course binaries and other systems you are authorized to analyze.

## 1. First look at a binary

Replace `binary` with the executable, object file, or library you are examining.

| Goal | Command | Useful options / notes |
| --- | --- | --- |
| Identify format and architecture | `file binary` | Heuristic overview: ELF/PE, architecture, bitness, endianness, PIE/static hints, and whether symbols appear stripped. Verify with `readelf` when needed. |
| Read ELF header | `readelf -h binary` | Type, architecture, entry point, and other header fields. |
| List ELF sections | `readelf -S binary` | Add `-W` for wide output. |
| List ELF segments | `readelf -l binary` | Program headers and loadable segments. |
| Inspect dynamic-link metadata | `readelf -d binary` | Dependencies and loader information. |
| Inspect relocations | `readelf -r binary` | `objdump -R binary` displays dynamic relocations. |
| Inspect symbols | `readelf -s binary` | `--dyn-syms` limits output to dynamic symbols. |
| Inspect ELF notes | `readelf -n binary` | Notes and build metadata. |
| Dump a section | `readelf -x .got binary` | Hex dump; `readelf -p .interp binary` prints strings from a section. |
| Inspect debug info | `readelf --debug-dump=info binary` | Useful when debug information is present. |
| Broad ELF report | `readelf -a binary` | Can be lengthy; use targeted queries first. |
| Disassemble executable sections | `objdump -d binary` | `-D` disassembles all sections, including data sections. |
| Interleave source and disassembly | `objdump -S binary` | Requires suitable debug information. |
| Show source file/line annotations | `objdump -l binary` | Requires suitable debug information. |
| Show symbols | `objdump -t binary` | Static symbols; `-T` for dynamic symbols; `-C` demangles C++ names. |
| Show relocations | `objdump -r binary` | `-R` for dynamic relocations. |
| Show sections / headers | `objdump -h binary` / `objdump -f binary` | `-p` shows private format headers. |
| Disassemble an address range | `objdump --start-address=0xSTART --stop-address=0xEND -d binary` | Restrict output to a region. |
| Hide raw instruction bytes | `objdump --no-show-raw-insn -d binary` | Useful when only assembly text is needed. |
| List shared-library dependencies | `ldd binary` | `-u` reports unused direct dependencies; `-r` resolves data and function relocations. Avoid running `ldd` on untrusted binaries in a security-sensitive environment. |
| Find printable strings | `strings binary` | `-n N` minimum string length; `-t x` prints hex file offsets; `-d` limits to initialized/loaded data. |
| Find 16-bit strings | `strings -e l binary` / `strings -e b binary` | `l` = little-endian, `b` = big-endian. |
| Search a string and record offset | `strings -t x binary` | Use the file offset with section/hex inspection; a file offset is not automatically a runtime address. |

### Useful interpretation reminders

- `UND` in a symbol table means the symbol is undefined in that file and must be resolved elsewhere.
- `.text` usually contains executable code; `.rodata` read-only constants; `.data` initialized writable data; `.bss` zero-initialized data.
- `.plt` and `.got` participate in dynamic function/data references. Dynamic imports may not reveal calls that were inlined, statically linked, or otherwise transformed.
- A file offset, ELF virtual address, Ghidra address, and runtime address are not interchangeable. For PIE, use the module's actual runtime base when calculating runtime addresses.

## 2. System-call and library-call tracing

### `strace`

```bash
strace ls 2> trace.log
strace -i ./program 2> trace.log
```

| Option / form | Meaning |
| --- | --- |
| `2> trace.log` | Redirect `strace` diagnostics (normally stderr) to a file. |
| `-i` | Print the instruction pointer for each system call. |
| `-o trace.log` | Write the trace to a file instead of stderr. |
| `-f` | Follow child processes created by fork/clone. |
| `-e trace=NAME` | Filter system calls, e.g. `-e trace=openat,mmap`. |

Use `strace -e trace=...` to reduce noise after a broad first run. Loader activity such as file opens and memory mappings can be part of startup rather than application-level behavior.
For syscall details, consult `man strace` and `man mmap`.

### `ltrace`

```bash
ltrace ./program
ltrace -e strcmp ./program
ltrace -o library.log ./program
```

| Option / form | Meaning |
| --- | --- |
| `-e NAME` | Trace selected library calls, e.g. `-e strcmp`. |
| `-o FILE` | Write output to a file. |
| `-f` | Follow child processes where supported by the installed version. |

`ltrace` targets dynamically linked library calls; it is not a system-call tracer. A missing call in its output does not prove that the behavior is absent: the function may be statically linked, inlined, or otherwise not intercepted. Do not combine `ltrace` with an `LD_PRELOAD` interposer for the lab workflow.

## 3. GDB / GEF

`context` and `pie break` below are GEF conveniences; they are not standard GDB commands. Check `help COMMAND` or `help gef` in the course VM.

### Start, run, and step

| Goal | Command |
| --- | --- |
| Start GDB on a program | `gdb ./program` |
| Attach by process ID | `gdb --pid PID` |
| Set command-line arguments | `set args ARGUMENTS` |
| Start execution (typically stop at `main`) | `start` |
| Run with arguments | `run ARGUMENTS` |
| Run with current arguments | `run` |
| Continue to the next stop | `continue` or `c` |
| Step one machine instruction, entering calls | `stepi` or `si` |
| Step one machine instruction, stepping over calls | `nexti` or `ni` |
| Run until the current function returns | `finish` or `fin` |
| Quit | `quit` or `q` |

`stepi N` and `nexti N` execute multiple instructions. Pressing Enter repeats the previous GDB command.

### Inspect registers and memory

| Goal | Command |
| --- | --- |
| GEF runtime summary | `context` |
| Show registers | `info registers` |
| Print register in hex / decimal / binary | `print /x $rax` / `print /d $rax` / `print /t $rax` |
| Examine memory | `x /FMT ADDRESS` |
| Read a C string | `x /s ADDRESS` |
| Decode instructions | `x /i ADDRESS` |

For `x /FMT ADDRESS`, `N` is an optional count, `F` is a format, and `U` is a unit size:

- Formats: `x` hex, `d` signed decimal, `u` unsigned decimal, `t` binary, `c` character, `s` string, `i` instruction.
- Unit sizes: `b` byte, `h` halfword, `w` word, `g` giant word (typically 8 bytes on a 64-bit target).
- Examples: `x/16xb ADDRESS` (16 bytes in hex), `x/4xw ADDRESS` (4 words in hex), `x/8i ADDRESS` (8 instructions).

### Breakpoints and watchpoints

| Goal | Command |
| --- | --- |
| Break at an address | `break *ADDRESS` |
| Break at a function | `break FUNCTION` |
| GEF breakpoint at PIE offset | `pie break OFFSET` |
| List breakpoints | `info break` |
| Disable / enable breakpoint N | `disable N` / `enable N` |
| Ignore the next X hits of breakpoint N | `ignore N X` |
| Stop when memory is written | `watch *ADDRESS` |
| Stop when memory is read | `rwatch *ADDRESS` |
| Stop on read or write | `awatch *ADDRESS` |
| List threads / select thread | `info threads` / `thread ID` |

A breakpoint stops at an instruction. A watchpoint stops when the selected memory location is accessed in the specified way. Hardware support and the number/size of watchpoints can be limited. A watchpoint may report after the triggering instruction has executed.

### Modify state (course exercise binaries only)

| Goal | Command |
| --- | --- |
| Change a register | `set variable $rax = 0x1234` |
| Change processor flags | `set variable $eflags = 0x246` |
| Change memory | `set variable *ADDRESS = 0x42` |
| Change instruction flow | `jump *ADDRESS` |
| Assemble over an address (GEF) | `assemble --mode 64 --arch x86 --overwrite-location ADDRESS INSTRUCTION` |

`assemble` can overwrite adjacent instructions; inspect instruction boundaries and the surrounding bytes first.

## 4. Ghidra CodeBrowser and Debugger

Shortcuts apply in the active window and may depend on context or key bindings. Use the context menu or menu path if a shortcut differs in your Ghidra version.

### Navigation, search, and analysis

| Goal | Action / shortcut |
| --- | --- |
| Go to address, label, or symbol | `G` |
| Disassemble at cursor | `D` |
| Search memory | `S` or Search → Memory |
| Search program markup/text | `Ctrl+Shift+E` |
| Search strings / scalars | Search → For Strings / Search → For Scalars |
| Find direct references / address tables | Search → For Direct References / Search → For Address Tables |
| Find matching instructions / instruction patterns | Search → For Matching Instructions / Search → For Instruction Patterns |
| Show cross-references | Right-click → References → Show References |
| Back / forward in navigation history | `Alt+Left` / `Alt+Right` |
| Open Decompiler | `Ctrl+E` |
| Open Function Graph | Window → Function Graph |
| Open Symbol Table | Window → Symbol Table |
| Open Bookmarks | `Ctrl+B` |

### Labels, data, and code editing

| Goal | Action / shortcut |
| --- | --- |
| Create/edit label | `L` at an address or label |
| Rename function | `L` on the function name |
| Add comment | `;` |
| Create function | `F` on a valid function entry |
| Define data | `T`, then choose a type |
| Repeat last data type | `Y` |
| Cycle integer data widths | `B` (byte/word/dword/qword) |
| Cycle string types | `"` |
| Cycle float types | `F` (context-dependent; can overlap with Create Function) |
| Create array / pointer | `[` / `P` |
| Rename / retype decompiler variable | `L` / `Ctrl+L` |
| Patch an instruction | `Ctrl+Shift+G` or right-click → Patch Instruction |
| Clear code/data before byte editing | `C` or right-click → Clear Code Bytes |
| Disassemble edited bytes | `D` or right-click → Disassemble |
| Undo / redo | `Ctrl+Z` / `Ctrl+Shift+Z` |
| Save project/program | `Ctrl+S` |
| Export modified program | `O` or File → Export Program; choose **Original File** format |

Editing in CodeBrowser changes the Ghidra database. Export the modified program before running the patched file.

### Debugger breakpoints and watches

- **eXecute breakpoint:** stops when execution reaches an instruction; equivalent in purpose to a GDB instruction breakpoint.
- **READ data breakpoint:** stops on memory reads; GDB equivalent `rwatch`.
- **WRITE data breakpoint:** stops on memory writes; GDB equivalent `watch`.
- **READ,WRITE data breakpoint:** stops on reads or writes; GDB equivalent `awatch`.
- A Ghidra **Watches** expression displays a value; it is not necessarily a memory-access watchpoint.
- Check that the breakpoint is enabled. Relate the static Listing address to the loaded runtime mapping before entering an address.

## 5. `LD_PRELOAD` interposition

### Build and run

```bash
gcc -shared -fPIC -o interposer.so interposer.c -ldl
LD_PRELOAD=./interposer.so ./target_program
```

| Part | Purpose |
| --- | --- |
| `-shared` | Build a shared library. |
| `-fPIC` | Generate position-independent code for the shared library. |
| `-o interposer.so` | Set output library name. |
| `-ldl` | Link dynamic-loader functions such as `dlsym`. |
| `LD_PRELOAD=...` | Ask the dynamic loader to load the interposer before normal libraries for this process. |

### Resolve and call the original function

```c
void *symbol = dlsym(RTLD_NEXT, "strncmp");
```

- `dlsym(handle, "symbol")` looks up a symbol address.
- `RTLD_NEXT` requests the next definition in the dynamic-linker search order, typically the original implementation behind the interposer.
- Declare a function pointer with the exact native signature, then invoke it when preserving original behavior.
- Inspect candidate library calls first with `ltrace ./program`; do not run the interposed program under `ltrace` for this lab workflow.

## 6. Frida 17

### CLI: spawn or attach

| Goal | Command | Notes |
| --- | --- | --- |
| Spawn a program and load a script | `frida -f ./program -l hook.js` | Script loads at startup; Frida normally resumes after loading. |
| Spawn and pause at entry | `frida -f ./program -l hook.js --pause` | Resume in the REPL with `%resume`. |
| Attach by process name | `frida -n program -l hook.js` | Attach to an already-running process. |
| Attach by PID | `frida -p PID -l hook.js` | Use when the process name is ambiguous. |
| Trace calls by function name | `frida-trace -f ./program -i "strcmp"` | `-i` includes matching functions; wildcards such as `"str*"` are useful. |
| Trace a function by module and offset | `frida-trace -f ./program -a 'program!0x1234'` | Use a module-relative offset for an internal/stripped function. |

Useful REPL commands: `%resume` resumes a paused target; `%reload` reloads the script. `-l FILE` loads a JavaScript file.

### Address lookup and PIE

```js
const module = Process.getModuleByName("libc.so.6");
const strcmpAddr = module.getExportByName("strcmp");
const globalAddr = Module.getGlobalExportByName("strcmp");

const main = Process.mainModule;
const runtimeAddress = main.base.add(0x1234); // Ghidra offset, not absolute address
```

- `Process.mainModule` provides the main executable's `.base`, `.size`, and memory ranges.
- `Process.getModuleByName(name)` returns a module; use `.base` and `.getExportByName(name)` for its exports.
- `Module.getGlobalExportByName(name)` looks up a global export. `findGlobalExportByName` / `findExportByName` can be used when a missing symbol should return `null`.
- Convert Ghidra's displayed address to an offset by subtracting Ghidra's image base; add that offset to the runtime module base. Do not paste a PIE absolute address directly into the script.

### Hook, replace, and call

```js
Interceptor.attach(address, {
  onEnter(args) {
    // args[0], args[1], ... are native arguments
    this.saved = args[0];
  },
  onLeave(retval) {
    // Inspect or replace the return value
  }
});
```

| API | Use |
| --- | --- |
| `Interceptor.attach(address, callbacks)` | Observe calls; `onEnter(args)` and `onLeave(retval)` run around the original function. |
| `Interceptor.replace(address, new NativeCallback(fn, returnType, argumentTypes))` | Replace a function; match its native prototype exactly. |
| `new NativeFunction(address, returnType, argumentTypes)` | Call a native function from the script. |
| `Interceptor.flush()` | Ensure pending interceptor changes are applied. |
| `Interceptor.detachAll()` | Remove installed hooks. |
| `this.returnAddress` | Identify the caller from inside an interceptor callback. |
| `Thread.backtrace(this.context)` | Get a call stack; `Backtracer.ACCURATE` can be supplied as the backtrace mode. |
| `Instruction.parse(pointer)` | Decode an instruction; inspect `.mnemonic`, `.operands`, `.next`. |

**Prototype reminder:** confirm native argument and return types in Ghidra before using `NativeCallback` or `NativeFunction`.

### Memory and pointers

| Task | Frida 17 API |
| --- | --- |
| C string | `p.readCString()` / `p.readUtf8String()` |
| 32-bit unsigned integer | `p.readU32()` / `p.writeU32(value)` |
| Pointer | `p.readPointer()` / `p.writePointer(value)` |
| Signed 32-bit integer | `p.readS32()` |
| Bytes | `p.readByteArray(length)` / `p.writeByteArray(bytes)` |
| UTF-8 string write | `p.writeUtf8String("text")` |
| Hex dump | `hexdump(p, { length: 64 })` |
| Pointer arithmetic | `p.add(offset)`, `p.sub(other)`, `p.equals(other)` |
| Parse pointer literal | `ptr("0x1234")` |
| Allocate memory | `Memory.alloc(size)`; `Memory.allocUtf8String(text)` |
| Find memory range for address | `Process.findRangeByAddress(p)` |
| Enumerate readable/executable ranges | `Process.enumerateRanges("r-x")` |
| Enumerate writable ranges | `Process.enumerateRanges("rw-")` |
| Search mapped memory | `Memory.scanSync(base, size, "46 4c 41 47 ?? 7b")` |
| Monitor accesses to a region | `MemoryAccessMonitor.enable({ base, size }, { onAccess(details) { ... } })` |

`??` in a scan pattern matches any byte. Keep allocated buffers referenced for as long as native code may use them. Read input buffers before the target overwrites them; inspect output buffers after the function produces them.

## 7. Scanmem

### Start and attach

```bash
sudo apt-get install scanmem -y
pgrep supertux
scanmem <pid>
scanmem $(pgrep supertux)
```

`pgrep <program_name>` returns process IDs matching a process name. If multiple PIDs are returned, choose the intended target explicitly.

### Interactive commands

| Input at scanmem prompt | Meaning |
| --- | --- |
| `<number>` | Search for the value; subsequent numeric searches narrow the current candidate set. |
| `list` | Show current matches and their addresses/values. |
| `set <value>` | Write the value to all current matches. |
| `update` | Refresh matches after a write. |
| `reset` | Clear matches and start a new search. |
| `help` | Show available commands. |

Typical loop: search current value → change it in the target → search the new value → repeat until candidates are manageable. To verify a write, use `set <value>`, then `update`, then `list`, and confirm the target reflects the change.

## 8. Tigress and Make

### Tigress command form

```bash
tigress --Compiler=/usr/bin/gcc \
        --Environment=x86_64:Linux:Gcc:13.3.0 \
        --Transform=<transformation> \
        --Functions=<function1>,<function2> \
        --out=output.c input.c
```

| Option | Meaning |
| --- | --- |
| `--Compiler=PATH` | Compiler Tigress should use. |
| `--Environment=ARCH:OS:COMPILER:VERSION` | Describe the target environment; use the course Makefile's value. |
| `--Transform=NAME` | Transformation to apply. |
| `--Functions=F1,F2` | Scope transformation to the named functions; exact accepted values depend on the transformation. |
| `--out=FILE` | Generated source/output file. |

Transformations can have additional parameters. Use the lab's Makefile and the Tigress transformation documentation for the exact syntax; do not assume every transformation accepts the same options.

### Build and verify lab targets

```bash
make obf_1.c
make task_1
make task_2
make task_3
make task_3b
make task_4
make clean
make clean; make
strings ./binary
strings ./binary | grep win
ltrace ./binary
```

Edit the Makefile target/arguments for the task, rebuild the target, and check the produced binary. Use `strings` for visible constants, Ghidra for instructions/control flow, and `ltrace` for visible library calls. A generated `.c` file is useful for understanding Tigress output, but verify the compiled binary too.

## 9. Quick tool choice

| Question | Start with |
| --- | --- |
| What kind of file is this? | `file`, then targeted `readelf` / `objdump` |
| What strings, symbols, imports, or relocations are present? | `strings`, `readelf`, `objdump` |
| Which system calls occur? | `strace` |
| Which dynamic library calls occur? | `ltrace` |
| What instruction/register/memory state exists at a chosen point? | GDB/GEF or Ghidra Debugger |
| Where is behavior and how does the code relate? | Ghidra CodeBrowser |
| Where is a changing value stored in process memory? | scanmem |
| How can a dynamic library call be intercepted? | `LD_PRELOAD` |
| How can a function or memory region be instrumented at runtime? | Frida |
| How can a C program be transformed for the lab? | Tigress via the Makefile |

## Related study guides

- [Executable Binaries and Libraries](./SHP_Executable_Binaries_and_Libraries_Study_Guide.md)
- [Disassemblers, Decompilers, and Ghidra](./SHP_Disassemblers_Decompilers_Ghidra_Practical_Exam_Study_Guide.md)
- [Debugging and Sniffing](./SHP_Debugging_and_Sniffing_Study_Guide.md)
- [Code Editing with Ghidra](./SHP_Code_Editing_with_Ghidra_Study_Guide.md)
- [Frida Primer](./SHP_Frida_Primer_Study_Guide.md)
- [Scanmem](./SHP_Scanmem_Study_Guide.md)
- [LD_PRELOAD Interposition](./SHP_LD_PRELOAD_Interposition_Study_Guide.md)
- [Tigress Obfuscation](./SHP_Tigress_Obfuscation_Study_Guide.md)
