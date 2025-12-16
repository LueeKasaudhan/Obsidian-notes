# 🐧 Linux Kernel Deep‑Dive Skill Tree

_From Gentoo power‑user → kernel‑literate systems programmer_

---

> **Assumptions**
> 
> - You daily‑drive Gentoo
>     
> - You’ve used `menuconfig`, USE flags, custom kernels
>     
> - You understand userspace well
>     
> 
> **Goal**
> 
> - Not “kernel hacker” immediately
>     
> - But: you understand **how the kernel actually works**, where bugs live, and why systems behave the way they do
>     

---

## 🟢 PHASE 0 — Ground Truth (User → Kernel‑Aware User)

### ☐ 0.1 Understand What the Linux Kernel _Is_ (and Is Not)

**Do this**

- Stop thinking of the kernel as “the OS”
    

**Read this**

- Kernel vs userspace responsibilities
    
- Monolithic kernel ≠ unstructured kernel
    

**Try this**

```bash
ps -ef | head
strace -c ls /
```

Ask yourself: _what part was kernel work?_

**Unlocks:** correct mental model

---

### ☐ 0.2 Kernel Versioning & Release Model

**Do this**

- Learn how kernel versions evolve
    

**Read this**

- LTS vs mainline
    
- Stable vs distro‑patched kernels
    

**Try this**

```bash
uname -a
eselect kernel list
```

**Unlocks:** safe experimentation

---

### ☐ 0.3 menuconfig — What You’ve Been Using Blindly

**Do this**

- Revisit menuconfig _conceptually_
    

**Read this**

- `bool` vs `tristate`
    
- Built‑in (`Y`) vs module (`M`)
    

**Try this**

- Build **two kernels**: one minimal, one generic
    

**Unlocks:** kernel customization literacy

---

## 🟡 PHASE 1 — Boot & Early Kernel Life (User → System Thinker)

### ☐ 1.1 Boot Sequence (Firmware → init)

**Do this**

- Trace the boot path
    

**Read this**

- UEFI → bootloader → kernel → initramfs → init
    

**Try this**

```bash
dmesg | less
```

Identify: firmware, kernel init, driver init

**Unlocks:** understanding boot failures

---

### ☐ 1.2 initramfs Internals

**Do this**

- Inspect your initramfs
    

**Read this**

- Why initramfs exists
    
- Early userspace
    

**Try this**

```bash
lsinitramfs /boot/initramfs-*.img
```

**Unlocks:** rootfs & disk debugging

---

### ☐ 1.3 Kernel Command Line

**Do this**

- Learn kernel boot parameters
    

**Read this**

- `root=`, `init=`, `loglevel=`
    

**Try this**

- Modify cmdline temporarily via bootloader
    

**Unlocks:** low‑level system control

---

## 🟠 PHASE 2 — Core Kernel Subsystems (Real Kernel Knowledge Begins)

### ☐ 2.1 Process Scheduler

**Do this**

- Learn how Linux schedules tasks
    

**Read this**

- CFS basics
    
- Run queues
    

**Try this**

```bash
perf sched record
perf sched latency
```

**Unlocks:** performance reasoning

---

### ☐ 2.2 Memory Management

**Do this**

- Learn Linux VM model
    

**Read this**

- Page cache
    
- Anonymous vs file‑backed memory
    

**Try this**

```bash
cat /proc/meminfo
vmstat 1
```

**Unlocks:** OOM understanding

---

### ☐ 2.3 VFS & Filesystems

**Do this**

- Understand the VFS abstraction
    

**Read this**

- inode, dentry, superblock
    

**Try this**

```bash
mount | column -t
strace openat ls /
```

**Unlocks:** filesystem debugging

---

## 🔵 PHASE 3 — Hardware Interaction (Kernel Meets Reality)

### ☐ 3.1 Device Drivers (Conceptual)

**Do this**

- Understand driver model
    

**Read this**

- Platform vs PCI vs USB drivers
    

**Try this**

```bash
lsmod
modinfo <module>
```

**Unlocks:** hardware‑level reasoning

---

### ☐ 3.2 sysfs, procfs, debugfs

**Do this**

- Learn kernel introspection interfaces
    

**Read this**

- Why sysfs exists
    

**Try this**

```bash
ls /sys/class
ls /proc
```

**Unlocks:** runtime kernel visibility

---

### ☐ 3.3 Interrupts & Contexts

**Do this**

- Understand execution contexts
    

**Read this**

- IRQ vs softirq vs kthread
    

**Try this**

```bash
cat /proc/interrupts
```

**Unlocks:** concurrency awareness

---

## 🟣 PHASE 4 — Kernel Code Reading (You’re Not Scared Anymore)

### ☐ 4.1 Kernel Source Tree Orientation

**Do this**

- Learn directory layout
    

**Read this**

- `init/`, `kernel/`, `mm/`, `fs/`, `drivers/`
    

**Try this**

```bash
cscope -R
```

**Unlocks:** source navigation

---

### ☐ 4.2 System Call Path

**Do this**

- Trace a syscall end‑to‑end
    

**Read this**

- `syscall()` → kernel → return
    

**Try this**

- Trace `read()` in kernel source
    

**Unlocks:** user/kernel boundary mastery

---

### ☐ 4.3 Locking & Concurrency

**Do this**

- Learn synchronization primitives
    

**Read this**

- spinlock vs mutex vs RCU
    

**Try this**

- Identify locks in scheduler code
    

**Unlocks:** race‑condition intuition

---

## 🔴 PHASE 5 — Instrumentation & Debugging (Kernel Literacy)

### ☐ 5.1 Kernel Logging & Debugging

**Do this**

- Use kernel logs properly
    

**Read this**

- printk levels
    

**Try this**

```bash
dmesg -T
```

---

### ☐ 5.2 ftrace, perf, eBPF (Observation, Not Magic)

**Do this**

- Learn kernel tracing tools
    

**Read this**

- What ftrace hooks
    

**Try this**

```bash
perf top
```

**Unlocks:** production‑grade debugging

---

### ☐ 5.3 Kernel Panic & Oops Analysis

**Do this**

- Learn how kernels fail
    

**Read this**

- Oops vs panic
    

**Try this**

- Analyze a sample kernel panic log
    

**Unlocks:** fearlessness

---

## 🏁 FINAL STATE — Kernel‑Literate Linux Engineer

### ☐ 6.1 Build & Maintain Your Own Kernel (Long‑Term)

**Do this**

- Maintain a personal kernel config
    

**Read this**

- Stable kernel maintenance practices
    

**Try this**

- Rebase config across kernel versions
    

---

## 🎯 End State

- You know _why_ Linux behaves the way it does
    
- Kernel logs make sense
    
- Performance issues are explainable
    
- You are ready for:
    
    - kernel contributions
        
    - driver reading
        
    - OS research
        

---

> Optional follow‑ups
> 
> - Write a tiny kernel module
>     
> - Compare Linux vs NT internals directly
>     
> - Explore PREEMPT_RT or real‑time Linux
>