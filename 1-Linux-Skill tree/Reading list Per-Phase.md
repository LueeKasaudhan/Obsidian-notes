# 📚 Linux Kernel Reading List (Per Phase)

_A curated path: read with intent, not overwhelm_

> **How to use this**
> 
> - Do **not** read everything end‑to‑end
>     
> - Read _just enough_ to unlock the phase
>     
> - Revisit later when concepts click again (they will)
>     

---

## 🟢 PHASE 0 — Ground Truth (Mental Model)

**Goal:** Stop treating the kernel as a black box

### Primary

- **Linux Kernel Development (LKD)** — Robert Love
    
    - Chapters 1–2 (What the kernel is, process basics)
        

### Supplementary

- Linux Kernel Docs:
    
    - `Documentation/admin-guide/README.rst`
        

### Light Reading (Perspective)

- “What Happens When You Type ls” (kernel portions only)
    

**Stop when:** you can clearly explain _what is kernel work vs userspace work_

---

## 🟡 PHASE 1 — Boot & Early Life

**Goal:** Understand how Linux comes alive

### Primary

- **Linux Kernel Development**
    
    - Chapter 3 (Process management overview)
        
    - Boot overview sections
        

### Kernel Docs

- `Documentation/admin-guide/booting.rst`
    
- `Documentation/filesystems/ramfs-rootfs-initramfs.rst`
    

### Practical Reference

- Gentoo Handbook (kernel + initramfs sections)
    

**Stop when:** boot logs stop looking like magic

---

## 🟠 PHASE 2 — Core Subsystems

**Goal:** Understand why performance and memory behave the way they do

### Scheduler

- **LKD** — Scheduler chapter
    
- `Documentation/scheduler/sched-design-CFS.rst`
    

### Memory Management

- **Understanding the Linux Virtual Memory Manager** — Mel Gorman
    
- `Documentation/admin-guide/mm/`
    

### Filesystems

- **LKD** — VFS chapter
    
- `Documentation/filesystems/vfs.rst`
    

**Stop when:** you can explain OOM, cache pressure, and IO latency

---

## 🔵 PHASE 3 — Hardware Interaction

**Goal:** Understand how the kernel talks to real devices

### Primary

- **Linux Device Drivers (LDD3)** — _conceptual reading only_
    
    - Chapters 1–3, 9 (ignore legacy APIs)
        

### Kernel Docs

- `Documentation/driver-api/`
    
- `Documentation/PCI/`
    

### Reference

- `lsmod`, `modinfo`, `/sys` exploration
    

**Stop when:** you know _what kind_ of driver you’re looking at

---

## 🟣 PHASE 4 — Reading Kernel Code

**Goal:** Become comfortable inside the source tree

### Primary

- Linux Kernel source itself (this is the book now)
    

### Orientation

- `init/` — kernel startup
    
- `kernel/` — scheduler, core logic
    
- `mm/` — memory management
    
- `fs/` — VFS
    

### Guides

- “How to read Linux kernel source” articles
    
- Kernel Newbies: Source navigation guides
    

**Stop when:** you can trace a syscall without panic

---

## 🔴 PHASE 5 — Debugging & Instrumentation

**Goal:** Observe kernel behavior instead of guessing

### Primary

- `Documentation/trace/`
    
- `Documentation/ftrace.txt`
    

### Performance

- Brendan Gregg’s Linux Performance articles
    
- `perf` man pages (selected)
    

### Failure Analysis

- “Linux Kernel Oops Analysis” guides
    

**Stop when:** you trust data more than intuition

---

## 🏁 PHASE 6 — Long-Term Mastery

**Goal:** Sustainable kernel literacy

### Primary

- Linux Kernel Mailing List (LKML) — _read, don’t post_
    
- Stable kernel release notes
    

### Books (Revisits)

- Re-read **LKD** after real experience
    
- Dive deeper into Mel Gorman MM chapters
    

### Optional Specialization

- PREEMPT_RT docs
    
- Security (LSM, SELinux internals)
    
- Filesystem internals (ext4, btrfs)
    

---

## 🧭 Meta Advice (Important)

- Confusion is progress
    
- Re-reading beats rushing
    
- The kernel makes sense **in layers, not linearly**
    

> If a section feels impossible — you’re probably early. That’s normal.