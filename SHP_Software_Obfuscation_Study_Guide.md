# SHP: Software Obfuscation Study Guide

This guide summarizes Sections 1–5 of **“A Tutorial on Software Obfuscation”** by Banescu and Pretschner, using the course's **Companion to A Tutorial on Software Obfuscation** for clarifications. It covers the concepts and transformation families in those sections; exam logistics and cross-topic practice belong in [SHP Practical Exam Preparation](./SHP_Practical_Exam_Preparation.md).

## How to read the two documents

The companion follows the tutorial's section numbering. Its introduction explains the reading markers: **START** means read the companion fragment before the matching tutorial section, **FINISH** means read it afterward, and **skip** means use the companion fragment instead of reading that tutorial section. Read the two documents side by side and follow those markers in the PDFs.

Notable companion guidance for Sections 1–5:

- In Section 4.2, **skip 4.2.5 Dataflow Flattening**; use the companion's note.
- White-box cryptography is introduced later in the course; the tutorial's overview is context, not a required deep dive here.
- The companion's explanation of one-way transformations emphasizes hiding a constant by comparing hashes, without reconstructing the original constant at runtime.
- The companion corrects terminology in tutorial Sections 4.3.4–4.3.5: distinguish **dead code** from **unreachable code** (see Section 5 below).

## 1. Introduction: the MATE setting

**Man-at-the-end (MATE)** describes an attacker who controls the machine on which software or a digital asset is consumed. They may inspect code and data statically, run and observe the program, inspect or modify process memory, intercept calls, or alter the binary or its loaded image. This is a stronger position than an ordinary remote user has.

Software obfuscation is a transformation that produces a program intended to preserve the original program's observable behavior while making analysis harder. The companion notes that the behavior-preservation condition is not perfectly formalized in the original literature and that the programs need not have equal performance.

Obfuscation is one software-based defense among other approaches such as trusted hardware, server-side execution, and tamper-resistant or tamper-evident code. It does not make a client-side secret mathematically unreachable. Its practical aim is to increase the effort, time, or resources needed for attacks.

### Evaluating a protection

The companion highlights three properties:

- **Potency:** how much a protection prevents, confuses, or hampers a particular analysis of the protected asset. Potency depends on the asset and analysis being considered; a protection can hinder one analysis but not another.
- **Resilience:** how well the protection withstands targeted attempts to undo it or reduce its effect.
- **Stealth:** how difficult it is to identify the protection itself. This is different from hiding the protected asset.

These are not interchangeable. A transformation may confuse a human but be easy for an automated tool to remove, or may resist automation but be obvious to an analyst. Costs such as runtime overhead and code size also matter.

## 2. Classifying obfuscation transformations

The tutorial presents several classification dimensions. One transformation can fit multiple values or affect several aspects of a program.

| Dimension | Categories | What it describes |
|---|---|---|
| **Abstraction level** | Source code, intermediate representation, binary machine code | Where the transformation has an effect |
| **Unit** | Instruction, basic block, loop, function, program, system | The granularity or scope being changed |
| **Dynamics** | Static, dynamic | Whether the program/data is changed only before execution, or also during loading/execution |
| **Target** | Constant data, variable data, code logic, code abstraction | What aspect of the program the transformation aims to obscure |

Static transformations are applied during development, compilation, linking, installation, or update. Dynamic transformations also change code or data during loading or execution. Dynamic transformations can make static analysis harder, but may have higher runtime cost and can require writable executable memory.

The target categories organize Section 4:

1. **Constant data:** hides hard-coded values such as strings, numbers, or keys.
2. **Variable data:** changes how values in memory are represented, grouped, or arranged.
3. **Code logic:** changes expressions, instructions, or control flow to hinder understanding of the algorithm.
4. **Code abstraction:** disrupts recognizable program structure, such as functions, names, libraries, or class relationships.

## 3. Classifying MATE attacks

Describe an attack along four independent dimensions:

| Dimension | Categories | Question |
|---|---|---|
| **Attack type** | Code understanding, data-item recovery, location recovery | What information is the analysis trying to learn? |
| **Dynamics** | Static, dynamic | Does it execute the program and analyze runtime behavior? |
| **Interpretation** | Syntactic, semantic | Does it treat code as byte patterns, or reason about its meaning/behavior? |
| **Alteration** | Passive, active | Does it change the program's code or data? |

- **Code understanding** includes partial or full understanding of behavior, algorithms, or protective metadata; full source recovery is not necessary.
- **Data-item recovery** seeks a value such as a key, password, or other embedded/generated data. This differs from finding where code is located.
- **Location recovery** identifies where a function or useful code fragment resides, even if its behavior is not yet understood.
- **Static analysis** examines the program without executing it. **Dynamic analysis** executes it and analyzes observations such as instructions, calls, or memory states. Dynamic observations cannot generally cover every possible execution.
- **Syntactic analysis** looks for byte patterns or other surface features. **Semantic analysis** reasons about program meaning or behavior. Static/dynamic and syntactic/semantic are related in practice, but they are not the same dimension.
- **Passive attacks** observe or recover information without changing the program. **Active attacks** alter code or data, for example to change a check's behavior.

When describing a technique or paper, state all applicable dimensions rather than calling an attack merely “static” or “dynamic.”

## 4. Survey of transformations

The tutorial groups transformations by target. The following summaries focus on their purpose, intuition, and practical limitations—not on a specific obfuscator implementation.

### 4.1 Constant-data transformations

- **Opaque predicates:** add a condition whose result is fixed and known to the obfuscator but difficult for analysis to determine. A seemingly possible control-flow path may in fact be impossible (**unrealizable**). Bogus code on that path can confuse control-flow and data-flow analysis.
- **Encode literals / convert static data to procedural data:** replace a literal with a computation that reconstructs it at runtime. Simple constant-only formulas may be removed by compiler constant folding; expressions dependent on input can be harder for that optimization.
- **Mixed Boolean-Arithmetic (MBA):** use identities combining Boolean and arithmetic operations to encode values or expressions in more complicated forms. Input dependencies can frustrate constant propagation. The companion says you need not reproduce the tutorial's polynomial construction; understand the purpose and the constant-propagation issue.
- **White-box cryptography:** embeds a cryptographic key into the implementation rather than relying on a separate secret store. The tutorial is an overview; the companion says the course introduces WBC later.
- **One-way transformations:** store a one-way representation, such as a hash, when the program only needs to compare an input against a fixed value. The original value need not be recovered during normal execution. An attacker might instead target the comparison logic.

### 4.2 Variable-data transformations

These transformations make assumptions about memory layout, variable identity, or data representation less reliable.

- **Split / merge variables:** represent one value across several variables, or pack several values into one. Operations must be adapted to preserve the intended values.
- **Restructure arrays:** split, merge, fold (add dimensions), or flatten (remove dimensions) to obscure the original data structure and access pattern.
- **Reorder variables:** change names, locations, register assignments, or order to undermine pattern matching and assumptions about a variable's role.
- **Randomized stack frames:** vary stack-frame positions or offsets, making fixed-layout assumptions less dependable.
- **Data-space randomization:** encode runtime values with masks and decode/re-encode them when used or updated. The masks and their relationships become important to protect.
- **Dataflow flattening:** the tutorial describes periodically relocating heap data and updating pointers, with high overhead. The companion explicitly says to skip the tutorial section and read its note instead.

The companion groups variable-data techniques into **aggregation** (how multiple data elements relate), **storage/encoding** (how an element is represented), and **ordering** (the order/location of elements).

### 4.3 Code-logic transformations

These transformations target expressions, instruction sequences, or control flow:

- **Instruction reordering / substitution:** rearrange independent instructions or replace an instruction sequence with an equivalent one. These can be relatively inexpensive, but the tutorial notes that their resistance to human-assisted analysis may be limited.
- **Arithmetic encoding:** replace familiar arithmetic with equivalent Boolean-arithmetic expressions. This is related to MBA; the companion identifies it as using identities to obscure expressions.
- **Garbage insertion:** add executed computations that do not affect the program's observable output. It can clutter analysis but costs runtime and may be removed by dependency/taint analysis.
- **Dead or unreachable code:** the tutorial's labels need care. In compiler terminology, **dead code** executes but computes a value that is never used. **Unreachable code** cannot execute because no realizable path reaches it. The companion says tutorial Sections 4.3.4 and 4.3.5 should use these terms respectively, rather than calling the latter “dead code.” Unreachable code is often made plausible with opaque predicates.
- **Adding/removing function calls, loop transformations, and adding/removing jumps:** alter the program's structure or control-flow while preserving behavior. These may disrupt recognizable patterns but can often be analyzed with appropriate static or dynamic techniques.
- **Program encoding and self-modifying code:** keep code encoded or change instructions during execution. They can frustrate static inspection, but code must become executable at some point and dynamic analysis can observe that process.
- **Virtualization, control-flow flattening, and branch functions:** replace familiar control flow or instruction execution with less direct dispatch and branching structures. Their impact depends on the implementation and the analysis applied.

### 4.4 Code-abstraction transformations

These transformations disrupt the structure and conventions that help an analyst understand a program:

- **Merge/split functions:** change how functionality is grouped into procedures.
- **Remove comments/change formatting and scramble identifiers:** remove human-readable cues. The companion notes that renaming is more significant than formatting removal because names encode useful abstractions.
- **Remove library calls/programming idioms:** replace recognizable library functionality or common structures with custom or less recognizable implementations. Static linking alone is not the same as hiding a library call.
- **Modify inheritance relations:** restructure class hierarchies, where applicable, to obscure relationships.
- **Randomize function arguments:** reorder parameters or add bogus ones, disrupting familiar signatures; dependent call sites must remain consistent.

### Companion terminology: garbage, dead, and unreachable code

Keep these concepts distinct when discussing a transformation:

- **Garbage/junk/bogus code:** code that does not contribute to observable behavior and is inserted to hinder analysis; it may still execute.
- **Dead code (compiler meaning):** code whose computed result is never used, whether or not the instructions execute.
- **Unreachable code:** code that cannot be executed on any realizable program path.

The obfuscation only helps if an analyzer cannot trivially distinguish the added code from relevant code.

## 5. Discussion: what the survey concludes

- A transformation's existence does not prove it is effective against every analysis. Attack effectiveness varies by transformation, implementation, and analysis method.
- The field lacks standard, widely used benchmark sets for comparing attacks and protections. Therefore, a table of published attacks is not a universal ranking of obfuscation strength.
- Few or no published attacks against a transformation do **not** show that it is secure; the technique may be costly, impractical, or simply under-studied.
- Many attacks in the survey are dynamic and semantic because obfuscation often aims to defeat static analysis. But dynamic analysis has coverage limitations, and some attacks are static/semantic or dynamic/syntactic.
- Dynamic transformations can be stronger against some static analyses, but code must still execute. Runtime decoding can expose code or data to dynamic observation, while self-modifying/writable-executable code can introduce security and engineering costs.
- Protections are trade-offs among analysis resistance, performance, implementation cost, code size, and compatibility. Combining transformations may raise difficulty, but the strength of combinations also needs evaluation.
- The tutorial describes two research communities: software protection, which develops defenses under performance constraints, and malware analysis, which develops scalable analysis methods. The authors argue that studying both sides supports better evaluation and progress.

## Review checklist

- [ ] Explain the MATE attacker position and why obfuscation is a delay/cost measure, not an absolute guarantee.
- [ ] Define potency, resilience, and stealth, and explain how they differ.
- [ ] Classify a transformation by abstraction level, unit, dynamics, and target.
- [ ] Classify an attack by goal, static/dynamic operation, syntactic/semantic interpretation, and passive/active alteration.
- [ ] Distinguish data-item recovery from location recovery.
- [ ] Explain opaque predicates, unrealizable paths, and how they can interfere with analysis.
- [ ] Describe a constant-data transformation and a variable-data transformation, including a limitation or cost.
- [ ] Distinguish garbage code, dead code, and unreachable code using the companion's terminology.
- [ ] Explain why runtime decoding creates an opportunity for dynamic analysis.
- [ ] Explain why “no known attack” and a published transformation table are not proof of security.

## Sources

- [tutorial_obfuscation_banescu.pdf](<./PDF's/tutorial_obfuscation_banescu.pdf>) — Sections 1–5.
- [Companion to Tutorial on Software Obfuscation.pdf](<./PDF's/Companion to Tutorial on Software Obfuscation.pdf>) — accompanying notes and clarifications.
