# SHP Practical Exam Preparation

This is the cross-topic preparation guide for the practical exam. It covers the exam format, how to prepare, and how to organize your work under time pressure. The subject-specific study guides should contain the technical material from their respective PDFs; this file will be updated as you provide PDFs for additional subjects.

## Exam format and constraints

- **Duration:** 20-25 minutes, depending on the tasks.
- **Scoring:** points are earned for correctly completed tasks and correctly answered questions.
- **Assessment:** the instructor observes and may ask questions or assist.
- **Not allowed:** AI and communication with human third parties.
- **Allowed:** other sources of information reverse engineers typically have access to.
- **Task mix:** tasks range from simple to more complex, with a similar mix for each student.
- **Speed matters:** if you need to look up basic tool functionality for every task, you may run out of time.
- **Scope:** tools and features used in lab assignments or demonstrated in class. High-level or advanced strategic thinking is out of scope.

Prepare to work independently and use permitted information sources efficiently.

**📌 During the exam, keep the [SHP Tool Cheat Sheet](./SHP_Tool_Cheat_Sheet.md) open for quick reference on Frida API and Ghidra shortcuts.**

## Competencies from the exam brief

Be able to recognize which tool and feature is suited to a task, and use it productively on the provided binary:

- Metadata retrieval with tools such as binutils.
- Simple tracing.
- Ghidra's disassembler, decompiler, and debugger.
- Dynamic analysis/tampering tools covered in the course: Frida, `LD_PRELOAD` interposition, and scanmem.
- Searching for relevant information, including appropriate documentation and other permitted sources.
- Basic assembler fragments and Linux binaries, including how they interact with their environment.
- Tigress operation and configuration as covered in class.

The table below tracks which uploaded PDF guides currently support these topics. It is a coverage map, not a claim about the exact exam tasks.

| Topic | Current preparation source |
|---|---|
| Executable files, libraries, metadata, ELF and PE/COFF | [Executable Binaries and Libraries guide](</C:/Users/Noah/Desktop/Ugent/2026-2027/SHP/Practica Summary/SHP_Executable_Binaries_and_Libraries_Study_Guide.md>) |
| Disassembly, decompilation, CFGs/call graphs, Ghidra CodeBrowser | [Disassemblers, Decompilers, and Ghidra guide](</C:/Users/Noah/Desktop/Ugent/2026-2027/SHP/Practica Summary/SHP_Disassemblers_Decompilers_Ghidra_Practical_Exam_Study_Guide.md>) |
| Debugging with GDB/Ghidra; tracing with strace/ltrace | [Debugging and Sniffing guide](./SHP_Debugging_and_Sniffing_Study_Guide.md) |
| MATE attack-strategy concepts and case studies | [MATE Attack Strategies guide](./SHP_MATE_Attack_Strategies_Study_Guide.md) |
| Static tampering and code editing in Ghidra | [Code Editing with Ghidra guide](./SHP_Code_Editing_with_Ghidra_Study_Guide.md) |
| Frida dynamic instrumentation | [Frida Primer guide](./SHP_Frida_Primer_Study_Guide.md) |
| Software obfuscation concepts from the tutorial and companion | [Software Obfuscation guide](./SHP_Software_Obfuscation_Study_Guide.md) |
| Memory scanning and manipulation with scanmem | [Scanmem Study Guide](./SHP_Scanmem_Study_Guide.md) |
| Dynamic analysis and tampering with `LD_PRELOAD` interposition | [LD_PRELOAD Interposition guide](./SHP_LD_PRELOAD_Interposition_Study_Guide.md) |
| Source-to-source obfuscation with Tigress | [Tigress Obfuscation guide](./SHP_Tigress_Obfuscation_Study_Guide.md) |

As you provide PDFs for the other subjects, their detailed concepts and workflows belong in their own subject-specific guides. Add or revise the coverage row here without mixing that material into the existing PDF guides.

## A repeatable approach for each task

1. **Parse the request:** identify the artifact or behavior, the property being asked about, and what evidence would answer it.
2. **Choose the narrowest suitable tool:** use the feature that directly addresses the question rather than exploring broadly.
3. **Locate the starting point:** for example, a symbol, string, section, address, function, or runtime event.
4. **Follow relevant relationships:** references, callers/callees, branches, data accesses, or trace observations.
5. **Verify:** cross-check the result with another view or permitted source when needed.
6. **Answer concisely:** state the finding and the evidence that supports it; distinguish an observation from an inference.

If one route stalls, switch evidence sources rather than repeating the same search. For example, try a symbol or reference table after a string search, inspect raw bytes after an uncertain disassembly, or compare static code with a trace.

## Time management

- Start with direct, low-effort tasks and return to harder ones after securing those points.
- Avoid spending time polishing annotations when the task only asks for a location, value, or explanation.
- Do not guess when a quick verification is available.
- If a task is difficult, give the strongest supported result rather than an elaborate unsupported theory.
- Practise common navigation and tool actions until you no longer need to search for basic controls.
- Rehearse the permitted reference sources you intend to use, so looking up an unfamiliar detail is targeted.

## Practice plan

Use the course lab binaries and material. Keep practice within the course's authorized scope.

### 1. Rehearse the supplied study guides

- For [Executable Binaries and Libraries](</C:/Users/Noah/Desktop/Ugent/2026-2027/SHP/Practica Summary/SHP_Executable_Binaries_and_Libraries_Study_Guide.md>), practise identifying format/architecture, finding sections and symbols, inspecting dynamic linking and relocations, and locating strings.
- For [Disassemblers, Decompilers, and Ghidra](</C:/Users/Noah/Desktop/Ugent/2026-2027/SHP/Practica Summary/SHP_Disassemblers_Decompilers_Ghidra_Practical_Exam_Study_Guide.md>), practise navigating among Listing, Decompile, Function Graph, tables, searches, and XREFs; validate a decompiler interpretation against the underlying code.
- For [Debugging and Sniffing](./SHP_Debugging_and_Sniffing_Study_Guide.md), practise choosing between `strace`, `ltrace`, GDB, and Ghidra's Debugger; rehearse a short trace and a breakpoint/watchpoint workflow on course binaries.
- For [MATE Attack Strategies](./SHP_MATE_Attack_Strategies_Study_Guide.md), review how hypotheses, alternative paths, identification effort, and exploitation scale differ across the syllabus examples.
- For [Code Editing with Ghidra](./SHP_Code_Editing_with_Ghidra_Study_Guide.md), practise patching an instruction in a lab binary, checking the following instruction boundaries, and exporting the modified program.
- For [Frida Primer](./SHP_Frida_Primer_Study_Guide.md), practise spawn/attach, calculating a runtime address from a Ghidra offset, logging a hook before modifying behavior, and reading a buffer at the right callback.

### 2. Rehearse competencies whose guides are now complete

For each of the following guides, work through their key workflows and command sequences:

- For [Scanmem Study Guide](./SHP_Scanmem_Study_Guide.md), practise the progressive search workflow: perform an initial value search, change a game variable, search for the new value, narrow the candidates, and use `set` to modify memory.
- For [LD_PRELOAD Interposition guide](./SHP_LD_PRELOAD_Interposition_Study_Guide.md), practise writing a simple interposer (interpose one library call, print its arguments, return a modified value), compile it with `gcc -shared -fPIC`, and use it with `LD_PRELOAD=./interposer.so ./program`.
- For [Tigress Obfuscation guide](./SHP_Tigress_Obfuscation_Study_Guide.md), practise configuring Tigress in a Makefile, applying transformations (EncodeString, EncodeArithmetic, Flatten, Merge), and verifying the obfuscation with Ghidra, `strings`, and `ltrace`.

### 3. Run timed practice rounds

Use a 20-25 minute timer and make a small mixed set from already completed lab exercises. Include both quick identification tasks and tasks that require following a relationship or interpreting code. After each round, record only:

- Which basic operation took too long to recall.
- Which tool or view was the better first choice.
- Which result needed more verification.

Repeat the weak operations before making the practice set harder.

## Final preparation checklist

- [ ] I can identify the tool/feature likely to answer a task before searching menus.
- [ ] I can use the basic commands and Ghidra navigation features from the completed labs without a tutorial.
- [ ] I can support a conclusion with a specific address, symbol, reference, instruction, or runtime observation.
- [ ] I know which of my conclusions are direct observations and which are inferences.
- [ ] I have reviewed course material for topics whose PDFs are not yet in the workspace.
- [ ] I can complete a mixed practice round within the exam time.
- [ ] I know which reference sources are permitted and can look up a precise detail efficiently.
