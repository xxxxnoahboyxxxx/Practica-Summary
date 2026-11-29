# Checkpoint: All Practical Exam Study Guides Complete

**Date:** Session completion  
**Status:** ✅ All competencies covered

## Summary

All 11 practical exam study guides are now complete, covering all core competencies for the SHP practical exam.

## Coverage map (updated)

| Competency | Guide | Status |
|---|---|---|
| Executable files, libraries, metadata, ELF/PE | [Executable Binaries and Libraries Study Guide](./SHP_Executable_Binaries_and_Libraries_Study_Guide.md) | ✅ |
| Disassembly, decompilation, Ghidra | [Disassemblers, Decompilers, and Ghidra Guide](./SHP_Disassemblers_Decompilers_Ghidra_Practical_Exam_Study_Guide.md) | ✅ |
| Debugging with GDB/Ghidra; tracing with strace/ltrace | [Debugging and Sniffing Guide](./SHP_Debugging_and_Sniffing_Study_Guide.md) | ✅ |
| MATE attack strategies and case studies | [MATE Attack Strategies Guide](./SHP_MATE_Attack_Strategies_Study_Guide.md) | ✅ |
| Static tampering and code editing in Ghidra | [Code Editing with Ghidra Guide](./SHP_Code_Editing_with_Ghidra_Study_Guide.md) | ✅ |
| Frida dynamic instrumentation | [Frida Primer Guide](./SHP_Frida_Primer_Study_Guide.md) | ✅ |
| Software obfuscation concepts | [Software Obfuscation Guide](./SHP_Software_Obfuscation_Study_Guide.md) | ✅ |
| Memory scanning and manipulation with scanmem | [Scanmem Study Guide](./SHP_Scanmem_Study_Guide.md) | ✅ |
| Dynamic analysis with `LD_PRELOAD` interposition | [LD_PRELOAD Interposition Guide](./SHP_LD_PRELOAD_Interposition_Study_Guide.md) | ✅ |
| Source-to-source obfuscation with Tigress | [Tigress Obfuscation Guide](./SHP_Tigress_Obfuscation_Study_Guide.md) | ✅ |
| Practical exam preparation and time management | [Practical Exam Preparation Guide](./SHP_Practical_Exam_Preparation.md) | ✅ |

## Files created this session

### Three new subject guides

1. **[SHP_Scanmem_Study_Guide.md](./SHP_Scanmem_Study_Guide.md)**
   - Covers the scanmem memory scanning tool workflow
   - Demonstrates progressive search: initial search → narrow → verify → modify
   - Includes lab integration: installation, PID lookup, command sequence
   - Exam relevance: finding and manipulating memory values in running programs

2. **[SHP_LD_PRELOAD_Interposition_Study_Guide.md](./SHP_LD_PRELOAD_Interposition_Study_Guide.md)**
   - Covers dynamic interposition of library calls using `LD_PRELOAD`
   - Demonstrates dlsym, function pointers, and interposer templates
   - Includes 4 common patterns: logging, return value modification, argument tampering, side effects
   - Exam relevance: tracing, modifying, and testing program behavior without recompilation

3. **[SHP_Tigress_Obfuscation_Study_Guide.md](./SHP_Tigress_Obfuscation_Study_Guide.md)**
   - Covers Tigress source-to-source obfuscator command-line usage
   - Demonstrates transformations: EncodeString, EncodeArithmetic, Flatten, Merge, AntiTaint
   - Includes lab tasks (1–4): obfuscating strings, operations, control flow, and library calls
   - Exam relevance: configuring and verifying obfuscation with Ghidra, strings, and ltrace

### Updated files

4. **[SHP_Practical_Exam_Preparation.md](./SHP_Practical_Exam_Preparation.md)**
   - Updated coverage map to include all 10 subject guides
   - Updated practice plan Section 2 to reflect that all guides are now complete
   - Links to all three new guides in the competencies table
   - Cross-references for navigating between guides

## Key features of the new guides

### Scanmem Guide
- **Workflow:** progressive refinement through repeated searches
- **Commands:** `search`, `list`, `set`, `update`, `reset`
- **Exam scenario:** given a running program, locate and modify a memory value

### LD_PRELOAD Guide
- **Core concept:** intercepting library calls at runtime
- **Template:** `dlsym(RTLD_NEXT, "function_name")`, function pointer, wrapper function
- **Four patterns:**
  1. Logging arguments and return values
  2. Modifying return values
  3. Tampering with arguments
  4. Adding side effects
- **Exam scenario:** given a program and a library call, write an interposer to demonstrate control

### Tigress Guide
- **Tool model:** source-to-source obfuscator; configure via command-line and Makefile
- **Transformation choices:** select based on the goal (hide strings, arithmetic, control flow, etc.)
- **Verification:** use Ghidra, `strings`, and `ltrace` to confirm obfuscation took effect
- **Four lab tasks:**
  1. Obfuscate string constants (EncodeString)
  2. Obfuscate arithmetic operations (EncodeArithmetic)
  3. Obfuscate control flow (Flatten, Merge)
  4. Hide library calls (AntiTaint)
- **Exam scenario:** given an obfuscation goal, configure Tigress, verify the result

## Exam readiness checklist

All 11 competencies from the exam brief now have dedicated study material:

- ✅ Metadata retrieval (binutils) → Executable Binaries guide
- ✅ Simple tracing → Debugging and Sniffing guide
- ✅ Ghidra disassembler, decompiler, debugger → Disassemblers/Decompilers guide + Code Editing guide
- ✅ Frida dynamic instrumentation → Frida Primer guide
- ✅ LD_PRELOAD interposition → LD_PRELOAD Interposition guide
- ✅ Scanmem memory scanning → Scanmem guide
- ✅ Tigress obfuscation → Tigress Obfuscation guide
- ✅ Software obfuscation concepts → Software Obfuscation guide
- ✅ MATE attack strategies → MATE Attack Strategies guide
- ✅ Assembler and Linux binary basics → Executable Binaries + Disassemblers guides
- ✅ Exam time management and strategy → Practical Exam Preparation guide

## Next steps for final preparation

1. **Study each guide** in order of tool complexity:
   - Start with metadata and binary format basics (Executable Binaries)
   - Move to Ghidra fundamentals (Disassemblers/Decompilers)
   - Practice tracing and debugging (Debugging and Sniffing)
   - Study dynamic tools in order: Frida → LD_PRELOAD → Scanmem
   - Finish with high-level strategy: MATE Attacks, Code Editing, Obfuscation, Tigress

2. **Rehearse each workflow** with the lab binaries:
   - Scanmem: narrow a memory search and verify the modification
   - LD_PRELOAD: write and test one interposer from each pattern
   - Tigress: configure a Makefile to obfuscate a lab binary and verify with Ghidra

3. **Run timed practice rounds** (20–25 minutes) using mixed tasks from all guides

4. **Identify weak areas** and return to the specific guide + lab material to drill

## Notes

- All guides assume the **exam scope:** tools and features demonstrated in class and labs; not high-level strategic thinking.
- All guides include **exam-relevant scenarios** at the end or woven throughout.
- The guides are **independent documents** but cross-reference each other where workflows overlap.
- The [Practical Exam Preparation guide](./SHP_Practical_Exam_Preparation.md) ties all subjects together with a unified approach.

---

**All competencies covered. Ready for exam preparation.**
