# 🔐 MSVC Release-Mode PIN & Score Bypass (Ghidra CrackMe)

## 📌 Challenge Overview
This repository contains a C console application compiled in **MSVC Release Mode (x64)** with compiler optimizations enabled and symbols stripped. 
- **`firstmain.exe`**: The original challenge binary (Try reversing it yourself!).
- **`Challenge_Patched.exe`**: The bypassed binary where both authentication and score checks are patched.

### 🎯 Objectives:
1. Bypass the 4-digit PIN authentication (3-attempt lockout).
2. Bypass the `20-point` minimum score requirement to unlock the coupon (`COUPONN`) with `0` points.

---

## 🔍 How I Bypassed It Using Ghidra

### 1. PIN Check Bypass (`JZ` ➡️ `JMP`)
- Traced `"Wrong Pin!"` and `"Correct Pin"` via **Defined Strings & XREFs**.
- Located the `CMP` instruction checking the PIN (`0x4d2` / `1234`) followed by a conditional jump (`JZ`).
- Patched `JZ` to an unconditional **`JMP`** so any input jumps directly to `"Correct Pin"`.

![PIN Bypass Patch](gridh%20jmp.png)

### 2. Score / Coupon Check Bypass (`JL` ➡️ `NOP`)
- Located `"Not enough score!"` via XREFs and backtracked to the gatekeeper jump (`JL`) after `CMP ESI, 0x14` (`20`).
- Replaced the `JL` instruction with **`NOP`** (`66 90`) so execution falls straight through to the coupon reward even with `0` score.

![Score Bypass Patch](gridha%20coins%20nop.png)
