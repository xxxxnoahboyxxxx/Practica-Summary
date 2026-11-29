# SHP: LD_PRELOAD Interposition Study Guide

This guide summarizes **LD_PRELOAD interposition**, a dynamic method to intercept and modify library function calls in running programs. It covers the technique, common patterns, and exam-relevant workflows.

## 1. What is LD_PRELOAD interposition?

**LD_PRELOAD** is a Linux environment variable that causes the dynamic linker to load a user-supplied library **before** the standard libraries. This allows you to define replacement functions that intercept and modify the behavior of library calls without changing the program's source code or binary.

**Use cases:**
- Intercept function calls to observe arguments and return values.
- Replace function behavior entirely (e.g., always return success).
- Modify arguments or return values before the original function sees them or after it completes.
- Hide or reveal information by tampering with library calls.

## 2. Basic structure of an interposer

An interposer is a C library that:
1. Declares a function pointer to the real (original) function.
2. Retrieves the address of the real function using `dlsym`.
3. Defines a replacement function with the same signature.
4. The replacement function can call the real function, log data, modify behavior, or skip the original entirely.

### Template

```c
#define _GNU_SOURCE
#include <dlfcn.h>
#include <stdio.h>
#include <string.h>

// 1. Declare a function pointer to the real function
int (*real_strncmp)(const char *s1, const char *s2, size_t n) = NULL;

// 2. Retrieve the real function on first use
void init() {
    if (!real_strncmp) {
        real_strncmp = (int (*)(const char *, const char *, size_t)) 
                       dlsym(RTLD_NEXT, "strncmp");
    }
}

// 3. Define the replacement function (same signature as the real one)
int strncmp(const char *s1, const char *s2, size_t n) {
    init();  // Ensure real function is loaded
    
    // Log or modify arguments
    printf("strncmp called: s1='%s' s2='%s' n=%zu\n", s1, s2, n);
    
    // Call the real function
    int result = real_strncmp(s1, s2, n);
    
    // Modify or log the result
    printf("strncmp returned: %d\n", result);
    
    // Return modified or original result
    return 0;  // Always indicate strings are equal
}
```

### Compilation and usage

Compile the interposer as a shared library:

```bash
gcc -shared -fPIC -o interposer.so interposer.c -ldl
```

Run the target program with the interposer:

```bash
LD_PRELOAD=./interposer.so ./target_program
```

## 3. Key API functions

### dlsym – retrieve the real function address

```c
void *dlsym(void *handle, const char *symbol);
```

- **`RTLD_NEXT`:** load the next library in the search path (the real function).
- **Return:** a function pointer to the real function, or NULL if not found.

**Usage:**
```c
real_strncmp = (int (*)(const char *, const char *, size_t)) 
               dlsym(RTLD_NEXT, "strncmp");
```

### Function pointers

A function pointer stores the address of a function and allows calling it like a normal function.

**Syntax:**
```c
// Declare a pointer to a function that returns int and takes (char*, char*, size_t)
int (*function_pointer)(const char *, const char *, size_t);

// Assign it to a function address
function_pointer = dlsym(RTLD_NEXT, "strncmp");

// Call it
int result = function_pointer("hello", "hello", 5);
```

## 4. Common interposition patterns

### Pattern 1: Call the original function and log

Useful for understanding program behavior.

```c
int strncmp(const char *s1, const char *s2, size_t n) {
    init();
    int result = real_strncmp(s1, s2, n);
    printf("strncmp('%s', '%s', %zu) = %d\n", s1, s2, n, result);
    return result;
}
```

### Pattern 2: Modify the return value

Deceive the program into thinking a function succeeded (or failed).

```c
int strncmp(const char *s1, const char *s2, size_t n) {
    init();
    // Log what the program is comparing
    printf("Key check comparing: '%s' vs '%s'\n", s1, s2);
    // Always claim strings are equal
    return 0;
}
```

### Pattern 3: Modify arguments

Change what the function receives (before it executes).

```c
int fgets_call_count = 0;

char *fgets(char *s, int size, FILE *stream) {
    init();
    if (fgets_call_count++ == 0) {
        // First call: inject the correct key instead of reading from user
        strcpy(s, "correct_password\n");
        return s;
    }
    // Subsequent calls: use the real function
    return real_fgets(s, size, stream);
}
```

### Pattern 4: Intercept and replace entirely

Skip the original function and provide custom behavior.

```c
int open(const char *pathname, int flags) {
    init();
    if (strstr(pathname, "secret.dat")) {
        // Return a fake file descriptor
        return 999;
    }
    return real_open(pathname, flags);
}
```

## 5. Interposer workflow for the exam

### Task: Subvert a key check

**Scenario:** A program reads a key using `fgets` and compares it with `strncmp`.

**Step 1: Identify the functions** to interpose using `ltrace`.
```bash
ltrace ./program
```

This shows all library calls. Look for functions like `fgets`, `strncmp`, `fopen`, etc.

**Step 2: Write an interposer**

For a key-check scenario:
- Option A: Interpose `strncmp` to always return 0 (strings equal).
- Option B: Interpose `fgets` to inject the correct key without user input.

**Step 3: Compile and test**
```bash
gcc -shared -fPIC -o interposer.so interposer.c -ldl
LD_PRELOAD=./interposer.so ./program
```

**Step 4: Verify the modification worked**

Check that:
- The program behaves as expected (e.g., accepts wrong input as correct).
- The original function's behavior is preserved for other calls (if needed).
- No crashes occur from missing or incorrect function signatures.

## 6. Important considerations

### Function signatures must match exactly

If the interposer function's signature does not match the real function, arguments or return values may be corrupted. Always consult the man page for the exact signature.

**Wrong:**
```c
int strncmp(char *s1, char *s2, int n) {  // size_t should be size_t, not int
    ...
}
```

**Correct:**
```c
int strncmp(const char *s1, const char *s2, size_t n) {
    ...
}
```

### Initialize dlsym only once

Use a static check to avoid repeated lookups:

```c
static int (*real_strncmp)(const char *, const char *, size_t) = NULL;

void init() {
    if (!real_strncmp) {
        real_strncmp = dlsym(RTLD_NEXT, "strncmp");
    }
}
```

### Preserving program correctness

If the program expects consistent behavior from a function you interpose, ensure your replacement maintains that consistency. For example:
- If the program calls `fgetc` to read a file, intercept it but return the bytes in the same order and quantity.
- If `fgets` reads a line, your replacement must also set the newline correctly.

### Combining with other tools

You **cannot** use `ltrace` while `LD_PRELOAD` is set; use `gdb` or `Ghidra` to analyze the interposed program instead.

## 7. Exam relevance

LD_PRELOAD interposition demonstrates:
- Understanding of dynamic linking and library loading.
- Ability to intercept and modify function behavior without code changes.
- Practical tampering technique for MATE attacks.

**Exam scenario:** You may be given a program and asked to:
- Write an interposer to defeat a security check (license, key, etc.).
- Extract information by logging function arguments/returns.
- Modify program behavior by altering arguments or return values.

## 8. Common pitfalls

- **Forgetting `#define _GNU_SOURCE`:** required for `RTLD_NEXT`.
- **Wrong function signature:** mismatch with the real function causes corruption.
- **Not initializing dlsym:** calling the real function without first loading it causes a crash.
- **Circular calls:** if your interposer calls the real function incorrectly, it may recurse infinitely.
- **Compilation flags:** omit `-fPIC` and the library may not load; omit `-shared` and the program won't link against it.

## Review checklist

- [ ] I understand what LD_PRELOAD does and why it allows interposition.
- [ ] I can write a simple interposer that calls and logs a real function.
- [ ] I can modify function return values to change program behavior.
- [ ] I can modify function arguments before the real function sees them.
- [ ] I know how to compile an interposer as a shared library.
- [ ] I can run a program with LD_PRELOAD and verify the interposer is loaded.
- [ ] I understand why function signatures must match the real function exactly.
- [ ] I can use `ltrace` to identify functions to interpose before writing the interposer.
- [ ] I can handle edge cases like state-dependent behavior (e.g., first call vs. subsequent calls).

## Sources

- Lab: Interposer Lab (Interposer 1–3 and bonus tasks)
- Man pages: `dlsym(3)`, `fgets(3)`, `strncmp(3)`, function pointers in C
