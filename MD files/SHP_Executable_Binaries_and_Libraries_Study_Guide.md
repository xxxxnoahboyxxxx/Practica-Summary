# SHP Module 1: Executable Binaries and Libraries

## 1. Core concepts

### Compilation, assembly, and linking

Separate compilation produces **object files** (`.o`). A source file can define symbols and reference undefined symbols. The linker:

1. Collects required object files.
2. Resolves undefined symbols against definitions.
3. Merges sections of the same type.
4. Adds required startup, library, and runtime code.
5. Applies static relocations.

For static libraries, these are archives of object files. The linker selects object files only as needed to resolve unresolved symbols, iterating until none remain.

For dynamic libraries, symbol resolution and relocation are completed mainly when the executable or library is loaded.

### Symbols

A symbol has a name, type information, binding/visibility information, and optionally a location.

- **Defined symbol:** the symbol is implemented or allocated in this file.
- **Undefined symbol (`UND`):** referenced here but defined elsewhere.
- Symbol type distinguishes functions from objects/data.
- Static/local symbols are not intended for external references.
- `readelf -s`/`readelf --syms`: static symbol table.
- `readelf --dyn-syms`: dynamic symbol table.
- `objdump -t`: static symbols.
- `objdump -T`: dynamic symbols.
- `objdump -C`: demangle C++ names.

### Alignment

- Alignment ensures addresses satisfy hardware and optimization requirements.
- Padding is inserted between section elements.
- A combined section gets the strictest/highest alignment of its component sections.
- `.bss` alignment comes from the strictest alignment required by variables in it.

### Position-dependent versus position-independent code

- **PIC/PIE:** code and data can be mapped at varying addresses. Uses relative addressing and tables such as GOT/PLT where appropriate.
- **Non-PIE/non-PIC:** fixed-address assumptions allow absolute/immediate addresses and shorter or faster code.
- PIE is position-independent executable code, commonly identified by ELF file metadata.
- Linux PIE can use RIP-relative addressing (for example, `lea ...(%rip), %rdi`) rather than fixed immediate addresses.

### Relocations

A relocation is metadata telling a linker or loader to calculate a value and write it into a placeholder.

- The compiler emits placeholders and relocation records because final addresses are unknown at compilation.
- Static linking applies many relocations.
- Dynamic linking leaves loader-required relocations for runtime.
- `readelf -r` or `objdump -r`: relocations.
- `readelf -R` or `objdump -R`: dynamic relocations, depending on the tool syntax.

When comparing files, distinguish:

- `main.o` versus linked `binary`: unresolved placeholders become final RIP-relative or absolute values.
- Relocations in a data section: store the address of another symbol in a pointer.
- No relocation after linking: the linker has completed it.

Common x86-64 ELF relocation concepts to recognize:

| Type | Typical role |
| --- | --- |
| `R_X86_64_PC32` | 32-bit signed PC-relative address, often a call or RIP-relative data reference |
| `R_X86_64_PLT32` | PC-relative call through a PLT stub |
| `R_X86_64_64` | 64-bit absolute address field |
| `R_X86_64_GLOB_DAT` | Place resolved global symbol address in GOT |
| `R_X86_64_JUMP_SLOT` | Resolve a function address used by a lazy-binding PLT entry |
| `R_X86_64_RELATIVE` | Base plus addend, used for PIE/runtime rebasing |

Exact formulas should be looked up in the ELF x86-64 ABI when required, rather than guessed.

### Stripping

Stripping removes static debug and symbol information that is no longer required for execution.

- Stripped binary: smaller and harder to reverse-engineer.
- Dynamic symbols are usually retained because the loader needs them.
- `.symtab` and `.strtab` are commonly removed.
- `.dynsym`, `.dynstr`, and runtime relocation metadata remain as required.
- Debug sections and source-line mapping disappear.

For reverse-engineering resilience:

- Strip symbols and debug information.
- PIE/PIC and dynamic linking are useful obfuscation/indirection barriers, but not security.
- Static linking hides or moves imports and substantially increases binary size.
- Avoid relying on one protection mechanism alone.

## 2. ELF section map

| Section | Purpose | Memory |
| --- | --- | --- |
| `.text` | Executable code | RX |
| `.init` | Runtime initialization code | RX |
| `.fini` | Runtime finalization code | RX |
| `.init_array` / `.fini_array` / `.ctors` / `.dtors` | Constructor/destructor function pointers | RW |
| `.plt` | Dynamically linked function-call stubs | RX |
| `.got` | Addresses of resolved global data/functions | RW |
| `.got.plt` | GOT entries for dynamically linked PLT calls | RW |
| `.data` | Mutable, nonzero, initialized static data | RW |
| `.bss` | Mutable, zero-initialized static data; no file bytes | RW |
| `.rodata` | String literals and constant static data, virtual tables, RTTI | R |
| `.interp` | Dynamic interpreter path | R |
| `.dynamic` | NEEDED libraries and runtime linking metadata | R/W |
| `.dynsym` | Dynamic symbol table | R |
| `.dynstr` | Names for dynamic symbols | R |
| `.rela.dyn` | Dynamic relocations | R |
| `.rela.plt` | PLT-related relocations | R |
| `.eh_frame`, `.eh_frame_hdr` | Exception and stack-unwinding metadata | R |
| `.symtab` | Full static symbol table | Not loaded |
| `.strtab` | Static symbol names | Not loaded |
| `.shstrtab` | Section names | Not loaded |
| `.comment` | Compiler/linker version information | Not loaded |

ELF section types:

- `PROGBITS`: actual code/data/debug bytes.
- `NOBITS`: reserved zero-filled memory such as `.bss`.
- `SYMTAB`: full linker symbol table.
- `DYNSYM`: minimal runtime symbol table.
- `STRTAB`: string table.
- `REL`/`RELA`: relocations.
- `DYNAMIC`: dynamic-link metadata.
- `HASH`: symbol hash table.

Important flags:

- `A`/`ALLOC`: occupies memory at load time.
- `W`/`WRITE`: writable.
- `E`/`EXECINSTR`: executable.

## 3. Linux tool quick reference

### `file`

```bash
file binary
```

Use for: ELF/PE, architecture, 32/64-bit, endianness, PIE/ET_EXEC, static/dynamic hint, interpreter, stripped/build metadata. It is heuristic; verify unusual cases with `readelf`.

### `readelf`

```bash
readelf -h binary          # ELF header
readelf -S binary          # section headers
readelf -l binary          # program headers / segments
readelf -d binary          # dynamic section
readelf -r binary          # relocations
readelf -s binary          # static and dynamic symbols
readelf --dyn-syms binary  # dynamic symbols only
readelf -n binary          # notes
readelf -x .got binary     # hex dump section
readelf -p .interp binary  # string dump section
readelf --debug-dump=info binary
readelf -W -S binary       # wide section output
readelf -a binary          # broad all-information dump
```

### `objdump`

```bash
objdump -d binary          # executable sections
objdump -D binary          # everything
objdump -S binary          # source interleaved; needs debug data
objdump -l binary          # file/line annotations
objdump -t binary          # static symbol table
objdump -T binary          # dynamic symbol table
objdump -C -t binary       # demangled symbols
objdump -r binary          # relocations
objdump -R binary          # dynamic relocations
objdump -h binary          # section headers
objdump -f binary          # file header
objdump -p binary          # private format headers
objdump --start-address=0x... --stop-address=0x... -d binary
objdump -no-show-raw-insn -d binary
```

### `ldd`

```bash
ldd binary
ldd -u binary              # unused direct dependencies
ldd -r binary              # resolve data and function relocations
```

Do not execute untrusted binaries with `ldd` in a security-sensitive environment; it can invoke loader-dependent code.

### `strings`

```bash
strings binary
strings -n 8 binary        # sequences of at least 8 characters
strings -t x binary        # file offsets in hexadecimal
strings -e l binary        # little-endian 16-bit strings
strings -e b binary        # big-endian 16-bit strings
strings -d binary          # initialized/loaded data only
```

Workflow: locate a string with `strings -t x`, then map the file offset to a section with `readelf -S`/`-x`, or disassemble references to that section.

## 4. ELF dynamic linking

- `.interp`: identifies the dynamic loader.
- `.dynamic`: lists dependencies (`NEEDED`) and loader metadata.
- `.dynsym`/`.dynstr`: imported/exported dynamic symbols and names.
- `.rela.dyn`/`.rela.plt`: runtime relocation records.
- `.got`: addresses for globally referenced data and dynamically resolved pointers.
- `.got.plt`: part of GOT used by the PLT.

### PLT

The text section calls a PLT stub for a dynamically linked function.

Typical flow:

1. Code calls `puts@plt`.
2. PLT stub loads/resolves the function address from GOT/PLT metadata.
3. Control transfers to the resolved library function.

The `.got.plt` entry is updated after symbol resolution/lazy binding.

### GOT

For external data, code first loads a pointer from the GOT, then dereferences that pointer.

This avoids encoding process-specific absolute addresses directly in `.text`.

## 5. PIE and address comparison

Recognize x86-64 RIP-relative addressing:

```asm
lea 0x1234(%rip), %rdi
mov 0x1234(%rip), %rax
```

- RIP-relative addresses depend on the instruction's runtime address plus the encoded displacement.
- PIE can safely run at varying base addresses.
- Absolute address operands in non-PIE code may be fixed at link time.

The two `lea` instructions loading values into `%rdi` in Exercise 3 calculate addresses, not copy bytes. They use same/general addressing mode as the RIP-relative `mov` instructions, but direct immediate `mov` operands can be position-dependent.

## 6. Static linking versus dynamic linking

| Property | Static linking | Dynamic linking |
| --- | --- | --- |
| Library code | Copied/linked into executable | Loaded separately at runtime |
| Symbol resolution | Mostly at link time | Completed/updated by loader |
| Startup | No shared-library dependency resolution | Uses `.interp` and `.dynamic` |
| Binary size | Usually larger | Usually smaller |
| Reverse-engineering | Library code and symbols may be in executable | Imports are compact and visible in dynsym/IAT or GOT/PLT |
| PIE | Can be static or PIE | Commonly PIE |

Static linking against glibc usually adds substantially more startup/library code and symbols than a dynamically linked libc binary.

## 7. Windows PE/COFF

### PE address terms

```text
offset = position in on-disk PE file
RVA    = relative virtual address from preferred base
VA     = actual loaded address
BA     = preferred or actual base address

RVA = VA - BA
VA  = BA + RVA
```

Example:

- `.text` offset start: `0x300`
- instruction offset: `0x310`
- `.text` RVA: `0x1000`
- BA: `0x4000`
- `.text` VA: `0x5000`
- instruction VA: `0x5000 + (0x310 - 0x300) = 0x5010`
- instruction RVA: `0x5010 - 0x4000 = 0x1010`

### PE structures

- **EAT/exports:** symbols this DLL provides, addressable by name or ordinal.
- **IAT/imports:** addresses resolved from external DLLs.
- **Resources:** icons, cursors, bitmaps, fonts, dialogs, etc.
- **Fixups/relocations:** locations that must be patched if the PE loads at an address different from its preferred base.

An import is structured by DLL, with each imported symbol:

- identified by name;
- associated with an export ordinal hint;
- resolved to a value in the IAT.

The hint is only a guess. The loader should compare names before trusting the EAT index.

PE calls differ from Linux:

- A statically linked function can be called directly.
- A dynamically imported function can be called through a small IAT-indexing/indirect-call fragment.
- DLL data pointers can be fixed up or redirected through the IAT.

Windows object files are **COFF**, not PE. COFF relocations are section-relative; PE relocations are RVA-oriented.

## 8. Attack/localization strategies

### Crypto asset localization

Look for relationships among:

- crypto function calls;
- code that invokes crypto code;
- code that accesses crypto data;
- crypto key constants/global data;
- crypto input/output buffers;
- caller/callee relationships and data passed across calls.

Useful evidence:

- distinctive constants or names in `.rodata`;
- symbolized crypto function names;
- cross-references between calls and data accesses;
- key-sized data buffers and copies.

### License-check localization

Look for:

- a license/check function;
- calls to `printf` or error formatting;
- calls to `exit`;
- branches or comparisons that control later behavior;
- an error string in `.rodata`;
- nearby calls to a check function.

Badly implemented checks often have clear control-flow and plaintext error strings.

### Resource/game-hack localization

Look for:

- gameplay code;
- code that reads or updates the resource value;
- global/resource object data;
- pointer-chain dereferences;
- code that displays or uses the resource;
- writes and reads from nearby addresses.

Useful evidence: cross-references from display code, gameplay code, and memory writes to the same resource variable or object.

## 9. Exercise review

### Exercise 1: symbols

- Compare `string1` and `string2`: distinguish storage/global lifetime from local or differently initialized representation.
- `UND` means undefined in this object file; resolution must come from another object or library.
- Function symbols use function type/code location; data symbols use object type/data section location.

### Exercise 2: alignment

- Source declarations determine strictest alignment requirements.
- A linker combined section uses the maximum alignment among component sections.
- The executable `.bss` alignment is the maximum requirement of linked `.bss` components.

### Exercise 3: PIE

- `lea` loads an address; it does not copy/initialize the object.
- PIE uses RIP-relative addressing and can be moved.
- Non-PIE code may use fixed address/immediate operands and be faster or shorter.
- Non-PIE optimization is not used for the RIP-relative copy operations because they still require global/pointer addressing.

### Exercise 4: static linking

- Linked binaries contain startup and runtime functions absent from the original object files.
- `.init`, `.fini`, constructors, destructors, and `main` setup infrastructure appear.
- Static glibc creates many more symbols and much larger text/data sections than a dynamically linked binary.

### Exercise 5: relocations

- Object code contains placeholders that become resolved after section addresses are assigned.
- Compare changed instruction bytes with relocation offsets and types.
- `main.o` has relocation entries; linked binaries usually have resolved bytes and fewer matching object relocation records.
- Data-pointer relocation in PIE uses dynamic/base-relative information, while non-PIE code can use direct fixed addresses.

### Exercise 6: stripping static symbols

- Compare `.symtab` and static symbol counts.
- Unstripped binaries expose function/variable names and local symbols.
- Stripped binaries retain only information necessary for execution, but the exact difference depends on format and build.

### Exercise 7: dynamic symbols

- Stripping normally affects static symbols more than dynamic symbols.
- Dynamic linking requires exported/imported symbol names and runtime relocation metadata.
- Static binaries normally have fewer useful dynamic imports.
- Dynamic disassembly in an unstripped binary is more readable because names label calls and variables.

### Exercise 8: PLT/GOT

- A `.text` call to `puts@plt` enters a stub.
- The stub uses GOT/PLT relocation data and transfers control to the resolved library function.
- GOT-based data access loads the external data address before dereferencing it.

### Exercise 9: Windows

- Inspect imports by DLL and count symbols in `libb.dll`.
- Identify other imported DLLs.
- Compare export EAT ordinals with hints in the IAT.
- Find preferred base addresses and section RVAs/VAs.
- Verify disassembled `.text` addresses against section VA values.
- Distinguish direct calls to statically linked/internal functions from indirect IAT calls to imported functions.
- Match a `.data` fixup address to the on-disk `.data` address of `ptr_b1`.

### Exercise 10: strings

```bash
strings -t x /bin/ls
strings -d binary
```

- Plaintext strings provide entry points for license checks, crypto, errors, commands, file formats, and configuration.
- `-t x` provides an offset for follow-up disassembly or hex dumping.
- `-d` reduces noise and focuses on initialized data.
