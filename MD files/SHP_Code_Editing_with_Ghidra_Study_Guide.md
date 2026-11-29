# SHP: Code Editing with Ghidra Study Guide

This guide summarizes **“Code Editing with Ghidra.”** It focuses on static tampering, the Ghidra code-editing workflow, and the risks of changing instruction encodings. Exam logistics and material from other subjects are kept in the separate practical-exam preparation document.

**📌 Quick reference:** See the [SHP Tool Cheat Sheet](./SHP_Tool_Cheat_Sheet.md#ghidra-cheat-sheet) for Ghidra keyboard shortcuts, especially **Patch Instruction** (`Ctrl+Shift+G`) and **Export Program** (`O`).

## 1. Static tampering

Static tampering changes code or data in the program or library image stored on disk, with the goal of changing program behavior. The syllabus gives several motivations:

- Change functionality to suit the user's needs, such as bypassing a license check or changing game behavior.
- Disable protective functionality, such as code guards.
- Use existing functionality to reveal information, for example by changing control flow around a routine.
- Change keys or identifiers involved in authentication or watermarking.

The important distinction is **where the change is made**: static tampering changes the on-disk image, unlike runtime changes that exist only while a process is running.

## 2. Manual patching and rewriting

Once code has been understood through static or dynamic analysis, a manual patch can replace original bytes—and therefore instructions—with different bytes. The syllabus notes that trampolines can often preserve the locations of untouched instructions and data, avoiding the need to relocate them.

The source distinguishes this direct patching from **static binary rewriting tools**, which can rewrite a binary and inject functionality even when symbols, relocation information, and debugging information have been stripped. Such rewriting may substantially change code/data layout, making changes easier to notice, and can introduce performance overhead, especially with indirect control flow.

These are techniques described by the syllabus; the practical focus here is editing and exporting a patch in Ghidra.

## 3. Editing code in Ghidra

Ghidra offers two approaches in the CodeBrowser:

### Patch Instruction (preferred for instructions)

1. In the **Listing** window, navigate to the instruction you intend to change.
2. Open the instruction's context menu and choose **Patch Instruction**.
3. Enter the new opcode in uppercase and edit operands as needed.
4. If Ghidra offers multiple encodings, select the one that fits the intended instruction and available space.
5. Inspect the surrounding Listing to confirm the resulting instructions and bytes.

Ghidra presents valid opcodes and possible encodings for the target architecture. The same operands may have different encodings, for example an immediate encoded in one byte or in four bytes.

### Editing bytes in the Bytes window

Byte editing is a more cumbersome alternative:

1. Enable editing with the pencil control in the **Bytes** window.
2. To modify code bytes, first use the appropriate **Clear** option from the Listing context menu; Ghidra does not directly allow editing bytes that are currently defined as code.
3. Edit the bytes.
4. Use **Disassemble** from the Listing context menu to have Ghidra interpret the edited bytes as code again.

## 4. Instruction length and disassembly risks

An instruction's encoding length matters. If a replacement instruction is longer than the original, it can overwrite bytes belonging to the next instruction. Any part of that next instruction left over may become **undefined**. Disassembling again may then:

- Produce bytes that do not form valid instructions.
- Interpret the remaining bytes differently and become desynchronized from the intended instruction boundaries.

Before accepting a patch, inspect the full affected region—not just the edited line. Confirm that control flow and the following instructions still make sense.

## 5. Save the modified program to disk

Edits in the Bytes or Listing windows update the **Ghidra database**, not automatically the original file on disk. Running or debugging the original executable again will therefore use the old version.

To create a file containing the modified program:

1. In CodeBrowser, open **File → Export Program**.
2. Choose the **Original File** format.
3. Export the program, then use the exported file when you need to run or debug the patched version.

Keep the original and exported file distinct so you can identify which one you are testing.

## 6. Course exercise

The syllabus exercise uses the binary from the first lab. Locate its `JNZ` instruction, edit it so the program always prints the “key accepted” message, export the modified program, and verify that the exported version behaves as intended.

The exercise reinforces the complete workflow: locate the branch, understand its role, patch it in the Listing, check the resulting instruction bytes and boundaries, export the program, and test the exported copy.

## 7. Quick review

- **Static tampering:** modifies the stored program or library image.
- **Patch Instruction:** edits an instruction and its operands through assembly syntax.
- **Bytes window:** edits bytes directly; code bytes must first be cleared and later disassembled.
- **Encoding length:** a longer patch can overwrite following instructions and disrupt disassembly.
- **Ghidra database vs. file:** editing in CodeBrowser does not by itself change the original on-disk executable.
- **Export Program → Original File:** produces the modified file to run or debug.
- **Binary rewriting tools:** can rewrite stripped binaries, but may change layout and add runtime overhead.

## Review prompts

1. How does static tampering differ from changing a value only in a running process?
2. Why is **Patch Instruction** usually easier than editing code bytes directly?
3. What can happen if the replacement instruction needs more bytes than the original?
4. Why might the disassembler need to be invoked again after byte editing?
5. Why does starting the original executable after a Ghidra edit still run the unmodified program?
6. What are two trade-offs of static binary rewriting tools mentioned in the syllabus?

## Source

- [Code editing with Ghidra.pdf](<./PDF's/Code editing with Ghidra.pdf>)
