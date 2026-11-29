# SHP Practical Exam: Tool Cheat Sheet

Quick reference for Frida 17 API and Ghidra during the practical exam. Keep this open while working through tasks.

---

## Frida 17 API Quick Reference

### Process and Module Information

| Task | API |
| --- | --- |
| Get the main executable | `Process.mainModule` (`.base`, `.size`, `.enumerateRanges('r-x')`) |
| Get a libc function | `Module.getGlobalExportByName('strcmp')` |
| Calculate PIE address at runtime | Ghidra offset + `Process.mainModule.base` |

### Hooking and Interception

| Task | API |
| --- | --- |
| Hook a function (intercept calls) | `Interceptor.attach(addr, { onEnter(args) {…}, onLeave(retval) {…} })` |
| Replace a function entirely | `Interceptor.replace(addr, new NativeCallback(() => 0, 'int', []))` |
| Call a function directly | `new NativeFunction(addr, 'void', ['pointer', 'uint32'])(p, 42)` |

### Inspection and Debugging

| Task | API |
| --- | --- |
| Get the return address (who called me?) | `this.returnAddress` |
| Print a call stack | `Thread.backtrace(this.context)` |
| Decode an instruction | `Instruction.parse(p)` → `.mnemonic`, `.operands`, `.next` |

### Memory Access

| Task | API |
| --- | --- |
| Read a C string | `p.readCString()` |
| Read a 32-bit value | `p.readU32()` |
| Read a pointer | `p.readPointer()` |
| Read N bytes as array | `p.readByteArray(n)` |
| Write a 32-bit value | `p.writeU32(1)` |
| Write a UTF-8 string | `p.writeUtf8String('x')` |
| Write bytes | `p.writeByteArray([...])` |
| Dump hex | `hexdump(p, { length: 64 })` |

### Memory and Search

| Task | API |
| --- | --- |
| Pointer arithmetic | `p.add(8)`, `p.sub(base)`, `p.equals(q)`, `ptr('0x1234')` |
| Allocate memory | `Memory.alloc(48)` |
| Search memory for pattern | `Memory.scanSync(base, size, '46 4c 41 47 ?? 7b')` |
| List memory regions | `Process.enumerateRanges('rw-')` |
| Monitor memory access | `MemoryAccessMonitor.enable({ base, size }, { onAccess(d) {…} })` |

### Key Formula

**For PIE binaries:** Runtime address = `Process.mainModule.base.add(Ghidra_offset)`

- Ghidra default base for PIE: `0x100000`
- Actual runtime base: varies; use `Process.mainModule.base` to get it

---

## Ghidra Cheat Sheet

### File and Project Management

| Action | Shortcut | Menu |
| --- | --- | --- |
| New Project | `Ctrl+N` | File → New Project |
| Open Project | `Ctrl+O` | File → Open Project |
| Close Project | `Ctrl+W` | File → Close Project |
| Save Project | `Ctrl+S` | File → Save Project |
| Import File | `I` | File → Import File |
| Export Program | `O` | File → Export Program |
| Open File System | `Ctrl+I` | File → Open File System |

### Help and Customization

| Action | Shortcut | Menu |
| --- | --- | --- |
| Ghidra Help | `F1` | Help → Contents |
| About Ghidra | — | Help → About Ghidra |
| About Program | — | Help → About *program name* |
| Preferences | — | Edit → Tool Options |
| Set Key Binding | `F4` | — |
| Processor Manual | ❖ (right-click) | Processor Manual |

### Markup and Code Annotation

| Action | Shortcut | Menu |
| --- | --- | --- |
| Undo | `Ctrl+Z` | Edit → Undo |
| Redo | `Ctrl+Shift+Z` | Edit → Redo |
| Save Program | `Ctrl+S` | File → Save *program name* |
| Disassemble | `D` | ❖ → Disassemble |
| Clear Code/Data | `C` | ❖ → Clear Code Bytes |
| Add Label | `L` (address field) | ❖ → Add Label |
| Edit Label | `L` (label field) | ❖ → Edit Label |
| Rename Function | `L` (function name field) | ❖ → Function → Rename Function |
| Remove Label | `Del` (label field) | ❖ → Remove Label |
| Remove Function | `Del` (function name field) | ❖ → Function → Delete Function |
| Patch Instruction | `Ctrl+Shift+G` | ❖ → Patch Instruction |

### Data Type Definition

| Action | Shortcut | Menu |
| --- | --- | --- |
| Define Data | `T` | ❖ → Data → Choose Data Type / *type* |
| Repeat Define Data | `Y` | ❖ → Data → Last Used: *type* |
| Cycle Integer Types | `B` | ❖ → Data → Cycle (byte, word, dword, qword) |
| Cycle String Types | `'` | ❖ → Data → Cycle (char, string, unicode) |
| Cycle Float Types | `F` | ❖ → Data → Cycle (float, double) |
| Create Array | `[` | ❖ → Data → Create Array |
| Create Pointer | `P` | ❖ → Data → pointer |
| Create Structure | `Shift+[` (on selection) | ❖ → Data → Create Structure |

### Variable and Type Editing (in Decompiler)

| Action | Shortcut | Menu |
| --- | --- | --- |
| Rename Variable | `L` | ❖ → Rename Variable |
| Retype Variable | `Ctrl+L` | ❖ → Retype Variable |

### Navigation

| Action | Shortcut | Menu |
| --- | --- | --- |
| Go To | `G` | Navigation → Go To |
| Back | `Alt+←` | — |
| Forward | `Alt+→` | — |
| Toggle Search Direction | `Ctrl+Alt+T` | Navigation → Toggle Code Unit Search Direction |
| Next Instruction | `Ctrl+Alt+I` | Navigation → Next Instruction |
| Next Data | `Ctrl+Alt+D` | Navigation → Next Data |
| Next Undefined | `Ctrl+Alt+U` | Navigation → Next Undefined |
| Next Label | `Ctrl+Alt+L` | Navigation → Next Label |
| Next Function | `Ctrl+Alt+F` / `Ctrl+↓` | Navigation → Next Function |
| Previous Function | `Ctrl+↑` | Navigation → Go To Previous Function |
| Next Non-function Instruction | `Ctrl+Alt+N` | Navigation → Next Instruction Not In a Function |
| Next Different Byte Value | `Ctrl+Alt+V` | Navigation → Next Different Byte Value |
| Next Bookmark | `Ctrl+Alt+B` | Navigation → Next Bookmark |

### Windows and Panels

| Window | Shortcut | Menu |
| --- | --- | --- |
| Bookmarks | `Ctrl+B` | Window → Bookmarks |
| Byte Viewer | — | Window → Bytes: *program name* |
| Function Call Trees | — | Window → Function Call Trees |
| Data Types | — | Window → Data Type Manager |
| Decompiler | `Ctrl+E` | Window → Decompile: *function name* |
| Function Graph | — | Window → Function Graph |
| Script Manager | — | Window → Script Manager |
| Memory Map | — | Window → Memory Map |
| Register Values | `V` | Window → Register Manager |
| Symbol Table | — | Window → Symbol Table |
| Symbol References | — | Window → Symbol References |
| Symbol Tree | — | Window → Symbol Tree |

### Search Operations

| Action | Shortcut | Menu |
| --- | --- | --- |
| Search Memory | `S` | Search → Memory |
| Search Program Text | `Ctrl+Shift+E` | Search → Program Text |
| Search For Matching Instructions | — | Search → For Matching Instructions |
| Search For Address Tables | — | Search → For Address Tables |
| Search For Direct References | — | Search → For Direct References |
| Search For Instruction Patterns | — | Search → For Instruction Patterns |
| Search For Scalars | — | Search → For Scalars |
| Search For Strings | — | Search → For Strings |

### Miscellaneous

| Action | Shortcut | Menu |
| --- | --- | --- |
| Program Differences | `2` | Tools → Program Differences |
| Rerun Script | `Ctrl+Shift+R` | — |
| Cross References | — | ❖ → References → Show References to *context* |

### Symbol Legend

- `❖` = right-click context menu
- `Ctrl` = command `⌘` on Macintosh
- Shortcuts work in the active window context

---

## Quick Workflow Reminders

### Finding a Function in Ghidra

1. Use **Symbol Table** (Window → Symbol Table) to browse all functions
2. Or search by name: **Search → Program Text** (`Ctrl+Shift+E`)
3. Jump to it: **Navigation → Go To** (`G`) and type address or name

### Finding a String in Ghidra

1. Use **Search → For Strings** to list all strings
2. Right-click on a string to show its **Cross References** (`❖` → References)
3. This shows all code that references that string

### Hooking a Function with Frida

```javascript
// Get the function address in Ghidra, convert to runtime address
let addr = Module.getGlobalExportByName('strcmp'); // or ptr('0x...')

Interceptor.attach(addr, {
  onEnter(args) {
    console.log('strcmp called with:', args[0].readCString(), args[1].readCString());
  },
  onLeave(retval) {
    console.log('strcmp returned:', retval);
  }
});
```

### Patching Bytes in Ghidra

1. Right-click the instruction → **Patch Instruction** (`Ctrl+Shift+G`)
2. Or manually edit bytes in the **Byte Viewer** window
3. Save the program: `Ctrl+S`
4. Export the patched binary: **File → Export Program** (`O`)

---

---

## GDB Cheat Sheet

**Tip:** Pressing **Enter** repeats the previous command—useful for stepping through a program.

### Execution Control

| Task | Command |
| --- | --- |
| Run with arguments | `run arglist` |
| Run with current arguments | `run` |
| Set command-line arguments | `set args arglist` |
| Run until main/entry point | `start` |
| Continue until next breakpoint | `continue` (or `c`) |
| Step into next instruction | `stepi` or `si` |
| Step over next instruction | `nexti` or `ni` |
| Finish current function | `finish` (or `fin`) |
| Quit GDB | `quit` (or `q`) |

### Displaying State

| Task | Command |
| --- | --- |
| Show full runtime context (stack, registers, instructions) | `context` |
| Print register value (e.g., `$rax` in hex) | `print /x $rax` |
| Print register in decimal | `print /d $rax` |
| Print register in binary | `print /t $rax` |
| Examine memory at address (hex) | `x /x addr` |
| Examine memory at address (string) | `x /s addr` |
| Examine memory in instructions | `x /i addr` |

### Breakpoints and Watchpoints

| Task | Command |
| --- | --- |
| Set breakpoint at address | `break *addr` |
| Set breakpoint at function | `break *foo` |
| Set breakpoint at PIE offset (from binary start) | `pie break addr` |
| List all breakpoints | `info break` |
| Disable breakpoint N | `disable N` |
| Enable breakpoint N | `enable N` |
| Ignore breakpoint N for X hits | `ignore N X` |
| Set read-write watchpoint | `watch *addr` |
| Set read-only watchpoint | `rwatch *addr` |

### Tampering with Code and Data

| Task | Command |
| --- | --- |
| Jump to address and continue | `jump *addr` |
| Assemble instruction at address | `assemble --mode 64 --arch x86 --overwrite-location addr insn` |
| Set register value | `set variable $rax = 0x1234` |
| Modify processor flags (eflags) | `set variable $eflags = 0x246` |
| Set memory value | `set variable *addr = 0x42` |

**Warning:** `assemble` can overwrite adjacent instructions. Read the manual before use.

---

## Exam Time-Saving Tips

- **Ghidra**: Use keyboard shortcuts to avoid menu clicks. Practice `G` (Go To), `D` (Disassemble), `L` (Label), `S` (Search).
- **GDB**: Press Enter to repeat the last command. Use `nexti`/`stepi` to step through execution efficiently.
- **Frida**: Keep common patterns memorized: hook attach, read memory, write memory, call function.
- **PIE binaries**: Always add `Process.mainModule.base` to Ghidra offsets when targeting runtime.
- **Testing**: Use `hexdump()` and `readCString()` to verify memory modifications worked.
