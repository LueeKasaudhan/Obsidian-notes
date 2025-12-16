# 🧠 Windows Deep‑Dive Skill Tree

_A progression map: Gamer‑User → Windows System Thinker_

---

> **How to use this note**
> 
> - Check items as you complete them
>     
> - Each task unlocks the next layer
>     
> - Stay Windows‑only here (Linux knowledge assumed)
>     

---

## 🟢 PHASE 0 — Baseline Setup (Foundation Unlock)

### ☐ 0.1 Install Windows Cleanly (UEFI, GPT)

**Do this**

- Install Windows in **UEFI mode** (CSM disabled)
    
- Use **GPT** partitioning
    
- Separate disk/partition for games
    

**Read this**

- UEFI vs BIOS (conceptual, not how‑to)
    
- GPT partition layout (ESP, MSR, Basic Data)
    

**Try this**

- Open `diskmgmt.msc` and identify ESP, MSR, NTFS
    
- Verify boot mode: `msinfo32 → BIOS Mode = UEFI`
    

**Unlocks:** modern boot chain, stable driver model

---

### ☐ 0.2 Install Vendor Drivers (Not Windows Update Only)

**Do this**

- GPU driver (NVIDIA / AMD official)
    
- Chipset driver (Intel / AMD)
    
- Audio driver (OEM)
    

**Read this**

- What WDDM is and why it matters
    
- Difference between generic vs vendor drivers
    

**Try this**

- Compare GPU info before/after driver install in Task Manager
    

**Unlocks:** DirectX stack, WDDM, GPU scheduling

---

### ☐ 0.3 Enable Developer Mode

**Do this**

- `Settings → For Developers → Developer Mode`
    

**Read this**

- Why Windows restricts symlinks by default
    

**Try this**

```powershell
New-Item -ItemType SymbolicLink -Path testlink -Target testfile
```

**Unlocks:** debugging tools, symlinks, dev features

---

## 🟡 PHASE 1 — Windows as a Platform (User → Power User)

### ☐ 1.1 NTFS Beyond “It Stores Files”

**Do this**

- Learn NTFS concepts (not registry tweaks)
    

**Read this**

- Alternate Data Streams (ADS)
    
- File IDs vs paths
    
- Junctions vs symlinks
    

**Try this**

```powershell
fsutil file queryfileid file.txt
echo secret > file.txt:hidden
```

**Unlocks:** filesystem‑level reasoning

---

### ☐ 1.2 Replace Task Manager with Process Explorer

**Do this**

- Install **Sysinternals Process Explorer**
    

**Read this**

- Windows process vs thread model
    
- Handles and DLL loading
    

**Try this**

- Inspect a game process: threads, loaded DLLs, handles
    

**Unlocks:** Windows process model

---

### ☐ 1.3 Windows Services ≠ Linux Daemons

**Do this**

- Explore Service Control Manager (SCM)
    

**Read this**

- `svchost.exe` grouping
    
- Service startup types
    

**Try this**

```powershell
sc query
```

**Unlocks:** understanding background behavior

---

## 🟠 PHASE 2 — Gaming Internals (Primary Use Case)

### ☐ 2.1 DirectX Architecture (Conceptual)

**Do this**

- Study DirectX execution path
    

**Read this**

- User‑Mode Driver (UMD)
    
- Kernel‑Mode Driver (KMD)
    
- `dxgkrnl.sys`
    

**Try this**

- Trace a game crash to GPU driver in Event Viewer
    

**Unlocks:** shader compilation & stutter reasoning

---

### ☐ 2.2 GPU Scheduling & WDDM

**Do this**

- Inspect GPU usage per process
    

**Read this**

- Hardware Accelerated GPU Scheduling
    
- VRAM residency
    

**Try this**

- Task Manager → GPU tab → run a game + background load
    

**Unlocks:** performance diagnostics

---

### ☐ 2.3 Anti‑Cheat Reality Check

**Do this**

- Identify kernel vs user‑mode anti‑cheats
    

**Read this**

- Why kernel drivers are used
    
- Why Linux is blocked
    

**Try this**

- List installed kernel drivers
    

**Unlocks:** kernel driver awareness

---

## 🔵 PHASE 3 — Internals & Diagnostics (Power User → System Thinker)

### ☐ 3.1 Event Viewer (Real Debugging)

**Do this**

- Explore system and kernel logs
    

**Read this**

- Event sources: Kernel‑Power, Display, WHEA
    

**Try this**

- Diagnose a driver reset or forced reboot
    

**Unlocks:** real‑world debugging

---

### ☐ 3.2 ETW (Event Tracing for Windows)

**Do this**

- Install Windows Performance Toolkit
    

**Read this**

- ETW architecture
    

**Try this**

- Capture boot trace
    
- Analyze CPU scheduling and disk I/O
    

**Unlocks:** NT kernel observability

---

### ☐ 3.3 Windows Memory Model

**Do this**

- Understand commit vs working set
    

**Read this**

- Page file behavior
    
- Commit charge
    

**Try this**

- Compare memory pressure with/without page file
    

**Unlocks:** performance cliff awareness

---

## 🟣 PHASE 4 — Reverse Engineering & Debugging

### ☐ 4.1 WinDbg Basics

**Do this**

- Install WinDbg Preview
    

**Read this**

- Crash dump anatomy
    

**Try this**

```text
!analyze -v
```

**Unlocks:** kernel debugging literacy

---

### ☐ 4.2 PE File Format

**Do this**

- Learn PE vs ELF differences
    

**Read this**

- Sections, imports, relocations
    

**Try this**

- Inspect a PE file with `dumpbin` or PE‑bear
    

**Unlocks:** binary‑level understanding

---

### ☐ 4.3 User‑Mode Hooking (Conceptual)

**Do this**

- Study DLL injection and API hooking
    

**Read this**

- Why anti‑cheat exists
    

**Try this**

- Trace injected DLLs in Process Explorer
    

**Unlocks:** security model intuition

---

## 🔴 PHASE 5 — Kernel & Security Awareness (Final Boss)

### ☐ 5.1 Windows Kernel Architecture

**Do this**

- Build a mental map of NT
    

**Read this**

- NT Executive
    
- Object Manager
    
- I/O Manager
    

**Try this**

- Map kernel components to observed behavior
    

---

### ☐ 5.2 Kernel Drivers (Read, Don’t Write)

**Do this**

- Study KMDF vs WDM
    

**Read this**

- IRPs
    
- Driver crash consequences
    

**Try this**

- Inspect loaded drivers with WinDbg
    

---

### ☐ 5.3 Windows Security Model

**Do this**

- Understand access control
    

**Read this**

- ACLs
    
- Tokens
    
- Integrity levels
    

**Try this**

- Compare admin vs standard user tokens
    

**Unlocks:** sandbox & cheat detection understanding

---

## 🏁 FINAL STATE — Windows as a Gaming Appliance

### ☐ 6.1 Strip Windows to Purpose‑Built Gaming OS

**Do this**

- Disable unnecessary services
    
- Keep drivers stable
    

**Read this**

- Windows bloat vs required subsystems
    

**Try this**

- Measure boot time & idle CPU before/after
    

---

## 🎯 End State

- You don’t _like_ Windows — you **understand** it
    
- You know exactly why it exists in your setup
    
- Windows becomes a **tool**, not a mystery
    

---

> Optional next notes:
> 
> - Linux vs Windows kernel comparison
>     
> - DirectX vs Vulkan (below the API)
>     
> - Anti‑cheat threat models
>