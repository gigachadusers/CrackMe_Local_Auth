# LocalAuth CrackMe

<p align="center">

![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-C%2B%2B17-00599C?style=for-the-badge)
![API](https://img.shields.io/badge/API-Win32-4D4D4D?style=for-the-badge)
![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-orange?style=for-the-badge)
![Offline](https://img.shields.io/badge/Offline-100%25-success?style=for-the-badge)

</p>

---

##  Overview

**LocalAuth** is a Windows CrackMe built for reverse engineering training.

Everything happens **locally**—there are no online checks, hidden downloads, or remote services. Every piece of information required to solve the challenge exists inside the executable.

Your mission is simple:

> **Recover the correct serial and obtain "Access Granted."**

---

##  Objective

✔ Analyze the executable.

✔ Understand the authentication routine.

✔ Recover (or generate) a valid serial.

✔ Authenticate **without modifying the executable.**

---

## ⚖ Rules

* ✅ Static analysis is allowed.
* ✅ Dynamic analysis is allowed.
* ✅ Debugging is allowed.
* ✅ Reimplementing the algorithm is allowed.
* ❌ Sharing the final serial publicly is discouraged.
* ❌ Patching the binary is **not** considered the intended solve.

---

## 🛠 Recommended Tools

| Category     | Examples                |
| ------------ | ----------------------- |
| Disassembler | Ghidra, IDA Free        |
| Debugger     | x64dbg, WinDbg          |
| PE Analysis  | PE-bear, Detect It Easy |
| Hex Editor   | HxD                     |

Use whatever workflow you're most comfortable with.

---

##  Skills Tested

* PE Analysis
* Win32 API Analysis
* x64 Assembly
* Control Flow Analysis
* Function Tracing
* Bitwise Operations
* Reverse Engineering
* Algorithm Recovery

---

## 📂 Challenge Information

| Property          | Value       |
| ----------------- | ----------- |
| Platform          | Windows x64 |
| Runtime           | Native      |
| Internet Required | No          |
| Network Traffic   | None        |
| Self Contained    | Yes         |

---

# 💡 Hints

## 🟢 Hint 1

Start with the function that consumes user input.

Don't worry about every API call you see.

---

## 🟡 Hint 2

Not every function contributes to authentication.

Some routines exist purely as distractions.

---

## 🟠 Hint 3

Focus on where execution branches into either:

* Access Granted
* Access Denied

Working backwards is often easier.

---

## 🔴 Hint 4

The user input is transformed multiple times before being compared.

You won't find the correct serial stored as plain text.

---

## 🟣 Hint 5

Watch for operations like:

* XOR
* Rotate Left (ROL)
* Multiplication
* Constant Mixing

These operations define the verification algorithm.

---

## ⚫ Hint 6

If you've identified a constant comparison near the end of the routine, ask yourself:

> "How is this value produced?"

rather than

> "Where is the password?"

---

##  Intended Solve

The intended path is:

```
Reverse
      ↓
Understand Algorithm
      ↓
Recreate Algorithm
      ↓
Generate Valid Serial
      ↓
Access Granted
```

---

##  Not the Intended Solve

```
NOP Instructions
      ↓
Patch Jump
      ↓
Force Success
```

While patching is a valuable reverse-engineering technique, this challenge is designed to be solved by understanding the authentication logic.

---

## 📚 Learning Goals

By completing this CrackMe, you should gain experience with:

* Reading x64 assembly
* Following execution flow
* Understanding Win32 APIs
* Recovering algorithms
* Recognizing decoy code
* Building confidence with reverse engineering

---

## 🏁 Victory Condition

You know you've solved the challenge when the original executable displays:

```text
Access Granted
```

using a **genuine valid serial**.

---

<p align="center">

### 🔍 Happy Reversing!

*"Every instruction tells a story."*

</p>
