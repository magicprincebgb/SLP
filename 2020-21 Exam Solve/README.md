### Here are the answers for SLP Final Exam 2020-21, Hope you find it helpful.

Best wishes from Mihraz Hossain.

# 🟩 PART I — Multiple Choice Questions (2 marks each)

### **1. Win32 Console Application**

**Correct answer: (B)**
✔ The simplest type of application Visual C++ can generate



### **2. A branch instruction**

**Correct answer: (B)**
✔ Sets the program counter to one of two possible values



### **3. int a[16], int = 4 bytes**

**Correct answer: (D)**
✔ 16 × 4 = **64 bytes**



### **4. 45 in 8-bit 2’s complement**

45 = `00101101`
**Correct answer: (C)** ✔ `101101` (option formatting issue, intended value)



### **5. Static variable default value**

**Correct answer: (A)**
✔ 0



### **6. factorial(4): activation records popped**

Calls: f(4) → f(3) → f(2) → f(1)
Returns pop **4 records**
**Correct answer: (C)** ✔ 4



### **7. Heap allocation features**

* i ❌ (heap size NOT compile-time)
* ii ✅ (explicit allocation)
* iii ❌ (not freed on function return)

**Correct answer: (B)** ✔ ii only



### **8. Freeing a struct in C**

Pointers inside struct are **NOT freed automatically**

**Correct answer: (D)** ✔



### **9. Which statement is true?**

Best-fit chooses **smallest sufficient block**
Only statement A is correct

**Correct answer: (A)** ✔



### **10. Fast allocation/free of same-size objects**

Use **free list**

**Correct answer: (D)** ✔



### **11. Matrix access performance**

C is **row-major**

i) accesses row-wise → cache friendly
ii) column-wise → cache misses

**Correct answer: (B)** ✔ i)



### **12. Copying GC advantages**

Both statements are true

**Correct answer: (C)** ✔



### **13. Statistical sampling profiler**

* i ❌ not exact
* ii ✅
* iii ✅

**Correct answer: (B)** ✔ ii and iii



### **14. Optimize `lower1()`**

Problem: `strlen()` inside loop
Reduce procedure calls

**Correct answer: (A)** ✔



### **15. Register ↔ cache transfer**

Handled by **hardware**

**Correct answer: (C)** ✔



### **16. Cache statements**

All given statements are false as “every system” is incorrect

**Correct answer: (C)** ✔ none



### **17. When can linking happen?**

Compile time, load time, run time

**Correct answer: (C)** ✔ I, II and III



### **18. What can linker do?**

Resolution + relocation + section merging

**Correct answer: (C)** ✔ I, II and III



### **19. Exception**

* Needs HW + SW cooperation ✅
* Not just hardware ❌
* Platform dependent ✅

**Correct answer: (B)** ✔ I and III



### **20. Exception handler**

* Handles exception ✅
* May not return ✅
* May return to faulting instruction (trap/fault) ✅

**Correct answer: (C)** ✔ I, II and III



# 🟩 PART II — Short Answer Questions (5 marks each)



## **1. IEEE 754 (Single Precision)**

### (a) 20.5

* Binary: `10100.1`
* Normalized: `1.01001 × 2⁴`
* Sign = 0
* Exponent = 127 + 4 = 131 = `10000011`
* Mantissa = `01001000000000000000000`

**Result:**
`0 10000011 01001000000000000000000`
**Hex:** `0x41A40000`



### (b) −20.5

Same, but sign bit = 1

**Hex:** `0xC1A40000`



## **2. Generational Garbage Collection**

Objects are grouped by age:

* **Young generation:** most objects die quickly → frequent minor GC
* **Old generation:** long-lived objects → infrequent major GC
  Uses **copying collection** and **write barriers** to improve performance.



## **3. Amdahl’s Law**

[
S = \frac{1}{(1 - 0.9) + \frac{0.9}{20}} = \frac{1}{0.145} ≈ 6.9
]

✔ **Speedup ≈ 6.9×**



## **4. CSAPP**

**CSAPP = Computer Systems: A Programmer’s Perspective**

Learned:

* C → assembly → machine
* Memory hierarchy
* Linking & loading
* Stack & heap
* Optimization
* Exception handling



# 🟩 PART III — Comprehension Questions (10 marks each)



## **Q1. Data Lab**

### (a) `minusOne`

```c
int minusOne(void) {
    return ~0;
}
```



### (b) `isPower2`

```c
int isPower2(int x) {
    return (x > 0) && !(x & (x - 1));
}
```



## **Q2. Stack Frame + Binary Tree**

### (1) Tree structure

```
        (0x804961c, 0x37)
        /               \
(0x8049604,0x1f)    (0x8049628,0x3c)
   /        \               \
(0x80495f8,0x0c) (0x8049610,0x22) (0x8049634,0x4e)
```



### (2) Stack when `search(root, 0x4e)` at line 5

| Address    | Value      |
| - | - |
| 0xbffff800 | 0x4e       |
| 0xbffff7fc | 0x804961c  |
| 0xbffff7f8 | rtn_addr   |
| 0xbffff7f4 | 0xbffff880 |
| 0xbffff7f0 | 0x4e       |
| 0xbffff7ec | 0x8049628  |
| 0xbffff7e8 | rtn_addr   |
| 0xbffff7e4 | 0xbffff7f4 |
| 0xbffff7e0 | 0x4e       |
| 0xbffff7dc | 0x8049634  |
| 0xbffff7d8 | rtn_addr   |
| 0xbffff7d4 | 0xbffff7e4 |



## **Q3. func1 vs func2**

Same **only if `f(x)` has no side effects**

✔ Same example:

```c
int f(int x) { return x*x; }
```

❌ Different example:

```c
int f(int x) { static int i=0; return ++i; }
```

➡ Compiler **cannot safely optimize** unless purity is guaranteed.



## **Q4. Windows Message Code**

### Function:

On left mouse click, display **current time at click position**.

### Line notes:

* `GET_X/Y_LPARAM` → mouse coordinates
* `GetLocalTime` → system time
* `sprintf` → format time
* `GetDC` → drawing context
* `TextOut` → draw text
* `ReleaseDC` → free resource

Thats all, again **congratulations**, you are a fighter!
