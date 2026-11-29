# SHP: Tigress Obfuscation Study Guide

This guide summarizes **Tigress**, a source-to-source obfuscator, and its workflow for protecting programs. It covers transformation selection, practical application, and exam-relevant verification.

## 1. What is Tigress?

**Tigress** is a source code obfuscator that reads C code and produces obfuscated C code (or compiled binaries) by applying a family of transformations. These transformations make programs harder to understand and reverse engineer while preserving observable behavior.

**Key distinction:** Tigress is a **compiler-like tool** that takes source or compiled input and produces modified source or binary output. You do not manually edit the code; instead, you configure Tigress with transformation parameters and let it apply them.

**Use cases:**
- Hide string constants (keys, messages).
- Obscure algorithms and logic (XOR operations, comparisons).
- Merge and flatten control flow.
- Randomize function arguments and identifiers.
- Remove recognizable patterns and library calls.

## 2. Installation and basic usage

**Tigress is pre-installed on Kali.** To apply transformations to a source file:

```bash
tigress --Compiler=/usr/bin/gcc \
        --Environment=x86_64:Linux:Gcc:13.3.0 \
        --Transform=<transformation_name> \
        --Functions=<function1>,<function2> \
        --out=output.c input.c
```

**Parameters:**
- `--Compiler`: the C compiler to use (usually gcc).
- `--Environment`: target architecture and compiler details.
- `--Transform`: the specific obfuscation transformation (e.g., Flatten, EncodeArithmetic).
- `--Functions`: comma-separated list of functions to obfuscate; if omitted, all are transformed.
- `--out`: output file name.

**Example:**
```bash
tigress --Compiler=/usr/bin/gcc --Environment=x86_64:Linux:Gcc:13.3.0 \
    --Transform=Flatten --Functions=check_key,decode_image \
    --out=obf_main.c main.c
```

## 3. Transformation reference (from Tigress documentation)

The [Tigress transformations page](https://tigress.wtf/transformations.html) lists all available transformations. Common ones for exams:

| Transformation | Purpose | Effect |
|---|---|---|
| **EncodeArithmetic** | Obfuscate arithmetic/boolean expressions | Replaces `a + b` with complex equivalent expressions; defeats pattern matching |
| **EncodeString** | Hide string constants | Breaks up strings and reconstructs them at runtime; defeats `strings` tool |
| **Flatten** | Flatten control flow | Converts loops and branches into linear dispatch; makes code flow non-obvious |
| **Merge** | Merge multiple functions | Combines multiple functions into one; obscures function boundaries |
| **Split** | Split a function into multiple pieces | Breaks a function into smaller pieces; increases complexity |
| **Virtualize** | Virtualize instructions | Replaces native instructions with VM bytecode; defeats static analysis |
| **MergeVariables** | Merge variables | Packs multiple variables into one; hides variable identity |
| **SplitVariables** | Split a variable | Splits one variable into multiple; obscures data representation |
| **AntiTaint** | Remove library call invocations | Hides recognizable library calls from tools like `ltrace` |

## 4. The lab workflow: obfuscation tasks

### Task 1: Obfuscate the keystring

**Goal:** Hide a constant string so it cannot be found by `strings` tool or Ghidra.

**Approach:**
1. Use `EncodeString` to encode the string at runtime.
2. Run `make task_1` to build the obfuscated binary.
3. Try `strings ./binary | grep win` to verify the string is not visible.
4. If `strings` still finds part of the string, add supporting transformations (e.g., `EncodeArithmetic` or `Flatten`) to further obscure the decoding logic.

**Configuration in Makefile:**
```makefile
obf_1.c: main.c
	tigress --Compiler=/usr/bin/gcc --Environment=x86_64:Linux:Gcc:13.3.0 \
	    --Transform=EncodeString --out=$@ $<
```

**Verification:**
```bash
strings ./task_1 | grep win    # Should not find the key
./task_1                        # Should still function normally
```

### Task 2: Obfuscate the decoding operation

**Goal:** Hide the XOR operation used to decode data.

**Approach:**
1. Identify the decoding function in Ghidra (look for XOR instruction).
2. Use `EncodeArithmetic` to replace simple XOR with complex equivalent expressions.
3. Build and verify in Ghidra that the XOR instruction is no longer obvious.

**Configuration:**
```makefile
obf_2.c: main.c
	tigress --Compiler=/usr/bin/gcc --Environment=x86_64:Linux:Gcc:13.3.0 \
	    --Transform=EncodeArithmetic --Functions=decode_image --out=$@ $<
```

**Verification:**
- Open the obfuscated binary in Ghidra.
- Locate the `decode_image` function.
- Confirm that the XOR instruction is replaced by arithmetic and boolean operations.

### Task 3: Obfuscate the keycheck function

**Goal:** Obscure the control flow and merge it with decoding logic.

**Approach:**
1. Use `Merge` to combine the key-checking function with the decoding function.
2. Use `Flatten` to linearize the control flow of the resulting merged function.
3. The function name should be `merged_obfuscated`.

**Configuration:**
```makefile
obf_3.c: main.c
	tigress --Compiler=/usr/bin/gcc --Environment=x86_64:Linux:Gcc:13.3.0 \
	    --Transform=Merge --Transform=Flatten \
	    --Functions=check_key,decode_image --out=$@ $<
```

**Verification in Ghidra:**
- Find the `merged_obfuscated` function.
- The control flow graph should not show two clearly separate subgraphs (one for checking, one for decoding).
- Branches and jumps should form a more complex, linearized control flow.

### Task 3b: Obfuscate keycheck with smaller basic blocks

**Goal:** Apply the same merge and flatten, but split basic blocks to make each piece smaller and harder to analyze.

**Approach:**
1. Use `Merge` and `Flatten` as before.
2. Use `Split` or configure Flatten to produce smaller basic blocks.
3. This requires reviewing Tigress documentation or using command-line options to control block size.

**Configuration:**
```makefile
obf_3b.c: main.c
	tigress --Compiler=/usr/bin/gcc --Environment=x86_64:Linux:Gcc:13.3.0 \
	    --Transform=Merge --Transform=Flatten --Transform=Split \
	    --Functions=check_key,decode_image --out=$@ $<
```

**Verification:**
- Compare the control flow graph of `obf_3.c` and `obf_3b.c` in Ghidra.
- The 3b version should have many more basic blocks, each smaller.

### Task 4: Hide input/output library calls

**Goal:** Remove invocations of library functions that handle I/O (e.g., `fopen`, `fread`, `fwrite`) so they do not appear in `ltrace` output.

**Approach:**
1. Use `AntiTaint` or similar to remove external library dependencies.
2. Tigress inlines or replaces these calls with custom logic.
3. Build and verify with `ltrace`: no I/O library calls should appear.

**Configuration:**
```makefile
obf_4.c: main.c
	tigress --Compiler=/usr/bin/gcc --Environment=x86_64:Linux:Gcc:13.3.0 \
	    --Transform=AntiTaint --out=$@ $<
```

**Verification:**
```bash
ltrace ./task_4    # No calls to fopen, fread, fwrite, etc.
```

**Explanation:** `AntiTaint` inlines library functions so they appear as direct computation in the program, not as external calls. Because the linker-level calls are removed, `ltrace` (which intercepts library calls at the PLT—Procedure Linkage Table) no longer observes them.

## 5. Important workflow principles

### Edit the Makefile, not the source

The lab emphasizes: **do not manually edit source code**. Instead, modify the Makefile to configure Tigress correctly. This ensures your obfuscation is achieved through the tool, not by hand.

### Verify with Ghidra

After obfuscation, always inspect the resulting binary in Ghidra to confirm:
- Strings are hidden or encoded.
- Arithmetic is obfuscated (no obvious XOR or other recognizable patterns).
- Control flow is linearized and complex (not easily traced).
- Function boundaries are obscured if merged.

### Compile once and inspect

You can examine the obfuscated C source code (`.c` file) to understand what Tigress generated, but the actual binary compiled from it is what matters for the exam.

## 6. Command-line compilation

After configuring Tigress in the Makefile:

```bash
make task_1    # Generates task_1 binary from obf_1.c
make task_2    # Generates task_2 binary from obf_2.c
# ... etc.
```

Each `make` target:
1. Calls Tigress to generate obfuscated C (`obf_N.c`).
2. Compiles the obfuscated C with gcc to produce the binary.
3. Keeps both files for inspection.

## 7. Exam relevance

Tigress obfuscation demonstrates:
- Understanding of which transformations address which reverse-engineering techniques.
- Ability to verify that obfuscation succeeds (using tools like Ghidra, strings, ltrace).
- Knowledge of practical tradeoffs: cost (performance, code size) vs. resilience (how hard to break).

**Exam scenario:** You may be asked to:
- Identify which transformation would hide a specific artifact (key, algorithm, function).
- Write a Tigress configuration to apply multiple transformations.
- Verify that an obfuscated binary no longer exposes a known pattern or string.

## 8. Transformation decision guide

| Goal | Transformation(s) |
|---|---|
| Hide a constant string | `EncodeString` (+ `EncodeArithmetic` if needed) |
| Hide an arithmetic operation (XOR, etc.) | `EncodeArithmetic` |
| Hide control flow and function structure | `Flatten`, `Merge` |
| Hide variable identity and data layout | `MergeVariables`, `SplitVariables` |
| Hide library dependencies | `AntiTaint` |
| Make code completely unrecognizable | Combine multiple transformations |

## 9. Common pitfalls

- **Not rebuilding after Makefile changes:** always run `make clean; make` after editing the Makefile.
- **Forgetting the target architecture:** `--Environment` must match your platform (x86_64:Linux:Gcc:version).
- **Verifying the wrong binary:** test the obfuscated binary, not the original.
- **Underestimating supporting transformations:** hiding a string is not enough if the decoding logic is obvious; combine `EncodeString` with `EncodeArithmetic` or `Flatten`.
- **Not checking the transformation actually worked:** use `strings`, Ghidra, and `ltrace` to confirm the obfuscation took effect.

## Review checklist

- [ ] I understand that Tigress is a source-to-source obfuscator, not a hex editor.
- [ ] I can read a Tigress command line and explain what each parameter does.
- [ ] I know how to configure Tigress in a Makefile without editing source code.
- [ ] I can choose an appropriate transformation for a given obfuscation goal.
- [ ] I can verify that an obfuscation succeeded using Ghidra, `strings`, and `ltrace`.
- [ ] I understand why `EncodeArithmetic` can defeat pattern matching on instructions.
- [ ] I know why `EncodeString` hides strings from the `strings` tool and Ghidra.
- [ ] I understand how `Flatten` and `Merge` obscure function and control-flow structure.
- [ ] I can explain why `AntiTaint` removes library calls from `ltrace` output.
- [ ] I know how to combine multiple transformations to achieve a complex obfuscation goal.

## Sources

- Lab: Obfuscation Lab (Tigress tasks 1–4).
- [Tigress transformations documentation](https://tigress.wtf/transformations.html)
- Makefile configuration patterns from the lab.
