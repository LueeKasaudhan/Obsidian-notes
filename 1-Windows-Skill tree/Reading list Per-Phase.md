# 📘 Windows Internals Reading List (Per Phase)

_A deliberate path: gamer-user → Windows system thinker_

> **How to use this list**
> 
> - Don’t read everything cover-to-cover
>     
> - Read **just enough** to unlock the phase
>     
> - Revisit later — Windows internals only click on the second or third pass
>     
> - Linux knowledge is assumed; comparisons are encouraged mentally
>     

---

## 🟢 PHASE 0 — Baseline & Boot Reality

**Goal:** Understand how Windows even starts and owns the machine

### Primary

- **Windows Internals, Part 1** — Russinovich, Solomon, Ionescu
    
    - Chapter 1: Concepts and Tools
        

### Supplementary

- Microsoft Docs:
    
    - UEFI boot process (Windows perspective)
        
    - GPT partitions: ESP, MSR, Basic Data
        

### Optional (Short)

- Mark Russinovich: _Inside the Windows Boot Process_ (blog)
    

**Stop when:** UEFI → bootmgr → winload → ntoskrnl is a clear sequence in your head

---

## 🟡 PHASE 1 — Processes, Files, Services (Platform Layer)

**Goal:** Replace Task Manager-level thinking with NT abstractions

### Processes & Threads

- **Windows Internals, Part 1**
    
    - Chapters 5–6 (Processes, Threads, Jobs)
        

### NTFS

- **Windows Internals, Part 2**
    
    - NTFS architecture sections
        
- Microsoft Docs: NTFS overview
    

### Services

- **Windows Internals, Part 1**
    
    - Service Control Manager sections
        

### Practical Companion

- Sysinternals Book (selected chapters)
    

**Stop when:** you understand handles, object names, and why `svchost` exists

---

## 🟠 PHASE 2 — Graphics, Gaming & Drivers

**Goal:** Understand why Windows dominates gaming

### Graphics Stack

- Microsoft Docs:
    
    - WDDM architecture
        
    - DirectX graphics kernel (`dxgkrnl`)
        

### Drivers

- **Windows Internals, Part 2**
    
    - I/O system and driver model chapters
        

### Anti-Cheat Context

- Public talks / blog posts on kernel anti-cheat (BattlEye, EAC — conceptual only)
    

**Stop when:** GPU scheduling and kernel drivers no longer feel magical

---

## 🔵 PHASE 3 — Diagnostics & Observability

**Goal:** Observe Windows instead of guessing

### ETW

- Microsoft Docs:
    
    - Event Tracing for Windows (ETW) overview
        

### Performance

- Windows Performance Analyzer (WPA) documentation
    
- Mark Russinovich talks on performance analysis
    

### Events & Errors

- Microsoft Docs: WHEA, Kernel-Power, Display events
    

**Stop when:** you can explain _why_ a slowdown or crash happened

---

## 🟣 PHASE 4 — Binaries & Debugging

**Goal:** Become fluent in Windows-native debugging

### Debugging

- **Windows Internals, Part 2**
    
    - Debugging and crash dump sections
        
- WinDbg documentation (basic commands)
    

### PE Format

- Microsoft PE/COFF specification (selected sections)
    
- Practical PE format guides (imports, relocations)
    

### Reverse Engineering Perspective

- Articles on DLL injection & API hooking (high-level)
    

**Stop when:** PE files feel as normal as ELF binaries

---

## 🔴 PHASE 5 — Kernel, Security & Trust

**Goal:** Understand why Windows enforces control so aggressively

### Kernel Architecture

- **Windows Internals, Part 1**
    
    - NT Executive overview
        
    - Object Manager, Memory Manager, I/O Manager
        

### Drivers

- Microsoft Docs:
    
    - KMDF vs WDM (conceptual)
        

### Security Model

- **Windows Internals, Part 1**
    
    - Security reference monitor
        
- Microsoft Docs:
    
    - Access tokens
        
    - Integrity levels
        

**Stop when:** you understand why kernel bugs are catastrophic

---

## 🏁 PHASE 6 — Long-Term Mastery (Optional, Ongoing)

**Goal:** Maintain Windows literacy without daily use

### Ongoing Reading

- Windows Internals blog posts (Russinovich)
    
- Windows kernel-related conference talks
    

### Comparative Reading

- Linux vs NT scheduler comparisons
    
- DirectX vs Vulkan (below the API)
    

### Mindset

- Windows is an **ecosystem OS**, not a tinkerer OS
    
- Learn it to **reason about it**, not to love it
    

---

## 🧭 Meta Advice (Important)

- Windows knowledge is **top-down**, not bottom-up like Linux
    
- Tooling (ETW, WinDbg) is part of the design, not an afterthought
    
- Rereading is expected — even professionals do it
    

> If Windows starts to feel "heavy" — congratulations, you’re understanding it.