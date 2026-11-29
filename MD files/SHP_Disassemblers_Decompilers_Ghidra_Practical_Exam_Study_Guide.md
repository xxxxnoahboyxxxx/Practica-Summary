# SHP Module 2: Disassemblers, Decompilers, and Ghidra CodeBrowser

This guide covers material from **“Disassemblers and Decompilers: an Introduction”** and **“Navigating Binaries in the Ghidra CodeBrowser.”** It is limited to those syllabi. Exam logistics and cross-topic preparation are kept separately in [SHP Practical Exam Preparation](</C:/Users/Noah/Desktop/Ugent/2026-2027/SHP/Practica Summary/SHP_Practical_Exam_Preparation.md>).

**📌 Quick reference:** See the [SHP Tool Cheat Sheet](./SHP_Tool_Cheat_Sheet.md#ghidra-cheat-sheet) for Ghidra keyboard shortcuts and commands at a glance.

## 1. Disassembly: what the output means

### CFGs and call graphs

- A **basic block** is a straight-line sequence of instructions: control enters at its beginning and leaves at its end.
- A **control-flow graph (CFG)** has basic blocks as nodes and possible direct control-flow transitions as edges. A function is commonly represented by one CFG.
- A **call graph (CG)** has functions as nodes and caller-to-callee relationships as edges.
- These graphs are static approximations. They can contain impossible paths (over-approximation), miss real paths or targets (under-approximation), or do both.

### Linear sweep versus recursive descent

| Method | How it proceeds | Useful intuition | Main risk |
| --- | --- | --- | --- |
| Linear sweep | Decodes sequentially through a code region, moving on by instruction width; on an invalid byte sequence it may advance and try again | Can discover instruction-like bytes without knowing the control flow | Can decode embedded data or junk bytes as instructions |
| Recursive descent | Starts at known entry points and follows identifiable control-flow successors | Tracks reachable code and direct branches/calls | Can miss unknown function entries and indirect branch/call targets |

Real tools may combine approaches. Function symbols and the executable entry point are useful entry points; pattern matching, call targets, and user-specified locations can add more.

### Why a disassembler can be wrong

- Executable sections can contain data as well as instructions.
- Indirect jumps and calls may have targets the tool cannot resolve.
- Code and data can be confused; bogus branches and junk bytes can mislead analysis.
- Variable-width ISAs (such as x86) have synchronization problems: decoding at a wrong byte boundary can temporarily produce wrong instructions.
- Variable-width instruction bytes can overlap in deliberately unusual code.
- CFG construction relies on assumptions such as calls returning and branches having both outcomes; compiler output, hand-written assembly, or obfuscation can violate assumptions.

**Practical rule:** treat a disassembly or graph as a hypothesis. Check instruction bytes, references, surrounding control flow, and, where appropriate, runtime observations.

## 2. Decompilation: use it as a map, not ground truth

A typical native-code decompiler:

1. Disassembles and reconstructs control flow.
2. Lifts instructions into an intermediate representation (IR).
3. Runs data-flow analysis and simplification.
4. Extracts variables and infers types.
5. Recovers higher-level control structures.
6. Generates and simplifies source-like code, and may infer names.

Common simplifications include constant propagation, dead-code elimination, copy propagation, and removal of calling-convention/stack-frame mechanics. The output is heuristic: optimized machine code does not preserve a one-to-one mapping to original source statements, variables, or types. A clean-looking `if`, loop, or variable name is not proof of the original source structure.

Use the Decompile window to understand intent quickly, then verify the key operations and branches in the Listing or Function Graph. If the output is confusing, check function parameters/return type, variable types, memory references, and the callee's signature. Correct signatures and types can improve the caller's decompilation too; a signature override can apply only to one call site.

## 3. Ghidra CodeBrowser: essential views

| View | Best use |
| --- | --- |
| **Listing** | Assembly, bytes, addresses, labels, comments, XREFs, and instruction-level verification |
| **Decompile** | Readable pseudocode; rename/retype variables; inspect parameters and return values |
| **Function Graph** | One function's CFG: basic blocks, branch edges, loops, and paths |
| **Function Call Trees / Call Graph** | Follow callers and callees across functions |
| **Symbol Table / Symbol Tree** | Filter and navigate symbols by name, type, namespace, reference count, or source |
| **Functions / Defined Strings / Defined Data tables** | Quickly find candidate functions, strings, or data |
| **Byte Viewer** | Inspect byte encodings in hex, ASCII, integer, address, or disassembled formats |
| **Program Tree** | Change the memory-block/fragment view; organize or modularize program regions |
| **Bookmark Manager** | Review and filter bookmarks, including user notes and analysis/importer messages |
| **Data Type Manager / Data Type Preview** | Find, apply, and preview types when data interpretation is uncertain |

The Listing and Decompile windows cross-highlight related items, but a source statement does not necessarily correspond to one assembly instruction. Ghidra's displayed image base may also make addresses differ from those shown by command-line tools; check the image base and address context before comparing.

### Navigation and annotation quick reference

- **`G`**: Goto an address, offset, label, or symbol. Wildcards such as `FUN*` can produce a sortable/filterable result table.
- **XREFs**: follow a function call to its callee, or find code that refers to a data item/label. Reference annotations indicate kinds such as read, write, pointer, jump, or call.
- **Back/Forward navigation**: return to a previous location after following references.
- **Middle-click in Listing**: highlight matching text; register highlighting can show related register uses and initialization in scope.
- **Hover**: preview referenced symbols or data types.
- **`L`**: create/edit a label at an address.
- **`;`**: open the comment editor; choose the appropriate comment type.
- **Bookmarks**: mark useful addresses and revisit/filter them through Window > Bookmarks.
- **Snapshots**: preserve a view of another location/function without having it follow normal navigation.
- **`F`**: create a defined function at a well-formed subroutine entry. Do not confuse this with the data-cycle shortcuts below.
- **Data-cycle shortcuts**: `B` cycles byte/word/dword/qword; `"` cycles char/ASCII/Unicode strings; `F` cycles float/double. Key bindings can depend on context and tool configuration.

Comments may include links to addresses, symbols, programs, or URLs. Label names and comments are useful for recording what you have verified; keep guesses clearly distinguished from facts.

### Search and lookup: choose the matching search

| Search feature | Use it to find… | Important distinction |
| --- | --- | --- |
| **Goto (`G`) / wildcard table** | Labels or symbols by name/pattern, or an address/offset | `FUN*` finds matching symbols; sort/filter the results |
| **Search Program Text** | Text already present in Ghidra markup: labels, comments, fields, etc. | Searches annotations/markup, not arbitrary raw bytes; no wildcards |
| **Search Memory** | A byte pattern, string, number, or regular-expression pattern in memory | Search can be restricted to a selection |
| **Search for Strings** | Potential ASCII/Unicode strings in memory | Results can include undefined strings; use Make Strings if appropriate |
| **Search for Scalars** | A constant value or range (hex with `0x` or decimal) | Check representation and width before interpreting a match |
| **Search for Direct References** | Stored absolute-address values that point to an address | Relative call displacements are not direct references |
| **Search for Address Tables** | Repeated direct references that may form a pointer/address table | Can create a table and, if entries point to code, initiate disassembly |
| **Search for Matching Instructions** | Repeated instances of a selected instruction | Choose whether operands must also match |
| **Search for Instruction Patterns** | Repeated sequences, such as similar function prologues | Mask operands/values that are expected to vary (e.g. stack-frame size) |

Tables support sorting and filtering; learn how to add a column when the task requires a property such as function size. Use result tables rather than scrolling blindly.

### Function Graph essentials

- Nodes are basic blocks; edges are control flow. A call may occur within a block and does not by itself split that block.
- In the syllabus: green = conditional positive/taken; red = conditional negative/fall-through; blue = unconditional or switch edge.
- Clicking a block navigates to it; double-clicking an edge goes to its destination, then to its source on a subsequent double-click.
- Use **Show Paths From/To**, **Show Loops**, or scoped-flow highlighting to focus on the relevant region.
- The focused block follows the current Listing/Decompile location. Zoom to the vertex if needed.
- Node grouping/collapsing can summarize an already understood region; ordinary navigation does not require it.

### Fixing an uncertain interpretation

1. Check whether the bytes are marked as code, defined data, or undefined (`??`, `undefined4`, `undefined8`, etc.).
2. Use Data Type Preview or Disassembled View to compare plausible interpretations before committing.
3. Apply a type or ask Ghidra to disassemble when the bytes support that hypothesis.
4. If the disassembly succeeds but the code is a real subroutine, use Create Function (`F`).
5. Notice red-cross errors in Listing and warnings in Decompile; they may indicate a bad decode or user-defined interpretation.
6. Use undo if a tentative change makes the result inconsistent.

## 4. Ghidra navigation between related artifacts

These are navigation recipes for finding relationships, not claims that one particular artifact must exist.

### A string or error message

1. Search for strings or open the Defined Strings table.
2. Select a likely relevant string and inspect its address and references.
3. Follow XREFs to the using function.
4. Inspect the caller, branch condition, and any nearby output/termination calls.
5. Verify the decision in Listing; use Decompile for a quick summary.

### A function or its callers

1. Use Goto with a label/pattern or the Functions table.
2. Inspect the function and its call instructions.
3. Follow a call/XREF to a callee; use Function Call Trees for caller/callee context.
4. Use the callee's parameters and return value to interpret the caller; update names/types only when evidence supports them.

### A global variable or data item

1. Find it through a symbol, string/scalar search, or an address/reference table.
2. Inspect XREFs to distinguish reads, writes, and pointer references.
3. Follow each relevant code reference and inspect the surrounding function.
4. Use runtime observation if the question depends on which value changes during execution.

### A branch or loop

1. Open Function Graph and locate the relevant block/edge.
2. Read the branch condition in Listing or Decompile.
3. Trace the relevant paths to a return, call, or state update.
4. Treat the graph as a static approximation; runtime traces can help establish which path occurred in a particular run.

### Source note

The material in this guide is based on the two syllabi named above. It does not attempt to cover other course subjects whose PDFs have not yet been provided.
