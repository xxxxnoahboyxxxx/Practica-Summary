# SHP: Assembly Code Reading Skills Study Guide

This guide summarizes the in-scope x86/x64 assembly-reading material from **“Assembly code guide.pdf,”** a chapter from *Practical Reverse Engineering*. The **System Mechanism** section (book pages 25–36), including address translation and interrupts/exceptions, is intentionally excluded.

## 1. A practical way to read a snippet

Read assembly as a sequence of state changes. For each instruction, track:

1. **Inputs:** which registers, constants, or memory locations are read?
2. **Operation:** what arithmetic, data movement, or condition is performed?
3. **Outputs:** which registers, memory locations, and flags change?
4. **Control flow:** does execution continue, branch, call, or return?

Then connect nearby instructions into a higher-level pattern: a calculation, memory access, function call, conditional, loop, or data copy. Use surrounding code and called-function signatures to test your interpretation. Treat inferred names and types as hypotheses until supported by evidence.

## 2. Syntax, widths, and registers

### Intel and AT&T notation

The same instruction can be displayed in either syntax:

| Meaning | Intel | AT&T |
|---|---|---|
| Put immediate `0x20` in EAX | `mov eax, 0x20` | `movl $0x20, %eax` |
| Load from address in EAX into ECX | `mov ecx, [eax]` | `movl (%eax), %ecx` |
| Copy EAX to ECX | `mov ecx, eax` | `movl %eax, %ecx` |

- Intel syntax writes **destination, source**. AT&T writes **source, destination**.
- AT&T prefixes registers with `%`, immediates with `$`, and commonly uses an instruction suffix (`b`, `w`, `l`, `q`) for operand width.
- Square brackets in Intel syntax normally mean a memory access. `LEA` is the important exception: it calculates an address without loading from it.

### Operand widths

| Data size | x86 terminology | Example register |
|---|---|---|
| 8 bits | byte | `AL`, `BL` |
| 16 bits | word | `AX`, `BX` |
| 32 bits | double word | `EAX`, `EBX` |
| 64 bits | quad word | `RAX` (x64); in x86, some results use register pairs such as `EDX:EAX` |

On x86, `EAX` includes `AX`; `AX` includes `AH` and `AL`. On x64, `RAX` is 64 bits and its low 32 bits are `EAX`. Writing a 32-bit register such as `EAX` zeroes the upper 32 bits of the corresponding 64-bit register.

### Byte order: little-endian and big-endian

Endianness describes the order in which the bytes of a multi-byte value are stored in memory:

- **Little-endian:** least significant byte is stored at the lowest address.
- **Big-endian:** most significant byte is stored at the lowest address.

For the 32-bit value `0x12345678`, the bytes appear as:

| Address order | Bytes |
|---|---|
| Little-endian (x86/x64) | `78 56 34 12` |
| Big-endian | `12 34 56 78` |

The numeric value is still `0x12345678`; only its byte order in memory differs. This matters when interpreting memory dumps or multi-byte values in a disassembler.

Common x86 register roles are clues, not guarantees:

- `EAX`: common return-value register and arithmetic accumulator.
- `ECX`: often a loop or repeat count.
- `ESI` / `EDI`: often source / destination pointers, especially for string instructions.
- `EBP`: often a stack-frame base when frame pointers are used.
- `ESP`: stack pointer.
- `EIP` / `RIP`: instruction pointer; not an ordinary general-purpose register.

Compilers can reuse registers for different purposes. Confirm a register's role from its uses and data flow.

## 3. Data movement and memory addressing

`MOV` copies a value; it does not itself mean “move the address.”

```asm
mov eax, 5            ; EAX = 5
mov ecx, eax          ; ECX = EAX
mov ecx, [eax]        ; ECX = value stored at address EAX
mov [eax], ecx        ; store ECX at address EAX
mov eax, [esi+0x34]   ; load from a field/offset
```

In Intel syntax, `[...]` can express base-plus-offset or indexed addressing:

```asm
mov eax, [base + index*4 + 8]
```

This typically means read a value at `base + index*4 + 8`. The scaled index often indicates an array whose elements are four bytes wide. A repeated pattern of offsets from one base register can suggest fields in a structure; verify widths, offsets, and use sites before assigning a structure type.

`LEA` calculates the effective address:

```asm
lea eax, [ebp-0x20]   ; EAX = EBP - 0x20; does not read memory there
lea eax, [ecx+ecx*4]  ; EAX = ECX * 5
```

### Common move and extension patterns

- `MOVZX`: copy a smaller unsigned value and zero-extend it.
- `MOVSX` / `MOVSXD`: copy a smaller signed value and sign-extend it.
- `MOVSB`, `MOVSW`, `MOVSD`: copy byte, word, or double-word using implicit source/destination pointers.
- `REP MOVS*`: repeat a string move according to the count register (`ECX` on x86; `RCX` on x64). The direction flag controls whether the pointers advance or retreat.
- `SCAS*`: compare the accumulator value against data at the destination pointer; commonly used to scan.
- `STOS*`: store the accumulator value at the destination pointer; commonly used to fill memory.
- `LODS*`: load data from the source pointer into the accumulator.
- `REPNE SCASB` scanning for zero is a recognizable string-length pattern; `REP STOS*` with a zero accumulator often indicates buffer initialization.

The width matters: a `dword` store writes four bytes and can affect multiple adjacent smaller fields.

## 4. Arithmetic and bit operations

| Instruction family | Reading guide |
|---|---|
| `ADD`, `SUB` | Add/subtract source from destination |
| `INC`, `DEC` | Increment/decrement destination |
| `AND`, `OR`, `XOR`, `NOT` | Bitwise operations |
| `SHL` / `SAL`, `SHR`, `SAR` | Shift bits; shifts by powers of two can implement multiplication/division-like operations |
| `ROL`, `ROR` | Rotate bits; bits shifted off one side wrap around |
| `MUL`, `IMUL` | Unsigned / signed multiplication |
| `DIV`, `IDIV` | Unsigned / signed division |

Useful idioms:

- `xor eax, eax` clears EAX to zero.
- `and reg, 0` also clears the destination.
- `test reg, reg` sets flags based on whether the register is zero, without retaining an AND result.
- `and reg, mask` can isolate selected bits.
- `shl reg, n` often corresponds to multiplication by `2^n`; `shr` often corresponds to unsigned division by `2^n`.

For one-operand `MUL`/`IMUL`, the accumulator is implicit. On x86, a 32-bit product is returned in `EDX:EAX`. `DIV`/`IDIV` likewise use an implicit dividend; for a 32-bit division, the dividend is `EDX:EAX`, the quotient goes to `EAX`, and the remainder to `EDX`. Check operand width and signedness before interpreting the result.

## 5. Flags, comparisons, and branches

Arithmetic and comparison instructions update status flags in `EFLAGS`/`RFLAGS`. Conditional branches consume those flags.

- `ZF` (zero): result/equality was zero.
- `SF` (sign): reflects the result's high bit.
- `CF` (carry): important for unsigned arithmetic/comparisons.
- `OF` (overflow): important for signed arithmetic.

`CMP a, b` updates flags as if it subtracted `b` from `a`, but discards the result. `TEST a, b` updates flags from `a AND b`, also discarding the result.

Common branch patterns:

| Branch | Meaning / usual interpretation |
|---|---|
| `JZ` / `JE` | zero / equal |
| `JNZ` / `JNE` | nonzero / not equal |
| `JA`, `JAE`, `JB`, `JBE` | unsigned above / above-or-equal / below / below-or-equal |
| `JG`, `JGE`, `JL`, `JLE` | signed greater / greater-or-equal / less / less-or-equal |
| `JMP` | unconditional branch |

Typical conditional pattern:

```asm
cmp eax, 10
jl  less_than_10     ; signed comparison
```

Use the branch mnemonic to distinguish signed from unsigned comparisons: `JL/JG` are signed; `JB/JA` (“below/above”) are unsigned. `JZ`/`JNZ` are commonly used after `TEST` or `CMP`.

### Recognizing control structures

- **If/else:** a `CMP`/`TEST`, conditional branch, and paths that rejoin or return.
- **Switch:** repeated comparisons and branches, or a bounds check followed by an indexed indirect jump through a jump table.
- **Loop:** a backward branch to an earlier block, usually with a counter or pointer update and a condition.
- **Early exit:** a conditional branch to a return or loop-exit block.

Do not assume the source-level construct from one branch alone. Trace both branch destinations and follow the loop update and exit conditions.

## 6. Stack, calls, and function boundaries

The stack is last-in, first-out and grows toward lower addresses on x86/x64:

- `PUSH value`: decreases `ESP`/`RSP`, then stores the value.
- `POP reg`: loads from the top of the stack, then increases `ESP`/`RSP`.
- `CALL target`: saves the address of the next instruction, then transfers control.
- `RET`: takes the saved return address from the stack and resumes there.

A common x86 function frame:

```asm
push ebp
mov  ebp, esp
sub  esp, 0x20       ; reserve local stack space
...
mov  esp, ebp
pop  ebp
ret
```

With this conventional frame, arguments are commonly at positive offsets such as `[ebp+8]`, and locals at negative offsets such as `[ebp-4]`. This is not universal: optimized functions may omit the frame pointer, use `ESP`-relative accesses, or keep values in registers.

### x86 calling conventions

Calling conventions describe parameter placement, return values, register preservation, and stack cleanup. Common conventions in the chapter:

| Convention | Parameters | Who cleans stack? | Typical return |
|---|---|---|---|
| `cdecl` | Stack, usually right-to-left | Caller | `EAX` |
| `stdcall` | Stack, usually right-to-left | Callee | `EAX` |
| `fastcall` | First parameters in `ECX`/`EDX`, remainder on stack | Convention-dependent; identify from code/ABI | `EAX` |

After a `cdecl` call, `add esp, n` commonly removes the arguments. A `ret n` commonly indicates callee cleanup. These are clues; confirm against the call site and target function.

Registers that a calling convention requires a function to preserve are **non-volatile**. If a function uses one, it commonly saves it on entry and restores it before returning.

### x64 argument registers

Argument registers depend on the platform ABI:

| Platform | First integer/pointer arguments |
|---|---|
| Windows x64 | `RCX`, `RDX`, `R8`, `R9` |
| Linux x86-64 | `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9` |

Additional arguments are passed on the stack according to the ABI. Integer/pointer return values are commonly in `RAX`. Always identify the platform before assigning meanings to argument registers.

### Function prologue and epilogue clues

- `push ebp; mov ebp, esp` is a common x86 prologue.
- `sub esp, constant` commonly reserves local-variable space.
- Saved registers near entry are commonly restored before return.
- `leave` is a compact frame teardown (`mov esp, ebp; pop ebp`).
- `ret` returns; `ret n` also removes `n` bytes of stack arguments.

Compilers optimize these patterns, so their absence does not mean the code is not a function.

## 7. Recognizing common behavior

### Array and structure access

For an access such as `[base + index*4]`, ask:

1. Is `base` a pointer to an array or to a structure containing an array?
2. Does the scale match the likely element width?
3. Where does `index` come from, and how is it bounded?
4. Is a nearby field used as the array length?

Multiple accesses like `[base+0]`, `[base+4]`, and `[base+8]` may represent adjacent fields, but offsets alone do not prove their types.

### Copying and filling memory

- `REP MOVSD` with source and destination pointers and count can implement a word-wise copy.
- `REP STOSD` with EAX set to zero can clear a buffer.
- A sequence of `MOVSD`/`MOVSW`/`MOVSB` can copy a fixed-size block whose length is not aligned to one unit.
- Check the repeat count, width, pointer updates, and direction flag to determine the exact byte count and direction.

### Inferring function parameters and types

- Look at values used at call sites and how the callee consumes them.
- A value passed to a known string function is likely a string pointer; a value passed to a known copy routine may be a buffer pointer or size.
- Pointer arithmetic and access widths can suggest fields and element types.
- Sign-extension instructions and signed conditional branches can indicate signed values.
- A function's apparent signature may be custom or optimized; document uncertain parameters as hypotheses.

## 8. x64 differences to recognize

- General-purpose registers are 64-bit and commonly use the `R` prefix (`RAX`, `RSP`, `RIP`). The extended register set includes `R8`–`R15`.
- Most x64 code uses 64-bit pointers and data addresses; instruction operands can still be 8, 16, or 32 bits.
- Writing a 32-bit subregister, such as `EAX`, clears the upper half of the 64-bit register (`RAX`).
- **RIP-relative addressing** accesses data relative to the next instruction and is common in position-independent code:

  ```asm
  mov rax, [rip + displacement] ; load data near the current instruction
  lea rdi, [rip + displacement] ; calculate its address
  ```

- `RBP` may be a general-purpose register rather than a frame pointer; local variables are often addressed relative to `RSP`.
- x64 calling conventions pass initial arguments in registers; use the platform-specific table above.
- Some x86 instructions are unavailable in 64-bit mode; do not assume every 32-bit idiom carries over unchanged.

## 9. Fast analysis checklist

When given an unfamiliar function:

1. Identify architecture, bitness, and syntax; note the function entry and return points.
2. Mark register saves, stack adjustments, and likely arguments/locals.
3. Find calls and determine arguments using the platform calling convention and callee signatures.
4. Translate each memory operand into an address expression; distinguish a value load from address calculation (`LEA`).
5. Track comparisons, flags, and conditional-branch destinations.
6. Trace loops from initialization through update to the exit condition.
7. Look for common idioms: zeroing, string scanning, copying, filling, and indexed table access.
8. Write a small pseudocode summary, then verify it against every branch, memory write, and return value.
9. Keep uncertainty explicit. Confirm surprising behavior with instruction documentation or a controlled debugger trace where appropriate.

### Quick instruction reminders

```text
mov dst, src       copy value
lea dst, [expr]    calculate address/expression; no memory read
cmp a, b           set comparison flags; discard subtraction result
test a, b          set flags from AND; discard result
call target        save return address and transfer control
ret                return to saved address
push / pop         modify stack and transfer a value
jcc target         branch based on status flags
jmp target         unconditional branch
```
