# SHP: Tigress Transformations Quick Guide

Source: [Tigress Transformations page](https://tigress.wtf/transformations.html) and the per-transformation docs on [tigress.cs.arizona.edu](https://tigress.cs.arizona.edu/transformPage/index.html). This guide groups every documented transformation, explains **when to reach for it**, and gives the key `--Option` flags. It complements the lab-focused [Tigress Obfuscation Study Guide](./SHP_Tigress_Obfuscation_Study_Guide.md), which covers the course's specific `obf_1`–`obf_4` tasks.

General invocation shape:

```bash
tigress --Compiler=/usr/bin/gcc --Environment=x86_64:Linux:Gcc:13.3.0 \
        --Transform=<Name> --Functions=<f1,f2,...> \
        [transformation-specific options] \
        --out=output.c input.c
```

Multiple `--Transform=...` blocks can be chained in one invocation; Tigress applies them in the order given. `--Functions=*` applies to all eligible functions; `--Functions=%50` applies to about half.

## 1. Major transformations (the "headline" obfuscations)

These are the big, disruptive transformations most exam/lab goals revolve around.

| Transformation | What it does | Use it when you want to… |
| --- | --- | --- |
| **Virtualize** | Turns a function into a specialized bytecode interpreter (custom ISA, bytecode array, dispatch loop, instruction handlers). | Hide an algorithm's logic from both static disassembly and casual dynamic tracing. Strongest, most expensive transformation in the list. |
| **Jit** | Turns a function into one that generates its own machine code at runtime (dynamic unpacking). | Hide code so it does not exist in the binary until runtime; defeats purely static disassembly of that function. |
| **JitDynamic** | Like Jit, but the function keeps re-generating/changing its code every time it runs. | Make even a dynamic dump of the function's code non-stable across repeated runs. |

**Needs:** `Virtualize` benefits from being preceded by `Merge` (to combine functions before virtualizing them together) and followed by `Split`/`AddOpaque` (to break up and further disguise the generated interpreter loop). `Jit`/`JitDynamic` require including a `jitter-<arch>.c` header and compiling accordingly (see the Jit doc for the exact `#include` / `-include` flag).

## 2. Supporting transformations (control flow & data shape)

These reshape the function's structure; many other transformations rely on them being run first.

| Transformation | What it does | Use it when you want to… |
| --- | --- | --- |
| **Flatten** | Removes structured control flow (if/while/for) and replaces it with a single dispatch loop over basic blocks (`--FlattenDispatch=switch,goto,indirect,call`). | Make a function's CFG in Ghidra show one flat loop with many cases instead of a readable branch/loop structure. Often a precursor to `Merge`, `AntiBranchAnalysis`, or `Virtualize`. |
| **Merge** | Merges two or more functions into one, adding a hidden selector argument (`--MergeFlatten=true` flattens first, then interleaves blocks). | Combine two logically separate functions (e.g. a key check and a decode routine) so their control-flow graphs are no longer separable. Follow with `RndArgs` to hide the added selector argument. |
| **Split** | Outlines parts of a function into new functions (`--SplitKinds=top,block,deep,recursive,level,inside`, `--SplitCount=N`). | Break one large/obvious function (e.g. a freshly `Flatten`ed or `Virtualize`d one) into smaller, less conspicuous pieces; makes basic blocks smaller to defeat “that block is obviously the dispatch loop” recognition. |
| **RndArgs** | Reorders a function's arguments and/or adds bogus arguments (`--RndArgsBogusNo=N`). | Hide a telltale function signature, especially the extra selector parameter `Merge` adds, or the obvious string-encoder signature `EncodeLiterals` generates. Does not work with varargs or address-taken functions. |
| **AddOpaque** | Splits code blocks by inserting opaque (always-true/always-false) branches (`--AddOpaqueKinds=call,fake,true,bug,question,junk`). | Add extra, fake-looking branches/blocks so a reader cannot trivially tell which path is real; requires `InitOpaque` (and ideally `UpdateOpaque`) beforehand. |
| **EncodeLiterals** | Replaces integer/string literal constants with opaque expressions (ints) or runtime-generating function calls (strings) (`--EncodeLiteralsKinds=integer,string`). | Hide a hard-coded key string or magic number so `strings`/Ghidra's Defined Strings no longer show it directly. The generated string-decoder function is trivial by itself — combine with `Virtualize`/`RndArgs` on it. |
| **EncodeData** | Re-represents integer variables with a non-standard encoding, e.g. `v' = a*v + b` (`--EncodeDataCodecs=poly1,xor,add`). | Hide the real value of a variable throughout computation, not just as a literal — e.g. hide a running sum/counter so its true value never appears directly in memory/registers until printed. |
| **EncodeArithmetic** | Replaces integer arithmetic (`+`, `-`, `^`, etc.) with equivalent but more complex boolean/arithmetic expressions (Hacker's Delight identities). | Obscure a recognizable operation such as a plain `XOR` decode instruction so it no longer looks like a simple single-instruction operation in the decompiler/disassembly. |

## 3. Library / setup transformations

These don't obfuscate by themselves — they generate scaffolding (types, variables, init code) that other transformations depend on. Run them *before* the transformation that needs them.

| Transformation | What it does | Required by |
| --- | --- | --- |
| **InitOpaque** / **UpdateOpaque** | Creates data structures (lists/arrays/input-derived/entropy-derived) with known invariants, used to build opaque predicates; `UpdateOpaque` inserts extra mutations to make them harder to analyze. | `AddOpaque`, `Merge --MergeObfuscateSelect`, `AntiAliasAnalysis`, and any transformation generating opaque expressions. |
| **InitEntropy** / **UpdateEntropy** | Creates variables that collect runtime randomness/entropy and inserts instructions that gather it from input-dependent values. | Opaque constructs that use the `env` (entropy) kind. |
| **InitImplicitFlow** | Initializes signal handlers needed for the anti-taint-analysis transformation's signal-based copy method. | `AntiTaintAnalysis` when using signal-based implicit flow. |

## 4. Anti-analysis transformations

Targeted at specific reverse-engineering tool *categories* rather than general readability.

| Transformation | Defeats… | How | Use it when… |
| --- | --- | ------ | ------------------ |
| **AntiBranchAnalysis** (+ `InitBranchFuns`) | Disassemblers trying to statically determine branch targets. | Replaces direct jumps with calls to a "branch function" (Linn & Debray style), or with `push+ret`/`push+call+ret` tricks, or routes jumps through a NOP sled (`--AntiBranchAnalysisKinds= branchFuns,goto2call, goto2push,goto2nopSled`). | You specifically want to defeat Ghidra/objdump's ability to show where a `goto`/branch actually lands; typically preceded by `Flatten` (more direct jumps = more opportunities) and followed by `Merge` of the branch function itself (since the branch function is otherwise trivial to find). |
| **EncodeExternal** (+ `InitEncodeExternal`) | Tools that read import tables / symbol names to see which library or system calls are used (e.g. `ltrace`, static import listings). | Replaces direct calls to named external functions with indirect calls resolved via `dlsym()`; combine with `EncodeLiterals`+`Virtualize` to also hide the function-name strings passed to `dlsym`. | You need a library/system call (e.g. `fopen`, `getpid`) to stop appearing as a recognizable call in `ltrace` or in the import table — this is effectively what the lab's `AntiTaint`/I-O-hiding task is doing. **Purely static**: at runtime the call still happens and can be observed dynamically. |
| **AntiAliasAnalysis** | Static inter-procedural alias/points-to analysis. | Replaces direct function calls with indirect calls through a global function-pointer array, indexed by an opaque expression; can add bogus array entries (`--AntiAliasAnalysisBogusEntries= true`). | You want calls between functions to no longer be a simple, directly-visible `call foo` in the disassembly. **Apply last** in a transformation chain — it makes alias analysis imprecise, which can break later transformations (especially `EncodeData`) if applied too early. |
| **AntiTaintAnalysis** | Dynamic taint-tracking tools that follow data-flow from a tainted source. | Copies a variable's value using control-flow instead of data-flow (counting up to it, or bit-by-bit copy via `if`-tests, loops, or signal handlers) (`--AntiTaintAnalysisKinds= argv,sysCalls,vars`). | You want a value derived from `argv`/`argc`, a system call's return value (e.g. `getpid`, `scanf`), or any variable you name, to no longer have an obvious *data*-flow link a taint tracker could follow — the value still ends up correct, just propagated via branching instead of assignment. |

## 5. Other / utility transformations

| Transformation | Purpose |
| --- | --- |
| **Ident** | Identity transform; does nothing. Useful as a placeholder/no-op in a script. |
| **CleanUp** | Should be the **last** transform in a chain; tidies up the generated code (e.g. `--CleanUpKinds=annotations` strips Tigress's internal annotations from the output). |
| **Info** | Prints internal information about the program (diagnostic use). |
| **Measure** | Measures the time it takes to run a function. |
| **Copy** | Makes a copy of a function (e.g. to transform the copy differently from the original, or keep an untouched reference). |
| **RandomFuns** | Generates random filler functions, e.g. as decoy targets for cracking exercises. |
| **Leak** | Simulates a misbehaving obfuscator that deliberately leaks a secret — used for testing/demonstration, not as a real protection. |

## 6. Typical combinations (why transformations are chained)

- **Hide a key/flag string:** `EncodeLiterals --EncodeLiteralsKinds=string` → (optionally) `Virtualize` on the generated encoder function → `RndArgs` on the encoder to hide its obvious signature.
- **Hide a simple arithmetic/XOR op:** `EncodeArithmetic`, optionally combined with `EncodeData` on the operands so the inputs are also non-obvious.
- **Merge and obscure two functions' control flow:** `Merge --MergeFlatten=true` (relies on `Flatten` internally) → `RndArgs` to hide the added selector parameter → optionally `Split` for smaller blocks.
- **Make basic blocks smaller after merging/flattening:** `Split --SplitKinds=block,deep,...` with a higher `--SplitCount`.
- **Hide library/system calls from `ltrace`/import listings:** `InitEncodeExternal --InitEncodeExternalSymbols=...` then `EncodeExternal --EncodeExternalSymbols=...` (purely static hiding; the dynamic call still happens, so this does not defeat `strace`/Frida observation of the same functions).
- **Defeat branch-target analysis after flattening:** `InitBranchFuns` → `AntiBranchAnalysis` → `Merge` the branch function with something else (it is otherwise trivially identifiable).
- **Full interpreter-based protection:** `Merge` (combine targets) → `Virtualize` → `Split` (break up the interpreter loop) → `AddOpaque` (disguise instruction handlers), with `InitOpaque`/`InitEntropy` run earlier to supply the opaque building blocks.

## 7. Practical verification reminders

- A transformation's *existence* in the generated `.c` is not the same as its effect surviving compilation — always re-check the **compiled binary** in Ghidra/`strings`/`ltrace`, not just the generated source.
- Several transformations are explicitly **static-only** (e.g. `EncodeExternal`, `AntiBranchAnalysis`'s NOP sled): they change what a disassembler/import-listing tool sees, not what a debugger or dynamic tracer observes at runtime.
- `AntiAliasAnalysis` should generally be applied **last**, since it can break the precision other transformations (notably `EncodeData`) depend on.
- Many transformations require setup transforms first (`InitOpaque`, `InitEntropy`, `InitBranchFuns`, `InitEncodeExternal`, `InitImplicitFlow`) — check each transformation's doc for its prerequisite before assuming a single `--Transform=X` call is enough.

## Related guides

- [Tigress Obfuscation Study Guide](./SHP_Tigress_Obfuscation_Study_Guide.md) — the course lab's specific tasks (obf_1–obf_4) and Makefile workflow.
- [Software Obfuscation Study Guide](./SHP_Software_Obfuscation_Study_Guide.md) — the conceptual background (potency/resilience/stealth, transformation classification) these concrete transformations implement.
- [All Tool Commands and Options](./SHP_All_Tool_Commands_Quick_Reference.md) — condensed command syntax across all exam tools.
