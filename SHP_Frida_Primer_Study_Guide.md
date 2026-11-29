# SHP: Frida Primer Study Guide

This guide summarizes **“Frida Primer.”** It covers the primer's mental model, setup, JavaScript basics used in hooks, address calculation, instrumentation and memory APIs, troubleshooting, and practice exercises. The primer's VaultD lab is not solved here.

**📌 Quick reference:** See the [SHP Tool Cheat Sheet](./SHP_Tool_Cheat_Sheet.md#frida-17-api-quick-reference) for Frida 17 API at a glance.

## 1. Frida's role and mental model

Frida injects an agent into a native process. The agent runs JavaScript inside the target's address space, so a script can inspect arguments and memory or influence a function while it executes. This differs from:

- **`LD_PRELOAD`:** Frida needs no interposer library to compile and can target functions at runtime-selected addresses.
- **`strace` / `ltrace`:** Frida is not limited to system-call or dynamically linked library boundaries.
- **GDB:** Frida scripts can act at a point in execution without stopping the target for interactive inspection.
- **Ghidra:** Ghidra helps locate and understand code statically; Frida observes that code at runtime. The two tools complement each other.

There are two sides:

- **Target:** the native program being analyzed.
- **Agent:** Frida's injected runtime and the JavaScript executing in the target.
- **Host:** the CLI or driver that loads scripts and displays output.

## 2. Spawn or attach

Use **spawn** when you need hooks installed before the program runs:

```sh
frida -f ./prog -l hook.js
```

By default, Frida resumes the program after loading the script. Add `--pause` to stop at the entry point and resume manually from the REPL with `%resume`.

Use **attach** when the process is already running:

```sh
frida -n prog -l hook.js
frida -p <pid> -l hook.js
```

For an interactive program, run it in one terminal and attach from another; this avoids the target and Frida REPL competing for stdin. Attach while the program is waiting for input if the behavior of interest has not happened yet.

For an edit/run loop, put code in a `.js` file and load it with `-l`. The REPL can evaluate expressions, call script functions, and reload edited code with `%reload`. `console.log()` output appears in the host terminal.

## 3. Finding a function address

### Exported functions

Frida can resolve exported functions by name:

```js
const libc = Process.getModuleByName("libc.so.6");
const openAddr = libc.getExportByName("open");
const strcmpAddr = Module.getGlobalExportByName("strcmp");
```

Use `findExportByName` or `findGlobalExportByName` when a missing symbol should return `null` rather than throw. Name-based lookup only works when the function is exported.

### Internal functions and globals: Ghidra offset plus module base

For an internal or stripped function, use its offset from the module's image base in Ghidra, then add that offset to the module's runtime base. This accounts for PIE and ASLR:

```js
const m = Process.getModuleByName("prog");
const funcAddr = m.base.add(0x1234);
```

Do not paste a Ghidra absolute address directly into the script. If Ghidra's image base is `0x100000`, subtract it from the displayed address to get the offset. The same base-plus-offset method applies to globals.

To map a runtime address back to Ghidra, subtract the runtime module base to get the offset, then add Ghidra's image base. `DebugSymbol.fromAddress()` can provide the nearest symbol for addresses in libraries.

## 4. The central primitive: `Interceptor.attach`

`Interceptor.attach` runs callbacks around a function while allowing the original function to execute:

```js
Interceptor.attach(targetAddr, {
  onEnter(args) {
    // Inspect or save arguments.
  },
  onLeave(retval) {
    // Inspect or replace the return value.
  }
});
```

Arguments are `NativePointer` values. Interpret each according to the function's prototype in Ghidra—for example, read a C string with `args[0].readUtf8String()` or convert an integer with `args[0].toInt32()`. Save values on `this` in `onEnter` when they are needed in `onLeave`; that state belongs to the individual call.

Read data at the moment it is meaningful:

- For an **input buffer** the function may overwrite or free, inspect it in `onEnter`.
- For an **output buffer**, save its pointer in `onEnter` and inspect the produced data in `onLeave`; use the return value to determine how many bytes were produced.

To change an integer return value, wrap it as a pointer:

```js
retval.replace(ptr(0));
```

The primer cautions against passing a bare JavaScript number to `replace()`.

For a library hook called by many functions, `this.returnAddress` identifies the caller's return location. `Thread.backtrace(this.context, Backtracer.ACCURATE)` can provide a fuller call chain. Convert addresses to module offsets to find the caller in Ghidra.

## 5. Reconnaissance with `frida-trace`

`frida-trace` quickly surveys calls to named functions and creates editable handlers:

```sh
frida-trace -f ./prog -i "strcmp"
frida-trace -f ./prog -i "str*"
```

For a stripped binary, trace by module and Ghidra-derived offset:

```sh
frida-trace -f ./prog -a 'prog!0x1234'
```

Use it to establish which functions are called and what data flows through them, then write a focused `Interceptor` script for more involved observation or modification. The primer recommends observing first and changing behavior only after confirming the hook and data interpretation.

## 6. Replacing or calling functions

Use `Interceptor.replace` when the original function should be replaced. Frida calls the replacement through a `NativeCallback`, whose declared return and argument types must exactly match the native prototype:

```js
const replacement = new NativeCallback(function (a, b) {
  return 1;
}, "int", ["int", "int"]);

Interceptor.replace(targetAddr, replacement);
Interceptor.flush();
```

To preserve access to the original behavior, create a matching `NativeFunction` before replacing the target and call it from the replacement. `NativeFunction` can also call a function the program does not ordinarily call. Recover the prototype in Ghidra first; a wrong signature, argument count, or pointer type can crash the target.

Prefer `attach` as the initial, lower-risk approach when observation or a small argument/return adjustment is enough. Use `replace` when you need to provide the function's behavior yourself.

## 7. Reading, writing, and searching memory

`NativePointer` methods provide typed memory access and pointer arithmetic:

```js
const value = p.readU32();
const text = p.readUtf8String();
const bytes = p.readByteArray(16);
const next = p.add(8);
```

Use methods such as `readPointer()`, `readS32()`, `writeU32()`, `writePointer()`, and `writeUtf8String()` as appropriate. Do not use ordinary JavaScript `+` for pointer arithmetic. Use `hexdump(pointer, { length: 32 })` to inspect a buffer.

Useful applications from the primer:

- **Inspect a buffer at its point of use:** hook the function receiving it, then read or dump it while it is available.
- **Change data:** write a value to writable memory such as a global, heap object, or stack buffer. Code and read-only constants are not writable this way.
- **Reconstruct a struct:** compare a hexdump with known program output, account for little-endian fields and pointer-sized values, then validate the proposed offsets against multiple objects.
- **Allocate arguments:** `Memory.alloc()` and `Memory.allocUtf8String()` create memory inside the target. Keep allocations referenced for as long as native code may use them, and initialize every field.
- **Search mapped memory:** enumerate ranges and use `Memory.scanSync()` with a byte pattern; `??` matches any byte. Search is most useful for values that persist long enough to be found.

The primer cautions that a memory hit only gives an address containing the value; if it is a struct field, use the known field offset to infer the structure's start.

## 8. Instrumentation visibility and API version

Frida is not invisible. Attaching or replacing a function changes its entry instructions, and the injected agent and extra threads may be visible through process mappings or thread information. A program may check for instrumentation and alter its behavior. Compare observations carefully; plausible output does not prove that the program behaved normally.

To remove hooks, call `Interceptor.detachAll()` or unload the script by quitting the REPL.

The primer targets **Frida 17**. Older tutorials may use removed static APIs. For example:

| Older tutorial form | Frida 17 form |
|---|---|
| `Module.getExportByName(mod, name)` | `Process.getModuleByName(mod).getExportByName(name)` |
| `Module.findBaseAddress(mod)` | `Process.getModuleByName(mod).base` |
| `Memory.readU32(p)` | `p.readU32()` |
| `Memory.writeU32(p, v)` | `p.writeU32(v)` |
| `Process.enumerateModulesSync()` | `Process.enumerateModules()` |
| `Module.findExportByName(null, name)` | `Module.findGlobalExportByName(name)` or `Module.getGlobalExportByName(name)` |

## 9. A reliable Ghidra-to-Frida workflow

1. In **Ghidra**, identify the function, its offset from the image base, its prototype, and the behavior that matters.
2. In Frida, install a hook that only logs. Confirm that it fires at the expected time and that the arguments are interpreted correctly.
3. Only after that, change one thing: an argument, a return value, memory, or the whole function.
4. Run again and compare the observed behavior with the hypothesis.
5. If the result is wrong, verify the address calculation, prototype, data type, and timing before adding complexity.

This observe-first process catches incorrect offsets and signatures before they become harder-to-diagnose crashes.

## 10. Common issues

- **Attach denied:** the system's ptrace restrictions may prevent attach; spawn mode may be suitable.
- **Crash when a hook installs:** check for a Ghidra absolute address used instead of `module.base + offset`, or a mismatched native signature.
- **Hook does not fire:** the call may already have happened, or the selected function may not be the one used. Spawn early or verify the call path.
- **String appears invalid:** check whether the argument is a pointer-to-pointer and verify the prototype.
- **64-bit value is wrong:** do not force pointers or wide integers into ordinary JavaScript numbers.
- **Memory access violation:** verify the pointer and field offset; `Process.findRangeByAddress()` can help check a mapping before reading.
- **Frida 17 “undefined is not a function”:** replace removed static API calls with the current instance/pointer methods.
- **Unexpected signed bitwise result:** JavaScript bitwise operations use signed 32-bit values; `>>> 0` converts a result to unsigned 32-bit.
- **Program behaves differently under Frida:** consider whether it detects instrumentation.

## 11. Practice checklist from the primer

Use the primer's toy program to practise the mechanics before applying them in the course lab:

- Spawn a process and attach to an already-running process.
- Hook a library call and inspect an argument.
- Calculate a runtime address from a Ghidra offset.
- Log arguments and a return value, then replace the return value.
- Replace a toy function with a correctly typed callback and preserve the original.
- Dump an input or output buffer at the appropriate callback.
- Identify a caller from a library hook's return address.
- Read and change a global, and inspect a linked structure from memory.
- Call a function with `NativeFunction` and find a persistent value with a memory scan.

The toy exercises teach Frida's primitives; the primer explicitly leaves solving the VaultD lab to the lab itself.

## Review prompts

1. When is spawn preferable to attach?
2. How do you translate a Ghidra address into a runtime address under ASLR?
3. When should a buffer be read in `onEnter` rather than `onLeave`?
4. What information must match between a native function and its `NativeCallback`?
5. How does `frida-trace` differ from a hand-written `Interceptor` script?
6. Why should a memory allocation remain referenced by the script?
7. Name two ways a program can observe that Frida is present.
8. What is the recommended sequence before modifying runtime behavior?

## Source

- [SHP Frida Primer.pdf](<./PDF's/SHP Frida Primer.pdf>)
