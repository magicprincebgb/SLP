## Welcome to SLP Crash Note from Mihraz Hossain.

This thing is short, covers and mainly focuses on our teachers suggestions for both MCQ and Big questions.

So best wishes, we will be starting with:

# 📘 WEEK 1 — INTRODUCTION TO C PROGRAMS & COMPUTER SYSTEMS

## 1️⃣ What is a C Program *really*?

A **C program** is just a **set of instructions** written in human-readable form.
The computer **cannot understand C directly**.
So we need **steps** to convert it into machine instructions.

This leads to the **Six Phases of a C Program**.



## 2️⃣ Six Phases of a C Program ⭐⭐⭐ (MCQ + BIG QUESTION)

You MUST remember the order.

### Step 1: **Editing**

* You write code in a file like:

  ```c
  hello.c
  ```
* Nothing happens yet — just typing.



### Step 2: **Preprocessing**

* Handles lines starting with `#`
* Examples:

  * `#include`
  * `#define`
* **Removes comments**
* Expands macros

📌 Example:

```c
#include <stdio.h>
```

gets replaced by actual code.

💡 **Exam sentence:**

> The preprocessor removes comments and expands macros.



### Step 3: **Compilation**

* Converts C code → **assembly language**
* Checks **syntax errors**
* Output is `.s` file (assembly)

📌 If there is a syntax error → compilation stops.



### Step 4: **Assembly**

* Assembly → **machine code**
* Output is `.o` (object file)

Still **not runnable**.



### Step 5: **Linking** ⭐⭐⭐

* Combines:

  * Your `.o` file
  * Library code (like `printf`)
* Produces final **executable**

📌 Missing function → **linker error**



### Step 6: **Loading**

* OS loads program into **memory**
* Creates process
* Program starts running



### 🔁 Summary (Exam Gold)

```
Editing → Preprocessing → Compilation → Assembly → Linking → Loading
```

👉 **Big question tip:**
Draw a simple diagram and explain each in 1–2 lines.



## 3️⃣ Input File in C Build Process (MCQ favorite)

* Input file: **`filename.c`**
* Not `.exe`
* Not `.o`



## 4️⃣ What Does a Debugger Do?

A **debugger** helps you:

* Stop execution
* Inspect variables
* Step through code

❌ It does NOT analyze C source logic
❌ It does NOT fix code automatically

✔ It works on **machine code + symbols**



## 5️⃣ Four Hardware Components of a Computer ⭐⭐⭐

### 1. **CPU**

* Executes instructions
* Has registers, ALU, control unit



### 2. **Main Memory (RAM)**

* Stores program + data
* Fast but volatile



### 3. **I/O Devices**

* Keyboard
* Disk
* Monitor



### 4. **System Bus**

* Connects all components
* Transfers data & control signals

📌 **MCQ sentence:**

> CPU, Memory, I/O devices, and System bus are the basic components.



## 6️⃣ Virtual Memory Space ⭐⭐⭐⭐ (BIG QUESTION)

This is VERY important.

### Simple idea:

Each program **thinks**:

> “I have my own memory.”

But in reality:

* Memory is shared
* OS manages mapping



### Why virtual memory is needed:

1. **Protection**

   * One program cannot overwrite another
2. **Isolation**

   * Each process has its own address space
3. **Convenience**

   * Program doesn’t care about physical memory



### Exam-ready definition:

> Virtual memory is an abstraction provided by the operating system that gives each process the illusion of having its own contiguous memory space.



## 7️⃣ Why This Matters for Exam

From Week 1, **exam can ask**:

* MCQ on compilation phases
* MCQ on debugger
* Big question on **virtual memory**
* Short question on hardware components



# 📘 WEEK 2 — **REPRESENTATION OF DATA**

## 1️⃣ Why Do We Study Data Representation?

Because **computers don’t understand numbers like humans do**.

* Humans: decimal (base-10)
* Computers: binary (base-2)

So we must know:

* How integers are stored
* How negative numbers work
* How floating-point numbers work
* How bytes are ordered in memory



## 2️⃣ Bits, Bytes, and Information

### What is a bit?

* Smallest unit of data
* Can be **0 or 1**

### What is a byte?

* 8 bits
* Example:

```
10101010 = 1 byte
```

📌 **MCQ fact:**

> One bit can represent two states (on/off, true/false).



## 3️⃣ Integer Representation (Unsigned)

### Example:

Unsigned 8-bit integer:

```
00000000 → 0
11111111 → 255
```

Range:

```
0 to (2⁸ − 1)
```



## 4️⃣ Signed Integers — 2’s Complement ⭐⭐⭐⭐

This is **VERY EXAM IMPORTANT**.

### Why 2’s complement?

* Simple arithmetic
* Only one zero
* Efficient hardware



### How to represent a negative number (step by step)

Example: **−10 in 8 bits**

#### Step 1: Write +10 in binary

```
10 = 00001010
```

#### Step 2: Invert bits (1’s complement)

```
11110101
```

#### Step 3: Add 1

```
11110110  ← final answer
```

📌 **MCQ answer:**

> −10 = `11110110`



### Range of signed 8-bit integer

```
−128 to +127
```



## 5️⃣ Bitwise Operations ⭐⭐⭐⭐

These appear **A LOT** in MCQs and labs.

| Operator | Meaning     |    |
| -- | -- | -- |
| `&`      | AND         |    |
| `|`      | OR          |    |
| `^`      | XOR         |    |
| `~`      | NOT         |    |
| `<<`     | Left shift  |    |
| `>>`     | Right shift |    |



### XOR (`^`) Example

```c
2 ^ 3
```

Binary:

```
2 = 10
3 = 11

XOR = 01 = 1
```

📌 **MCQ answer:** `1`



### NOT (`~`) Example

```c
unsigned int a = 10;
~a
```

Binary:

```
10 = 00001010
~10 = 11110101 = -11
```

📌 **MCQ answer:** `-11`



## 6️⃣ Floating Point Numbers ⭐⭐⭐⭐ (BIG QUESTION)

Computers **cannot store decimals exactly**.

### Standard Used:

**IEEE 754**

A float is divided into:

1. **Sign bit**
2. **Exponent**
3. **Mantissa (fraction)**



### Why floating point is inaccurate?

Example:

```c
0.1 + 0.2 ≠ 0.3
```

Because:

* Stored in binary
* Decimal fractions are approximated

📌 **Exam line:**

> Floating-point numbers are often approximations of real numbers.



### Floating Point Overflow

When number is too large:

* Result = **infinity**
* Program continues

📌 **MCQ answer:**

> Overflow produces a special value “infinity”.



## 7️⃣ Integer Overflow (Very Important Difference)

### What happens?

* No error
* Wrong result
* Program continues

📌 **MCQ sentence:**

> Integer overflow produces an incorrect result and execution continues.



## 8️⃣ Byte Order (Endianness) ⭐⭐⭐

### Big Endian

* Most significant byte first

### Little Endian

* Least significant byte first
* Used in **x86 systems**

📌 **Exam line:**

> x86 architecture uses little-endian byte order.



## 9️⃣ Alignment & Word Addressing (Homework Related)

If word size = 4 bytes:

* Valid word address → divisible by 4

Example check:

```c
(ptr & 3) == 0
```



## 10️⃣ sizeof() Operator ⭐⭐⭐

Important rule:

```c
sizeof(x++)
```

* Expression **not evaluated**
* Value unchanged

📌 **MCQ answer:**

> x remains the same



## ✅ WEEK 2 — WHAT YOU MUST REMEMBER

✔ 2’s complement steps
✔ XOR, NOT behavior
✔ Floating-point structure
✔ Overflow differences
✔ Endianness
✔ sizeof() behavior


# 📘 WEEK 3 — **REPRESENTATION OF CODE & ASSEMBLY BASICS**

> This week connects **C code → machine execution**
> ⭐ Heavy MCQs
> ⭐ Foundation for later stack, buffer overflow, linker topics



## 1️⃣ Why Do We Study Assembly?

Because:

* C code **does not run directly**
* CPU executes **machine instructions**
* Assembly is the **human-readable form** of machine code

👉 Understanding assembly helps you:

* Debug programs
* Understand stack & function calls
* Understand buffer overflow attacks



## 2️⃣ Levels of Code Representation

### 1. **C Source Code**

```c
int a = 5;
```

### 2. **Assembly Code**

```asm
movl $5, -4(%ebp)
```

### 3. **Machine Code**

```
10101010 00101010 ...
```

📌 **Exam line:**

> Compilers translate source code into machine code via assembly.



## 3️⃣ CPU Instructions — What They Do ⭐⭐⭐

### `mov`

* Copies data

```asm
mov eax, ebx   ; eax = ebx
```



### `add`

* Adds values

```asm
add eax, 1
```



### `jmp`

* Unconditional jump

```asm
jmp label
```



### `call`

* Calls a function
* Saves return address on stack



### `ret`

* Returns to caller
* Pops return address from stack

📌 **MCQ fact:**

> `call` saves return address, `ret` jumps back.



## 4️⃣ Program Counter (PC / EIP) ⭐⭐⭐

The **Program Counter**:

* Stores address of **next instruction**
* Automatically updated

### Behavior:

* Normal instruction → PC increments
* Jump/branch → PC changes

📌 **MCQ answer:**

> The program counter contains the address of the instruction about to be fetched.



## 5️⃣ Branch vs Jump ⭐⭐⭐

### Branch Instruction:

* Conditional
* Two possible paths

📌 Example:

```asm
je label
```



### Jump Instruction:

* Unconditional
* Always jumps

📌 Example:

```asm
jmp label
```

📌 **MCQ difference:**

* Branch → conditional
* Jump → unconditional



## 6️⃣ Why Code Doesn’t Run on Another CPU ⭐⭐⭐

Example:

* Intel x86 program
* SPARC processor

❌ Won’t run

Why?

* Different **instruction sets**

📌 **MCQ sentence:**

> Programs fail to run because operation codes are different.



## 7️⃣ What the Compiler Loses ⭐⭐⭐

When compiling:

* Comments removed
* Variable names may disappear
* Structure info reduced

📌 **MCQ answer:**

> Machine code does not preserve all source-level information.



## 8️⃣ Optimized Code vs Debugging ⭐⭐⭐

Optimization effects:
✔ Faster
✔ Smaller
❌ Harder to debug

📌 **MCQ correct:**

> Optimized code is harder to debug.



## 9️⃣ Debugger & Breakpoints ⭐⭐⭐

### When program stops at a line:

* **No guarantee** a breakpoint is there
* Could stop due to:

  * Step execution
  * Exception

📌 **MCQ trick:**

> None of the breakpoint statements must be true.



## 🔟 How Debuggers Show Values ⭐⭐⭐

Debugger can show values by:
✔ Hovering mouse
✔ Watch window

❌ `printf()` is not debugger behavior



## ✅ WEEK 3 — WHAT YOU MUST REMEMBER

✔ mov / add / jmp / call / ret
✔ Program Counter role
✔ Branch vs Jump
✔ Compiler loses info
✔ Why binaries aren’t portable
✔ Optimization effects



# 📘 WEEK 4 — **POINTERS, STRUCTS, ARRAYS & ALIGNMENT**

## 1️⃣ What is a Pointer? (Start from zero)

A **pointer** is a variable that **stores the address** of another variable.

Example:

```c
int x = 10;
int *p = &x;
```

* `x` → value = 10
* `&x` → address of x
* `p` → stores address
* `*p` → value at that address (10)

📌 **Exam line:**

> A pointer stores the address of a variable.



## 2️⃣ Pointer Dereferencing

```c
*p = 20;
```

This means:

* Go to the memory location stored in `p`
* Change value to 20

Now:

```c
x == 20
```



## 3️⃣ Pointer Arithmetic ⭐⭐⭐

Pointer arithmetic depends on **data type**.

Example:

```c
int a[10];
int *p = a;
p + 1
```

Moves by:

```
sizeof(int) = 4 bytes
```

📌 **MCQ answer:**

> `a + 2` moves by 8 bytes if int is 4 bytes.



## 4️⃣ Arrays & Pointers Relationship ⭐⭐⭐

Important rule:

```c
a[i] == *(a + i)
```

When an array is passed to a function:

* It becomes a **pointer**

📌 **MCQ sentence:**

> Arrays decay to pointers when passed as arguments.



## 5️⃣ Structs in C

A **struct** groups different data types together.

Example:

```c
struct student {
    char name;
    int id;
};
```



## 6️⃣ Struct Alignment ⭐⭐⭐⭐ (BIG QUESTION)

Processors prefer data to be aligned.

### Why alignment exists:

✔ Faster access
✔ Hardware requirement

### Side effect:

❌ Wasted memory (padding)



### Example:

```c
struct test {
    char a;
    int b;
};
```

Memory layout:

```
a | padding | padding | padding | b b b b
```

Size = **8 bytes**, not 5

📌 **Exam line:**

> Alignment may cause unused space but improves performance.



## 7️⃣ Accessing Struct Members

Using dot:

```c
s.a
```

Using arrow:

```c
p->a
```

📌 **MCQ answer:**

> `a->b` is equivalent to `(*a).b`



## 8️⃣ sizeof() with Structs ⭐⭐⭐

* Includes padding
* Result is **total allocated size**

📌 Example:

```c
sizeof(struct test)
```

Includes alignment bytes.



## 9️⃣ Pointer to Struct

Example:

```c
struct test t;
struct test *p = &t;
```

Access:

```c
p->a
```



## 🔟 Runtime Address Calculation ⭐⭐⭐

To find member address:

* Compiler adds **constant offset**
* Offset known at compile time

📌 **MCQ answer:**

> Address = base address + constant offset.



## ✅ WEEK 4 — WHAT YOU MUST REMEMBER

✔ Pointer meaning
✔ Dereferencing
✔ Pointer arithmetic
✔ Arrays ↔ pointers
✔ Struct alignment & padding
✔ `.` vs `->`



# 📘 WEEK 5 — **FUNCTION CALLS, STACK FRAME & REGISTERS**

> ⭐⭐⭐⭐ **VERY IMPORTANT**
>
> * Big questions
> * MCQs
> * Foundation for buffer overflow, recursion, debugging




## 1️⃣ What Happens When a Function Is Called?

When a function is called:

1. Arguments are passed
2. A **stack frame (activation record)** is created
3. Local variables are stored
4. Return address is saved

📌 **Exam line:**

> A stack frame is created every time a function is invoked.



## 2️⃣ What Is the Stack?

The **stack** is a special area of memory used for:

* Function calls
* Local variables
* Return addresses

### Stack properties:

* **LIFO** (Last In, First Out)
* Automatically managed
* Very fast



## 3️⃣ Stack Frame (Activation Record) ⭐⭐⭐⭐ (BIG QUESTION)

Each function call creates **one stack frame**.

### Stack frame contains:

1. Function parameters
2. Local variables
3. Saved registers
4. Return address

📌 **Exam definition:**

> An activation record stores all information needed to resume execution after a function call.



## 4️⃣ Important Registers (x86) ⭐⭐⭐⭐

### ESP — Stack Pointer

* Points to **top of the stack**
* Changes during push/pop



### EBP — Base Pointer

* Marks **base of current stack frame**
* Used to access local variables



### EIP — Instruction Pointer

* Stores address of next instruction
* Updated automatically

📌 **MCQ gold:**

> EIP points to the instruction to be executed next.



## 5️⃣ Function Call Steps (Simplified)

When `callee()` is called:

1. Arguments pushed
2. Return address pushed
3. Old EBP saved
4. New stack frame created
5. Function executes
6. Return value placed in register
7. Stack frame destroyed
8. Control returns to caller



## 6️⃣ Local Variables Lifetime ⭐⭐⭐

Local variables:

* Exist **only inside function**
* Stored on stack
* Destroyed after function returns

📌 **MCQ sentence:**

> Local variables are allocated on the stack.



## 7️⃣ Recursion & Stack ⭐⭐⭐⭐

Recursive functions:

* Each call creates **new stack frame**
* Same function, different memory

Example:

```c
factorial(4)
```

Creates **4 stack frames**

📌 **MCQ answer:**

> Variable `n` is allocated to many addresses.



## 8️⃣ Activation Record Creation ⭐⭐⭐

Activation record is created:
✔ When program starts
✔ Every time a function is called

❌ Not when variable declared

📌 **MCQ answer:**

> Activation record is created at program start and function invocation.



## 9️⃣ Passing Parameters — Value vs Address ⭐⭐⭐

### Pass by value:

```c
int f(int x)
```

* Copy of value



### Pass by address:

```c
int f(int *x)
```

* Can modify original variable



## 🔟 Common Exam Traps ⭐⭐⭐

### ❌ Returning address of local variable

Why wrong?

* Stack frame destroyed
* Address becomes invalid

📌 **MCQ sentence:**

> Returning address of a local variable is invalid after return.



## ✅ WEEK 5 — WHAT YOU MUST REMEMBER

✔ Stack frame components
✔ ESP, EBP, EIP
✔ Recursion creates multiple frames
✔ Local variables live on stack
✔ Activation record timing



# 📘 WEEK 6 — **BUFFER OVERFLOW: ATTACKS & DEFENSES**

> ⭐⭐⭐⭐⭐ **EXTREMELY IMPORTANT**

* Almost guaranteed **big question**
* MCQs
* Homework + lab based
* Builds directly on **Week 5 (stack frames)**




## 1️⃣ What Is a Buffer?

A **buffer** is just:

> A fixed-size block of memory used to store data

Example:

```c
char buf[8];
```

This buffer can store **only 8 characters**.



## 2️⃣ What Is Buffer Overflow? ⭐⭐⭐⭐

A **buffer overflow** happens when:

> We write **more data than the buffer can hold**

Example:

```c
char buf[8];
gets(buf);   // dangerous
```

If input is longer than 8 characters → **overflow**.



## 3️⃣ Why Buffer Overflow Is Dangerous ⭐⭐⭐⭐

Because **buffers are on the stack**.

And the stack also stores:

* Local variables
* Saved EBP
* **Return address**

So overflow can overwrite:
➡️ **return address**

This is the key idea.

📌 **Exam sentence:**

> A buffer overflow may overwrite the return address stored on the stack.



## 4️⃣ Stack Layout (Very Important)

Inside a function stack frame:

```
| Return Address |
| Saved EBP      |
| Local Variables|
| Buffer (char[])|
```

If buffer is overflowed:

* Extra data moves **upwards**
* Eventually reaches **return address**



## 5️⃣ Buffer Overflow Attack (Concept) ⭐⭐⭐⭐

### Goal of attacker:

> Change the return address so program jumps to attacker’s code

Steps:

1. Input very long string
2. Overwrite return address
3. Replace it with address of malicious code
4. When function returns → control hijacked

📌 **Exam definition:**

> A buffer overflow attack hijacks program control by overwriting the return address.



## 6️⃣ Why C Is Vulnerable ⭐⭐⭐

C does **not**:

* Check array bounds
* Protect memory automatically

Functions like:

* `gets()`
* `scanf("%s", …)`
* `strcpy()`

are **unsafe**.



## 7️⃣ Example of Vulnerable Code

```c
void foo() {
    char buf[8];
    gets(buf);
}
```

This code:

* Compiles fine
* Runs fine
* **Is unsafe**



## 8️⃣ How to Avoid Buffer Overflow ⭐⭐⭐⭐ (BIG QUESTION)

There are **software + hardware protections**.



### 1️⃣ Safe Programming (Software)

* Use `fgets()` instead of `gets()`
* Check array bounds
* Avoid unsafe library functions



### 2️⃣ Stack Canaries ⭐⭐⭐⭐

A **canary** is:

> A small value placed before return address

Before returning:

* Program checks canary
* If changed → program aborts

📌 **Exam sentence:**

> Stack canaries detect buffer overflow by checking integrity before function return.



### 3️⃣ DEP (Data Execution Protection) ⭐⭐⭐

DEP means:

> Stack memory is **non-executable**

Even if attacker injects code:

* CPU refuses to execute it



### 4️⃣ ASLR (Randomized Stack Offsets) ⭐⭐⭐

ASLR:

* Randomizes memory addresses
* Makes guessing return address difficult

📌 **Exam line:**

> Randomized stack offsets reduce predictability of memory layout.



## 9️⃣ Why Protections Are Not Perfect ⭐⭐⭐

Attackers may:

* Use **return-to-libc**
* Jump to existing executable code

So security is **defense in depth**, not one trick.



## 🔟 Exam-Ready 10-Mark Answer Structure

If question is:

> “Explain buffer overflow attack and prevention”

Write:

1. Definition of buffer overflow
2. Stack frame explanation
3. How return address is overwritten
4. Attack concept
5. Protection mechanisms:

   * Safe coding
   * Stack canary
   * DEP
   * ASLR
6. Short conclusion



## ✅ WEEK 6 — WHAT YOU MUST REMEMBER

✔ What a buffer overflow is
✔ Why return address is key
✔ Stack layout
✔ Attack idea
✔ Protection methods



# 📘 WEEK 7 — **MEMORY ALLOCATION: STACK vs HEAP**

> ⭐⭐⭐⭐ **EXAM-IMPORTANT**

* MCQs
* Big questions
* Homework + labs
* Foundation for malloc, fragmentation, GC




## 1️⃣ Why Do We Need Different Memory Areas?

Programs need memory for:

* Local variables
* Global data
* Dynamic data (unknown size at compile time)

So memory is divided into **regions**:

* Stack
* Heap
* Global / static area



## 2️⃣ Stack Memory (Quick Recap)

The **stack** is used for:

* Function calls
* Local variables
* Return addresses

### Stack characteristics:

✔ Automatic allocation
✔ Very fast
✔ Fixed size
❌ Limited
❌ Cannot grow dynamically



## 3️⃣ Heap Memory ⭐⭐⭐⭐

The **heap** is used for:

> Dynamic memory allocation at runtime

Example:

```c
int *p = malloc(sizeof(int));
```

### Heap characteristics:

✔ Large
✔ Flexible
✔ Manual control

❌ Slower than stack
❌ Programmer must free memory



## 4️⃣ Stack vs Heap (EXAM TABLE)

| Feature    | Stack          | Heap        |
| - | -- | -- |
| Allocation | Automatic      | Manual      |
| Speed      | Fast           | Slower      |
| Lifetime   | Function scope | Until freed |
| Size       | Limited        | Large       |
| Managed by | Compiler       | Programmer  |

📌 **MCQ favorite**.



## 5️⃣ Static & Dynamic Allocation ⭐⭐⭐

### Static allocation:

* Size known at compile time
* Location fixed

Example:

```c
int a[10];
```



### Dynamic allocation:

* Size decided at runtime

Example:

```c
malloc()
```



## 6️⃣ Fragmentation ⭐⭐⭐⭐ (BIG QUESTION)

Fragmentation = **wasted memory**

### 1️⃣ Internal Fragmentation

* Wasted space **inside allocated block**
* Happens due to alignment or fixed-size blocks



### 2️⃣ External Fragmentation

* Free memory exists
* But split into small holes

📌 **Exam definition:**

> External fragmentation occurs when free memory is divided into non-contiguous blocks.



## 7️⃣ Heap Data Structures ⭐⭐⭐

To manage heap, OS uses:

* **Doubly linked lists**
* **Allocation trees**

Purpose:

* Track free and used blocks
* Support fast allocation



## 8️⃣ Allocation Algorithms ⭐⭐⭐⭐

### First Fit

* First hole large enough

### Best Fit

* Smallest hole that fits

### Worst Fit

* Largest hole

📌 **MCQ fact:**

> Different algorithms trade speed vs fragmentation.



## 9️⃣ Why Memory Allocation Is Hard ⭐⭐⭐

Because:

* Requests come in unpredictable order
* Freeing happens anytime
* Fragmentation increases



## 🔟 Exam-Ready Big Answer Outline

If asked:

> “Compare stack and heap memory”

Write:

1. Definition of stack
2. Definition of heap
3. Table comparison
4. Use cases
5. Conclusion



## ✅ WEEK 7 — WHAT YOU MUST REMEMBER

✔ Stack vs heap differences
✔ Static vs dynamic allocation
✔ Internal vs external fragmentation
✔ Allocation algorithms
✔ Heap data structures



# 📘 WEEK 8 — **`malloc` LAB & HEAP IMPLEMENTATION**

> ⭐⭐⭐⭐ **EXAM-CRITICAL**

* Big questions
* Lab-based theory
* MCQs
* Required for GC, fragmentation, performance





## 1️⃣ Why Do We Need `malloc`?

In real programs:

* We don’t know memory size in advance
* Arrays may grow or shrink
* Data structures are dynamic (linked list, tree, graph)

So C provides **dynamic memory allocation**.



## 2️⃣ What Is `malloc()`?

```c
void* malloc(size_t size);
```

What it does:

* Requests `size` bytes from **heap**
* Returns **starting address**
* Memory is **uninitialized**

Example:

```c
int *p = malloc(4);
```

📌 **Exam sentence:**

> `malloc()` allocates memory on the heap but does not initialize it.



## 3️⃣ What Is `calloc()`? ⭐⭐⭐

```c
void* calloc(size_t n, size_t size);
```

Difference from malloc:

* Allocates memory
* **Initializes all bytes to 0**

Example:

```c
int *p = calloc(10, sizeof(int));
```

📌 **MCQ gold:**

> `calloc()` sets the contents of allocated memory to zero.



## 4️⃣ What Is `free()`?

```c
free(ptr);
```

What it does:

* Returns memory to heap
* Makes pointer **dangling**

Important rule:
❌ Never use pointer after free



## 5️⃣ Dangling Pointers ⭐⭐⭐

Example:

```c
int *p = malloc(4);
free(p);
*p = 10;   // WRONG
```

Why wrong?

* Memory no longer belongs to program
* Causes undefined behavior

📌 **Exam sentence:**

> A dangling pointer points to freed memory.



## 6️⃣ Heap Management Internals ⭐⭐⭐⭐ (BIG QUESTION)

Behind the scenes, `malloc()` uses **data structures**.

### Common structures:

* **Circular doubly linked list**
* **Free list**
* **Allocation tree**

Purpose:

* Track free blocks
* Track allocated blocks
* Merge adjacent free blocks



## 7️⃣ Block Structure in Heap

Each block has:

* Size
* Status (free / allocated)
* Pointers to next / previous block

```
| metadata | user data |
```



## 8️⃣ Coalescing Free Blocks ⭐⭐⭐

When `free()` is called:

* Adjacent free blocks are merged
* Reduces **external fragmentation**

📌 **Exam line:**

> Coalescing combines adjacent free blocks to reduce fragmentation.



## 9️⃣ Internal vs External Fragmentation (Again, but deeper)

### Internal fragmentation:

* Allocated block larger than needed
* Due to alignment

### External fragmentation:

* Enough free memory exists
* But not contiguous

This is why allocation strategy matters.



## 🔟 Allocation Algorithms (Lab-Relevant)

### First Fit

* Faster
* More fragmentation

### Best Fit

* Less wasted space
* Slower search

### Worst Fit

* Leaves large holes
* Rarely used

📌 **MCQ answer:**

> Best-fit minimizes wasted space but increases overhead.



## 11️⃣ Common Memory Bugs ⭐⭐⭐⭐

You MUST recognize these.

### 1️⃣ Memory Leak

* Forgetting to call `free()`

📌 Definition:

> Memory leak is failure to free allocated memory.



### 2️⃣ Double Free

```c
free(p);
free(p);   // WRONG
```



### 3️⃣ Use After Free

Using memory after it’s freed.



## 12️⃣ Exam-Ready Big Question Structure

If question is:

> “Explain heap allocation and `malloc` implementation”

Write:

1. Purpose of heap
2. `malloc`, `calloc`, `free`
3. Heap metadata
4. Allocation algorithms
5. Fragmentation
6. Memory bugs



## ✅ WEEK 8 — WHAT YOU MUST REMEMBER

✔ `malloc` vs `calloc`
✔ Heap metadata
✔ Free list
✔ Fragmentation
✔ Memory leaks & dangling pointers



# 📘 WEEK 9 — **GARBAGE COLLECTION & PERFORMANCE MEASUREMENT**

> ⭐⭐⭐⭐ **VERY IMPORTANT**

* Big questions
* MCQs
* Homework-based
* Directly connected to malloc, heap, optimization



## PART A — **GARBAGE COLLECTION (GC)**



## 1️⃣ Why Garbage Collection Is Needed

In **C**:

* Programmer must use `malloc()` and `free()`
* Easy to forget `free()`
* Leads to **memory leaks**

Other languages (Java, Python) solve this using **Garbage Collection**.

📌 **Simple definition:**

> Garbage collection is automatic memory management.



## 2️⃣ What Is Garbage?

Memory is **garbage** if:

* It is allocated
* But **no pointer can reach it**

Example:

```c
p = malloc(100);
p = NULL;
```

Now:

* Memory exists
* But unreachable → **garbage**



## 3️⃣ What Does a Garbage Collector Do? ⭐⭐⭐⭐

A garbage collector:

> Automatically frees memory blocks that cannot be reached by dereferencing pointers.

📌 **MCQ line:**

> A garbage collector frees unreachable memory blocks.



## 4️⃣ Root Set (VERY IMPORTANT) ⭐⭐⭐

GC starts from **roots**:

* CPU registers
* Stack
* Global variables

Anything reachable from these is **alive**.

📌 **Exam sentence:**

> Garbage collection begins from a root set of reachable pointers.



## 5️⃣ Mark-and-Sweep Algorithm ⭐⭐⭐⭐ (BIG QUESTION)

This is the **most important GC algorithm**.

### Step 1: Mark

* Start from roots
* Mark all reachable blocks

### Step 2: Sweep

* Scan heap
* Free all **unmarked** blocks

📌 **Exam definition:**

> Mark-and-sweep frees memory by marking reachable objects and reclaiming unmarked ones.



## 6️⃣ Reference Counting ⭐⭐⭐

Each block stores:

* Number of pointers pointing to it

When count = 0:

* Memory freed

### Problem:

❌ Cannot handle circular references

📌 **MCQ answer:**

> Reference counting counts how many pointers point to a block.



## 7️⃣ Conservative Garbage Collection ⭐⭐⭐

Called **conservative** because:

* Treats anything that *looks like a pointer* as a pointer
* Safer, but may not free everything

📌 **MCQ line:**

> Conservative GC treats everything that looks like a pointer as a pointer.



## 8️⃣ Copying Garbage Collection ⭐⭐⭐

How it works:

* Divide heap into two halves
* Copy live objects
* Free entire old space

### Advantages:

✔ Fast allocation
✔ No fragmentation

📌 **Exam line:**

> Copying GC improves heap utilization and reduces fragmentation.



## 9️⃣ Why C Cannot Easily Support GC ⭐⭐⭐

Because:

1. Pointers can be uninitialized
2. Type casting hides pointer types

📌 **MCQ answer:**

> Type casting makes it hard to identify pointers.





## PART B — **PERFORMANCE MEASUREMENT**



## 🔟 Why Programs Are Slow

Most programs:

* Spend time waiting for memory
* Not CPU computation

This leads to performance analysis.



## 11️⃣ What Is a Hot Spot? ⭐⭐⭐⭐

A **hot spot**:

> A small part of code where most execution time is spent

📌 **80/20 rule:**

> 80% of time spent in 20% of code

📌 **MCQ line:**

> Optimization should focus on hot spots.



## 12️⃣ Ways to Measure Performance ⭐⭐⭐

1. Stopwatch (wall time)
2. Statistical sampling
3. System monitors

📌 **MCQ answer:**

> All are valid performance observation methods.



## 13️⃣ Wall Time vs CPU Time ⭐⭐⭐

### Wall Time:

* Total elapsed time
* Includes waiting

### CPU Time:

* Time CPU spends executing instructions

📌 **MCQ sentence:**

> Wall time measures total execution duration.



## 14️⃣ TSC (Time Stamp Counter) ⭐⭐⭐

* Special register in x86
* Counts CPU cycles

📌 **MCQ answer:**

> TSC is a timer mechanism in x86 platforms.



## 15️⃣ Amdahl’s Law ⭐⭐⭐⭐ (BIG QUESTION)

Statement:

> Speedup is limited by the part of program that cannot be optimized.

Meaning:

* Optimizing small part gives small benefit

📌 **Exam sentence:**

> Successive optimizations give diminishing returns.



## 16️⃣ Profiling Tools ⭐⭐⭐

Profiling helps:

* Identify hot spots
* Measure function time

Example:

* `gprof`

📌 **MCQ fact:**

> Profiling estimates where time is spent.



## ✅ WEEK 9 — WHAT YOU MUST REMEMBER

✔ What garbage is
✔ Mark-and-sweep
✔ Reference counting
✔ Root set
✔ Hot spots
✔ Wall time vs CPU time
✔ Amdahl’s Law



# 📘 WEEK 10 — **PROGRAM OPTIMIZATION**

> ⭐⭐⭐⭐ **VERY EXAM-IMPORTANT**

* Big questions
* MCQs
* Direct link to Week 9 (profiling, Amdahl)
* Homework-based



## 1️⃣ What Is Program Optimization?

**Program optimization** means:

> Improving program performance (speed, memory usage) without changing correctness.

Important:
❌ Not making code shorter
❌ Not making code unreadable



## 2️⃣ Golden Rule of Optimization ⭐⭐⭐⭐

📌 **EXAM LINE (very important):**

> Optimize **after** the program is written and debugged.

Why?

* Optimizing wrong code is useless
* Debugging optimized code is harder



## 3️⃣ Where Should We Optimize? (Hot Spots)

From Week 9:

* Most time spent in **small portion of code**

So:

* Optimize **hot spots**, not entire program

📌 **MCQ answer:**

> Find hot spots first.



## 4️⃣ Common Optimization Techniques ⭐⭐⭐⭐

### 1️⃣ Reduce Function Calls

Function calls are expensive.

Example:

```c
for(i=0;i<strlen(s);i++)
```

Better:

```c
len = strlen(s);
for(i=0;i<len;i++)
```

📌 **MCQ answer:**

> Reducing procedure calls improves performance.



### 2️⃣ Use Better Algorithms ⭐⭐⭐

Example:

* O(n²) → O(n log n)

📌 **Exam line:**

> Algorithm choice has biggest impact on performance.



### 3️⃣ Reduce Memory Access ⭐⭐⭐

* Memory is slower than CPU
* Use registers
* Cache-friendly access



### 4️⃣ Increase Parallelism ⭐⭐⭐

* Use threads
* Use pipelines

📌 **MCQ fact:**

> Parallelism improves performance if supported by hardware.



## 5️⃣ What Is NOT Optimization? ⭐⭐⭐

Example:

* Memory aliasing ❌

📌 **MCQ answer:**

> Memory aliasing is not an optimization technique.



## 6️⃣ Compiler Optimization ⭐⭐⭐

Compilers can:

* Inline functions
* Remove dead code
* Reorder instructions

But:
❌ Compiler alone is not enough

📌 **Exam line:**

> Understanding CPU architecture is necessary for optimization.



## 7️⃣ Why Assembly Knowledge Helps ⭐⭐⭐

Because:

* C hides hardware details
* Assembly shows actual instructions
* Helps identify inefficiencies

📌 **MCQ trap:**

> Everything cannot be done purely at C level.



## 8️⃣ Example Optimization Question (Very Likely)

Code:

```c
void lower1(char *s) {
    int i;
    for (i = 0; i < strlen(s); i++)
        if (s[i] >= 'a' && s[i] <= 'z')
            s[i] -= ('a' - 'A');
}
```

Problem:

* `strlen(s)` called every loop

Solution:

* Store length in variable

📌 **MCQ correct:**

> Reduce procedure calls.



## 9️⃣ Profiling & Optimization Order ⭐⭐⭐

Correct order:

1. Write correct code
2. Profile
3. Optimize hot spots
4. Re-test correctness

📌 **Exam sentence:**

> Optimization should follow profiling.



## 🔟 Big Question Answer Structure (10 Marks)

If asked:

> “Explain program optimization techniques”

Write:

1. Definition
2. Golden rule
3. Hot spots
4. Techniques (algorithm, calls, memory)
5. Compiler role
6. Conclusion



## ✅ WEEK 10 — WHAT YOU MUST REMEMBER

✔ Optimize after correctness
✔ Hot spots first
✔ Reduce function calls
✔ Algorithm matters
✔ Compiler ≠ magic



# 📘 WEEK 11 — **MEMORY HIERARCHY & LOCALITY**

> ⭐⭐⭐⭐ **EXAM-IMPORTANT**

* MCQs
* Big questions
* Foundation for cache (Week 12 & 13)



## 1️⃣ Why Do We Need a Memory Hierarchy?

Different memory types have different properties:

| Memory    | Speed     | Cost           | Size       |
|  |  | -- | - |
| Registers | Fastest   | Very expensive | Very small |
| Cache     | Very fast | Expensive      | Small      |
| RAM       | Medium    | Moderate       | Large      |
| Disk      | Slow      | Cheap          | Huge       |

💡 **Problem:**
Fast memory is expensive, slow memory is cheap.

💡 **Solution:**
👉 **Memory hierarchy**



## 2️⃣ What Is a Memory Hierarchy? ⭐⭐⭐⭐

**Definition (exam-ready):**

> A memory hierarchy is an organization of memory levels that exploits speed, cost, and size differences to provide fast access at low cost.



## 3️⃣ Levels of Memory Hierarchy (Top → Bottom)

```
CPU Registers
↓
Cache
↓
Main Memory (RAM)
↓
Secondary Storage (Disk)
```

📌 **MCQ fact:**

> CPU registers <-> cache transfers smallest data chunks.



## 4️⃣ Who Manages Data Movement? ⭐⭐⭐

| Transfer          | Managed by       |
| -- | - |
| Registers ↔ Cache | Hardware         |
| Cache ↔ RAM       | Hardware         |
| RAM ↔ Disk        | Operating System |

📌 **MCQ answer:**

> OS manages memory–disk transfers.



## 5️⃣ Locality of Reference ⭐⭐⭐⭐ (BIG QUESTION)

Programs do **not** access memory randomly.

They show **locality**.



### 1️⃣ Temporal Locality

> If data is accessed once, it will be accessed again soon.

Example:

* Loop counters
* Variables in loops



### 2️⃣ Spatial Locality

> If one memory location is accessed, nearby locations will be accessed soon.

Example:

* Arrays
* Sequential code

📌 **Exam sentence:**

> Locality of reference is a property of typical programs.



## 6️⃣ Why Locality Makes Cache Work ⭐⭐⭐⭐

Cache:

* Stores recently used data
* Stores nearby data

Thanks to locality:

* High cache hit rate
* Faster execution



## 7️⃣ Why Memory Hierarchy Will Always Exist ⭐⭐⭐

Technology improves:

* CPU gets faster
* Memory gets bigger

But:

* Speed gap remains

📌 **MCQ answer:**

> The need for memory hierarchies will never disappear.



## 8️⃣ Chunk Size Transfer ⭐⭐⭐

* Registers ↔ Cache → **smallest**
* RAM ↔ Disk → **largest**

📌 **MCQ fact:**

> Disk transfers large blocks of data.



## 9️⃣ Memory Access Cost ⭐⭐⭐

* Register access → fastest
* Disk access → slowest

So:

> Minimize disk access



## 🔟 Big Question Structure (10 Marks)

If asked:

> “Explain memory hierarchy and locality”

Write:

1. Memory speed problem
2. Hierarchy levels
3. Who manages transfers
4. Temporal locality
5. Spatial locality
6. Conclusion



## ✅ WEEK 11 — WHAT YOU MUST REMEMBER

✔ Memory hierarchy levels
✔ Hardware vs OS responsibility
✔ Temporal locality
✔ Spatial locality
✔ Why cache works


# 📘 WEEK 12 — **CACHE ORGANIZATION & CACHE MISSES**

> ⭐⭐⭐⭐ **VERY IMPORTANT**

* MCQs
* Big questions
* Homework-based (cache miss, calculations)
* Builds on **Week 11 (memory hierarchy & locality)**



## 1️⃣ What Is Cache? (Simple Meaning)

**Cache** is:

> A small, very fast memory between CPU and RAM

Purpose:

* Reduce average memory access time
* Exploit **locality of reference**

📌 **Exam definition:**

> Cache stores frequently used data to reduce memory access latency.



## 2️⃣ Why Cache Is Needed

CPU is **much faster** than RAM.

Without cache:

* CPU waits for memory
* Performance drops badly

With cache:

* Most accesses are served quickly



## 3️⃣ Cache Line ⭐⭐⭐⭐ (VERY IMPORTANT)

Cache does **not** store single bytes.

It stores **blocks**, called **cache lines**.

Example:

* Cache line size = 32 bytes
* When CPU needs 1 byte → **entire 32 bytes loaded**

📌 **MCQ line:**

> Data is transferred between cache and memory in blocks (cache lines).



## 4️⃣ Cache Hit & Cache Miss ⭐⭐⭐⭐

### Cache Hit

* Data found in cache
* Fast access

### Cache Miss

* Data not in cache
* Must fetch from RAM

📌 **Exam sentence:**

> Cache hit occurs when requested data is found in cache.



## 5️⃣ Types of Cache Misses ⭐⭐⭐⭐ (BIG QUESTION)

### 1️⃣ Compulsory Miss

* First time access
* Cache empty

📌 Also called **cold miss**



### 2️⃣ Capacity Miss

* Cache too small
* Cannot hold all needed data



### 3️⃣ Conflict Miss

* Multiple data blocks map to same cache location

📌 **MCQ favorite**



## 6️⃣ Cache Mapping Techniques ⭐⭐⭐⭐

### 1️⃣ Direct-Mapped Cache

* Each memory block maps to **one cache line**
  ✔ Simple
  ❌ Many conflict misses



### 2️⃣ Fully Associative Cache

* Block can go anywhere
  ✔ Fewest conflict misses
  ❌ Expensive, slow

📌 **MCQ answer:**

> Fully associative cache has least conflict misses.



### 3️⃣ Set-Associative Cache

* Combination of both
* Most common in real systems



## 7️⃣ Cache Replacement Policy ⭐⭐⭐⭐

When cache is full, which line to replace?

### LRU (Least Recently Used)

* Replace data not used recently

📌 **Exam sentence:**

> LRU is effective because programs exhibit locality.



## 8️⃣ Cache Hit Ratio ⭐⭐⭐

Hit ratio:

```
hits / total accesses
```

Higher hit ratio → better performance



## 9️⃣ Average Memory Access Time ⭐⭐⭐⭐

Formula:

```
AMAT = Hit time + Miss rate × Miss penalty
```

Example (from MCQ):

* Hit = 3 ns
* Miss = 30 ns
* Hit ratio = 80%

Average = **8.4 ns**

📌 **MCQ gold**



## 🔟 Cache Size & Miss Behavior ⭐⭐⭐

* Larger cache → fewer capacity misses
* Fully associative → fewer conflict misses
* But higher cost



## 11️⃣ Loop & Cache Behavior ⭐⭐⭐

Sequential access:
✔ Good spatial locality
✔ High hit rate

Random access:
❌ Poor locality
❌ Many misses



## 🔟 Big Question Structure (10 Marks)

If asked:

> “Explain cache organization and cache misses”

Write:

1. Cache definition
2. Cache line
3. Hit vs miss
4. Types of misses
5. Mapping techniques
6. Replacement policy
7. Conclusion



## ✅ WEEK 12 — WHAT YOU MUST REMEMBER

✔ Cache line concept
✔ Hit vs miss
✔ Compulsory / capacity / conflict miss
✔ Direct / associative / set-associative
✔ LRU policy
✔ AMAT formula



# 📘 WEEK 13 — **CACHE MISS RATE & CACHE-AWARE PROGRAMMING**

> ⭐⭐⭐⭐⭐ **VERY IMPORTANT**

* Big questions
* MCQs
* Homework-based
* Code-based explanations



## 1️⃣ What Is Cache-Aware Programming?

Cache-aware programming means:

> Writing code that works **with the cache**, not against it.

Goal:

* Reduce cache misses
* Improve performance



## 2️⃣ Row-Major vs Column-Major Order ⭐⭐⭐⭐

In C:

* Arrays are stored in **row-major order**

### Example:

```c
int a[3][3];
```

Memory layout:

```
a[0][0] a[0][1] a[0][2]
a[1][0] a[1][1] a[1][2]
a[2][0] a[2][1] a[2][2]
```



### Good Access (Row-wise)

```c
for(i)
  for(j)
    use a[i][j];
```

✔ Good spatial locality
✔ Fewer cache misses



### Bad Access (Column-wise)

```c
for(j)
  for(i)
    use a[i][j];
```

❌ Poor locality
❌ Many cache misses

📌 **MCQ answer:**

> Row-major access results in fewer cache misses in C.



## 3️⃣ Loop Tiling (Blocking) ⭐⭐⭐⭐ (BIG QUESTION)

Loop tiling means:

> Break loops into **small blocks** that fit in cache



### Example (Concept)

Without tiling:

```c
for(i)
  for(j)
    use a[i][j];
```

With tiling:

```c
for(ii)
  for(jj)
    for(i)
      for(j)
        use a[i][j];
```

✔ Improves temporal locality
✔ Reduces cache misses

📌 **Exam line:**

> Loop tiling improves cache utilization by increasing locality.



## 4️⃣ Loop Fission ⭐⭐⭐

Loop fission:

> Split one loop into multiple loops

Why?

* Reduce cache pollution
* Improve locality



## 5️⃣ Cache Collisions ⭐⭐⭐

Occurs when:

* Multiple memory blocks map to same cache line

More common in:

* Direct-mapped cache



## 6️⃣ Cache Miss Rate Calculation ⭐⭐⭐⭐

Miss rate:

```
misses / total accesses
```

Exam questions may ask:

* Given cache size
* Given array size
* Calculate fetched bytes

📌 **Key idea:**

> Cache loads data in blocks, not per element.



## 7️⃣ Example Concept Question

Code:

```c
int a[100];
for(i=0;i<17;i++)
  sum += a[i];
```

If cache line = 32 bytes:

* 8 integers per line
* Access 17 elements
  → at most **96 bytes** fetched

📌 **MCQ answer:**

> At most 96 bytes fetched.



## 8️⃣ Cache-Aware Optimization Summary ⭐⭐⭐

| Technique        | Effect          |
| - |  |
| Row-major access | Fewer misses    |
| Loop tiling      | Better locality |
| Loop fission     | Less pollution  |
| Avoid collisions | Higher hit rate |



## 9️⃣ Big Question Structure (10 Marks)

If asked:

> “Explain cache-aware programming”

Write:

1. Definition
2. Row vs column access
3. Loop tiling
4. Cache collisions
5. Example
6. Conclusion



## ✅ WEEK 13 — WHAT YOU MUST REMEMBER

✔ Row-major vs column-major
✔ Loop tiling
✔ Loop fission
✔ Cache collisions
✔ Miss rate calculation



# 📘 WEEK 14 — **LINKER, LOADER & OBJECT FILES**

> ⭐⭐⭐⭐⭐ **EXTREMELY IMPORTANT**

* Guaranteed **big questions**
* MCQs
* Homework + lab based
* Very conceptual (easy marks if clear)


## 1️⃣ Why Do We Need a Linker?

When you write a C program:

```c
printf("Hello");
```

Question:
👉 Where is `printf()` defined?

Answer:

* Not in your file
* It’s inside a **library**

So we need a tool to:

* Combine your code
* Combine library code

That tool is the **linker**.



## 2️⃣ What Is an Object File?

After compilation & assembly:

* You get a **relocatable object file** (`.o`)

It contains:

* Machine code
* Symbol table
* Relocation information

📌 **Exam line:**

> An object file contains code, symbols, and relocation information.



## 3️⃣ Sections in an Object File ⭐⭐⭐⭐

Very exam-important.

### Common sections:

| Section     | Purpose                               |
| -- | - |
| `.text`     | Program instructions                  |
| `.data`     | Initialized global/static variables   |
| `.bss`      | Uninitialized global/static variables |
| `.symtab`   | Symbol table                          |
| `.rel.text` | Relocation info for text              |
| `.rel.data` | Relocation info for data              |

📌 **MCQ favorite:**

> Uninitialized global variables go to `.bss`.



## 4️⃣ What Is a Symbol? ⭐⭐⭐

A **symbol** is:

> A name representing a variable or function

Example:

```c
int x;
void f();
```

Symbols:

* `x`
* `f`



## 5️⃣ Strong vs Weak Symbols ⭐⭐⭐⭐ (BIG QUESTION)

### Strong symbols:

* Functions
* Initialized global variables

### Weak symbols:

* Uninitialized global variables

Rule:

> **Strong symbol overrides weak symbol**

📌 **Exam sentence:**

> If both strong and weak symbols exist, the strong symbol is chosen.



## 6️⃣ Symbol Resolution ⭐⭐⭐⭐

During linking:

* The linker matches symbol references
* With symbol definitions

Example:

```c
extern int x;
```

Linker finds:

```c
int x = 10;
```

📌 **Exam line:**

> Symbol resolution matches symbol references to definitions.



## 7️⃣ Relocation ⭐⭐⭐⭐

Relocation means:

> Adjusting addresses when code is placed in memory

Why?

* Compiler doesn’t know final addresses
* Linker fixes them

📌 **Exam definition:**

> Relocation modifies code and data addresses after linking.



## 8️⃣ Static Linking Process ⭐⭐⭐⭐ (BIG QUESTION)

Static linking:

* Library code copied into executable

Steps:

1. Compile source → `.o`
2. Combine object files
3. Resolve symbols
4. Perform relocation
5. Generate executable

✔ No external dependency
❌ Larger executable



## 9️⃣ What Is a Loader? ⭐⭐⭐⭐

The **loader** is part of the OS.

It:

* Loads executable into memory
* Sets up stack & heap
* Starts execution

📌 **Exam line:**

> Loader maps the executable file from disk to memory.



## 🔟 What the Loader Does NOT Do

Loader does **NOT**:
❌ Compile code
❌ Resolve symbols

That’s linker’s job.

📌 **MCQ trap avoided**.



## 11️⃣ Executable File Formats ⭐⭐⭐

Common formats:

* **ELF** (Linux)
* **PE / COFF** (Windows)
* **a.out** (old Unix)

📌 **MCQ answer:**

> All are executable object file formats.



## 12️⃣ PE / COFF (Homework Based)

Windows uses:

* **PE (Portable Executable)**
* Based on **COFF**

Used for:

* `.exe`
* `.dll`



## 13️⃣ BIG QUESTION STRUCTURE (10 Marks)

If asked:

> “Explain linking and loading process”

Write:

1. What is object file
2. Symbol & symbol table
3. Symbol resolution
4. Relocation
5. Static linking
6. Loader role
7. Conclusion



## ✅ WEEK 14 — WHAT YOU MUST REMEMBER

✔ Object files & sections
✔ `.text`, `.data`, `.bss`
✔ Strong vs weak symbols
✔ Symbol resolution
✔ Relocation
✔ Linker vs loader
✔ PE / ELF formats



# 📘 WEEK 15 — **EXCEPTIONS, TRAPS, PROCESSES & THREADS**

> ⭐⭐⭐⭐⭐ **VERY IMPORTANT**

* Big questions
* MCQs (many!)
* Directly from **SLP_SUGGESTION.docx**
* Homework-based (Exception + Thread lab)




## 1️⃣ What Is an Exception?

An **exception** is:

> An event that disrupts the normal execution of a program.

Examples:

* Divide by zero
* Page fault
* System call

📌 **Exam definition:**

> An exception is a control transfer to the operating system triggered by an unusual event.



## 2️⃣ Types of Exceptions in x86 ⭐⭐⭐⭐ (BIG QUESTION)

In **IA32 / x86**, there are **four types**:

1️⃣ **Interrupt**

* Generated by hardware
* Example: keyboard, timer

2️⃣ **Trap**

* Intentional
* Used for **system calls**

3️⃣ **Fault**

* Correctable error
* Example: page fault

4️⃣ **Abort**

* Serious error
* Program cannot continue

📌 **MCQ answer:**

> x86 exceptions include interrupt, trap, fault, and abort.



## 3️⃣ Trap ⭐⭐⭐⭐ (VERY IMPORTANT)

A **trap**:

* Is a kind of exception
* Used to **implement system calls**
* Returns control to **next instruction**

📌 **Exam sentence:**

> Trap is used to implement system calls.

❌ Trap is **NOT** used for hard disk interrupt (that’s interrupt).



## 4️⃣ Exception Handler ⭐⭐⭐

An **exception handler**:

* Runs when exception occurs
* Executes in **kernel mode**
* May or may not return

📌 **MCQ line:**

> An exception handler may return or may not return.



## 5️⃣ System Call ⭐⭐⭐⭐

A **system call**:

> A controlled way for user programs to request OS services.

Examples:

* `read()`
* `write()`
* `malloc()`

Implemented using:
➡️ **Trap**



## 6️⃣ Demand Paging & Fault ⭐⭐⭐

When a page is not in memory:

* Page fault occurs
* OS loads page
* Program continues

📌 **MCQ answer:**

> Demand paging uses fault.



## 7️⃣ What Is a Process? ⭐⭐⭐⭐

A **process** is:

> A running program with its own memory and resources.

Provides illusion of:

* Exclusive CPU
* Exclusive memory

📌 **Exam sentence:**

> A process is a running program.



## 8️⃣ Process vs Thread ⭐⭐⭐⭐ (BIG QUESTION)

### Process:

* Unit of **resource ownership**
* Has its own address space

### Thread:

* Unit of **execution**
* Shares process memory

📌 **MCQ answer:**

> Thread is the unit of scheduling.



## 9️⃣ Priority Inversion ⭐⭐⭐

Occurs when:

* High-priority thread waits
* Low-priority thread holds resource

📌 **Exam line:**

> Priority inversion occurs when a high-priority thread waits on a lower-priority thread.


## 🔟 Multitasking & Exceptions ⭐⭐⭐

Multitasking needs:

* Timer interrupts
* Context switching

Exceptions make:

* Process switching possible
* Protection possible


## 11️⃣ Thread Programming (Homework Based) ⭐⭐⭐⭐

Problems in multithreaded code:

* Race conditions
* Shared data conflicts

Why?

* Threads run concurrently

Solution:

* Synchronization
* Locks / mutex



## 12️⃣ BIG QUESTION STRUCTURE (10 Marks)

If asked:

> “Explain exceptions and their types”

Write:

1. Definition of exception
2. Four types (interrupt, trap, fault, abort)
3. Trap & system call
4. Exception handler
5. Example


## ✅ WEEK 15 — WHAT YOU MUST REMEMBER

✔ Exception definition
✔ x86 exception types
✔ Trap & system calls
✔ Fault & demand paging
✔ Process vs thread
✔ Priority inversion

### Now thats all I had, you can check the MCQ and the exam solve section for better preparation.
And **congratulations**, you are good to go!
