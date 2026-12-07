---
title: "Operating Systems Mastery Guide: Zero to FAANG/MANGO"
aliases: [OS Guide, OS Dashboard, OS Mastery]
tags: [operating-systems, os, interview-prep, faang, systems, dashboard, lifecycle]
created: 2026-11-25
updated: 2026-11-27
status: complete
chapters_total: 9
chapters_completed: 9
syllabus_version: 2
target: "Meta, Amazon, Netflix, Google, Apple (SDE / Backend / Systems)"
language_for_code: Java
---

# Operating Systems Mastery Guide
### From First Principles to FAANG/MANGO Interview Readiness

> [!abstract] How to use this file
> This is a **single Markdown file** containing the full guide (Chapters 1 to 9). Chapters were appended one after another, so you can keep adding your own notes at the bottom. Every `[[Wikilink]]` is a future atomic note: later you can right-click a link, create the note, and cross-link it to your **HLD**, **LLD** and **DSA** vaults.
> Within this file, jump with the heading links in the dashboard below (for example `[[#Chapter 1 - OS Fundamentals, Types of OS and Hardware-Software Bridge]]`).

> [!info] Linking convention
> Obsidian treats `/` in a link as a folder separator, so `[[BIOS / UEFI]]` would look for a note called ` UEFI` inside a folder called `BIOS `. To keep links healthy I use an alias: `[[BIOS-UEFI|BIOS / UEFI]]`. Same visual result, no broken link.

---

## 0. Dashboard

### 0.1 Chapter Map

| # | Chapter | Core question it answers | Code in Java? | Status |
|---|---------|--------------------------|---------------|--------|
| 1 | [[#Chapter 1 - OS Fundamentals, Types of OS and Hardware-Software Bridge]] | *What is an OS, what kinds exist, how does a program physically run, and who is in charge from power-on to power-off?* | No (shell labs) | Done |
| 2 | [[#Chapter 2 - Processes, Threads and Context Switching]] | *What is a "running program", and how does the CPU juggle many?* | Light (virtual threads) | Done |
| 3 | [[#Chapter 3 - CPU Scheduling Algorithms and Trade-offs]] | *Who runs next, and why?* | No (Gantt + dry runs) | Done |
| 4 | [[#Chapter 4 - Concurrency, Synchronization and Classic Problems]] | *How do threads share data safely (locks, classic problems, thread pools)?* | **Heavy** | Done |
| 5 | [[#Chapter 5 - Deadlocks]] | *How do systems freeze, and how do we prevent it?* | **Heavy** | Done |
| 6 | [[#Chapter 6 - Memory Management and Virtual Memory]] | *How does every process believe it owns all of RAM?* | No (address-translation dry runs) | Done |
| 7 | [[#Chapter 7 - Page Replacement Algorithms and OS Caching]] | *What gets evicted when RAM is full?* | **LRU Cache** | Done |
| 8 | [[#Chapter 8 - File Systems, Disk Scheduling and I/O Models]] | *How do bytes get to disk and over the network fast?* | Light (NIO, zero-copy) | Done |
| 9 | [[#Chapter 9 - Modern OS Internals (Linux, Containers) and FAANG Interview Execution]] | *How do Docker/K8s really work, and how do I debug production?* | No (shell labs) | Done |

### 0.2 Progress Tracker

- [ ] Chapter 1: Hardware-Software Bridge, Booting and Kernel Architecture
- [ ] Chapter 2: Processes, Threads and Context Switching
- [ ] Chapter 3: CPU Scheduling Algorithms and Trade-offs
- [ ] Chapter 4: Concurrency, Synchronization and Classic Problems
- [ ] Chapter 5: Deadlocks
- [ ] Chapter 6: Memory Management and Virtual Memory
- [ ] Chapter 7: Page Replacement Algorithms and OS Caching
- [ ] Chapter 8: File Systems, Disk Scheduling and I/O Models
- [ ] Chapter 9: Modern OS Internals and FAANG Interview Execution

### 0.3 The Big Picture (Mental Map of the Whole Course)

```mermaid
flowchart TB
    HW["Hardware: CPU, RAM, Disk, NIC"]
    K["Kernel: the privileged resource manager"]
    subgraph Pillars["The 5 jobs of an OS"]
        P1["1. CPU virtualization<br/>Processes, Threads, Scheduling<br/>Ch 2-3"]
        P2["2. Concurrency<br/>Locks, Semaphores, Deadlocks<br/>Ch 4-5"]
        P3["3. Memory virtualization<br/>Paging, Virtual Memory<br/>Ch 6-7"]
        P4["4. Persistence and I/O<br/>File systems, Disk, epoll<br/>Ch 8"]
        P5["5. Isolation and Protection<br/>User/Kernel mode, Namespaces, cgroups<br/>Ch 1 and 9"]
    end
    APP["Your Java / Node / Go services"]
    HW --> K --> Pillars --> APP
```

> [!tip] The one sentence that frames all of Operating Systems
> An OS does exactly three things: **it virtualizes** (gives every program the illusion of a private CPU and private memory), **it manages concurrency** (many things happen at once without corrupting each other), and **it provides persistence and protection** (data survives, and one program cannot harm another). Every chapter is a deep dive into one of these.

### 0.4 Core Glossary (Future Atomic Notes)

| Cluster         | Notes to create (wikilinks)                                                                                                                                                  |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OS Basics       | [[Types of Operating Systems]], [[Real-Time OS (RTOS)]], [[Spooling]], [[Multiprogramming]], [[Time-Sharing]], [[Graceful Shutdown]], [[Reboot]], [[ACPI]], [[Kernel Panic]] |
| Hardware        | [[Registers]], [[Program Counter (PC)]], [[Instruction Register (IR)]], [[Stack Pointer (SP)]], [[CPU Cache]], [[Interrupt]], [[DMA]]                                        |
| Boot and Kernel | [[BIOS-UEFI\|BIOS / UEFI]], [[Bootloader]], [[Kernel]], [[Init and systemd]], [[Monolithic Kernel]], [[Microkernel]], [[Hybrid Kernel]]                                      |
| Protection      | [[User Mode vs. Kernel Mode]], [[Protection Rings]], [[System Calls]], [[Trap]], [[Interrupt Descriptor Table]]                                                              |
| Processes       | [[Process Control Block (PCB)]], [[Context Switching]], [[Processes vs. Threads]], [[IPC]]                                                                                   |
| Scheduling      | [[Preemptive vs. Non-Preemptive Scheduling]], [[Convoy Effect]], [[Starvation]], [[Aging]], [[Time Quantum]]                                                                 |
| Sync            | [[Mutex]], [[Semaphores]], [[Monitors]], [[Deadlock]], [[Livelock]], [[Banker's Algorithm]], [[Thread Pool]]                                                                 |
| Memory          | [[MMU (Memory Management Unit)]], [[Paging]], [[TLB (Translation Lookaside Buffer)]], [[Virtual Memory]], [[Page Faults]], [[Thrashing]], [[Belady's Anomaly]]               |
| I/O and Storage | [[Inodes]], [[epoll]], [[Zero-Copy]], [[io_uring]]                                                                                                                           |
| Containers      | [[Namespaces]], [[cgroups]]                                                                                                                                                  |

### 0.5 How to Study Each Chapter (the Interview-Grade Loop)

1. **Read the intuition** and redraw the Mermaid diagram from memory on paper.
2. **Do the lab** (shell commands) on a real Linux box, WSL2, or a cloud VM. Seeing `strace` output once beats reading about syscalls ten times.
3. **Answer the interview questions out loud** in under 90 seconds. Interviewers grade *structure and depth*, not memorization.
4. **Use the flashcards** at the end of each chapter (format works with the Obsidian *Spaced Repetition* plugin).
5. **Link forward**: for each concept ask, "Where does this appear in a system design?" (e.g., page cache in database design, epoll in a chat server, cgroups in a Kubernetes autoscaling design).

### 0.6 How FAANG/MANGO Interviewers Actually Probe OS

| Level     | What they test                      | Example                                                                 |
| --------- | ----------------------------------- | ----------------------------------------------------------------------- |
| L3/SDE-1  | Definitions with correct vocabulary | "Process vs thread?"                                                    |
| L4/SDE-2  | Mechanics and trade-offs            | "What happens on a context switch? Why is it expensive?"                |
| L5/Senior | Production scenarios and debugging  | "p99 latency doubled after deploying to containers. Where do you look?" |
| L6+/Staff | Design with OS constraints          | "Design a 1M-connection gateway. Which OS limits do you hit first?"     |

> [!quote] Interview Gold
> Strong candidates always connect **three layers** in one breath: *what the app does*, *what the kernel does*, *what the hardware does*. If you practice nothing else, practice this "three-layer answer".

---
---

# Chapter 1 - OS Fundamentals, Types of OS and Hardware-Software Bridge
### What an OS is, the kinds of OS, how hardware runs software, the boot-to-shutdown lifecycle, protection and kernel architecture

**Chapter goals.** By the end you can: **define an operating system** and explain its two roles (resource manager and abstraction layer) and its **five core functions**; **classify the types of OS** and say why each exists; explain, without hand-waving, how a line of Java becomes electrical activity in a CPU; trace **everything from power button to power-off** (boot, graceful shutdown, reboot types, sleep and hibernate, kernel panic); explain why apps can't touch hardware directly; describe what really happens during a `read()` call; and compare kernel architectures.

**Chapter map**

```mermaid
flowchart LR
    A["1.1 What is an OS?"] --> B["1.2 Core functions"] --> C["1.3 Types of OS"] --> D["1.4 CPU, RAM, Bus<br/>Fetch-Decode-Execute"] --> E["1.5 CPU internals"] --> F["1.6 Boot process"] --> G["1.7 Shutdown, reboot,<br/>power states, crashes"] --> H["1.8 Dual-mode and rings"] --> I["1.9 Interrupts, Traps,<br/>System calls"] --> J["1.10 Kernel architectures"] --> K["1.11 Industry lab"] --> L["1.12 Interview POV"] --> M["1.13 Cheat sheet"]
```

---

## 1.1 What Is an Operating System?

### 1.1.1 Definition

> [!abstract] Definition
> An **Operating System (OS)** is the **system software** that **manages a computer's hardware resources** (CPU, memory, storage, I/O devices) and provides **common services and clean abstractions** so that application programs and users can run **conveniently, efficiently, safely and portably**, without having to deal with raw hardware.

**Plain English:** the OS is the **manager and translator** between the messy physical machine and the programs you write. Your Java code asks for "a file", "a thread", "a socket" or "1 GB of memory"; the OS turns those polite requests into disk-controller commands, CPU time slices, network packets and page tables.

**A computer system has four layers of "players"**: **hardware** (the resources), the **operating system** (controls and coordinates their use), **application programs** (define how resources solve the user's problems), and **users** (people, machines, other computers).

**What would life be like with no OS?**

| Task | Without an OS (bare metal) | With an OS |
|------|----------------------------|------------|
| Run two programs | Impossible at the same time; you reload the machine | Time-slicing makes it look simultaneous (Chapters 2-3) |
| Use memory | Every program uses raw physical addresses and can overwrite any other program or the hardware | Each process gets a private virtual address space (Chapter 6) |
| Read a file | You write code for the specific disk controller: registers, sector numbers, retries | `read(fd, buf, n)` works on any disk (Chapter 8) |
| Send a packet | Program the specific NIC and implement TCP/IP yourself | `socket()`, `send()` |
| Protect data | Anything can read anything | Users, permissions, isolation (Section 1.8) |
| Port a program to new hardware | Rewrite the hardware-specific parts | Recompile (or just run it, on the JVM) |

### 1.1.2 Two Complementary Views

**View 1: The OS as a Resource Manager (the bottom-up view).** A computer has finite, shared resources and many competing programs. The OS **allocates, arbitrates, protects and accounts** for them: *who gets the CPU next? how much RAM does each process get? whose disk request is served first?* Resources are shared in two ways:

| Sharing style | Idea | Resources | OS mechanism |
|---------------|------|-----------|--------------|
| **Time multiplexing** | Take turns, one user at a time, quickly | CPU, printer, network interface | Scheduler (Chapter 3), device queues |
| **Space multiplexing** | Everyone gets a *part* at the same time | RAM, disk | Virtual memory and paging (Chapter 6), file system (Chapter 8) |

**View 2: The OS as an Abstraction Layer / "Extended Machine" (the top-down view).** Raw hardware is ugly, complicated and different on every machine. The OS builds a **cleaner, simpler, uniform virtual machine** on top of it:

| Ugly hardware reality | OS abstraction |
|-----------------------|----------------|
| One CPU core + timer interrupts | **Process / thread**: "my own CPU" |
| Physical RAM chips, shared by everyone | **Virtual address space**: "my own big private memory" |
| Disk blocks and sectors, SSD flash pages | **Files and directories** |
| NIC frames, interrupts, DMA rings | **Sockets** |
| Keyboards, mice, displays, GPUs of countless models | **Device files, input events, windows** |
| Dozens of different disk and NIC models | **One uniform interface** (drivers hide the differences) |

> [!tip] The hotel analogy
> The OS is a **hotel manager** (resource manager: allocates rooms = RAM, schedules the cleaning staff = CPU, enforces rules = protection) *and* a **concierge** (abstraction: you ask for "a taxi to the airport", not how to hail one). Good OS design hides complexity **without** hiding the knobs experts need.

> [!info] Abstraction all the way down
> Abstraction layers repeat everywhere: the **OS abstracts hardware**, the **JVM abstracts the OS** (Java threads, files and sockets look the same on Linux, Windows and macOS: "write once, run anywhere"), and **frameworks abstract the JVM**. Interviewers like candidates who can say *which layer does what*.

### 1.1.3 Where the OS Sits

```mermaid
flowchart TB
    U["Users: people, scripts, other systems"] --> APP["Application programs<br/>browsers, IDEs, databases, your Java services"]
    APP --> LIB["System programs and libraries<br/>shell, compilers, libc, JVM, package manager"]
    LIB --> API["System call interface<br/>(the only door into the kernel)"]
    API --> K["OPERATING SYSTEM KERNEL (Ring 0)<br/>processes, memory, files, devices, network, security"]
    K --> DRV["Device drivers and firmware"]
    DRV --> HW["HARDWARE: CPU, RAM, disk, NIC, GPU"]
```

**Terms people confuse (interviewers notice):**

| Term | What it is | Runs in |
|------|------------|---------|
| **Kernel** | The core of the OS: always in memory, directly controls hardware, enforces protection | Kernel mode (Ring 0) |
| **Shell** | A program that lets you issue commands: a CLI (`bash`, `zsh`, PowerShell) or a GUI "shell" (Finder, Explorer). Just a *user program*; replaceable | User mode |
| **System programs / utilities** | `ls`, `ps`, `mount`, `systemd`, the installer, the package manager | User mode |
| **Libraries** | `libc` wraps system calls; the JVM provides Java's runtime | User mode |
| **Distribution / "the OS" as sold** | Linux **distribution** (Ubuntu, Fedora) = Linux **kernel** + GNU userland + init system + package manager + desktop. "Linux" strictly means the **kernel** | Both |

> [!warning] Common Trap
> "The GUI is the OS" and "the shell is part of the kernel" are both wrong. The **kernel** is the privileged core; the shell and GUI are ordinary user-space programs. You can swap `bash` for `zsh` without touching the kernel, and servers run happily with no GUI at all.

### 1.1.4 Core Goals: Convenience vs. Efficiency

| Goal | Meaning | Tension |
|------|---------|---------|
| **Convenience** | Make the computer easy to use and program | Abstractions cost CPU cycles, memory and syscalls |
| **Efficiency** | Use hardware resources well (high utilization and throughput) | Pushes toward complexity, tuning, and exposing hardware |
| **Protection and security** | One program must not harm another or the system | Checks and isolation add overhead |
| **Fairness** | Everyone gets a reasonable share | Reduces peak throughput for the busiest job |
| **Reliability** | Keep running, recover from faults | Redundancy, journaling, checks cost performance |
| **Portability and extensibility** | Run on many machines; add new devices and features | Layers and interfaces add indirection |

**Examples of the trade-off in real systems:**
- **Virtual memory** is a big convenience (private address spaces) that costs page tables, TLB misses and page faults (Chapter 6).
- **Time-sharing** makes machines interactive (convenience) but wastes some CPU on context switches (efficiency; Chapter 2).
- **`fsync`** gives durability but is far slower than buffered writes (Chapter 8).
- **HPC and trading systems** often choose raw efficiency: kernel bypass (DPDK), pinned cores, huge pages. **Mobile OSes** choose convenience plus **battery** efficiency.

> [!quote] Interview Gold: mechanism vs. policy
> A key OS design principle is to **separate mechanism (how) from policy (what/when)**. *Mechanism:* the timer interrupt and the context switch. *Policy:* Round Robin vs CFS decides who runs next. *Mechanism:* cgroups. *Policy:* what limits Kubernetes assigns. Separating them lets you change policy without rewriting the kernel (Linux has pluggable I/O schedulers, CPU schedulers per class, and many LSMs).

### 1.1.5 A Very Short History (Why OSes Look the Way They Do)

| Era (approx.) | Hardware | OS idea introduced | Problem it solved |
|---------------|----------|--------------------|-------------------|
| 1940s-early 50s | Vacuum tubes, plugboards | **No OS**: operators loaded programs by hand | (the problem) |
| 1950s | Early mainframes | **Batch monitors**: run queued jobs in sequence | Operator setup time wasted CPU |
| 1960s | Transistors, ICs (IBM OS/360) | **Spooling, multiprogramming**; **time-sharing** (CTSS, Multics) | CPU idle during I/O; users want interactivity |
| 1969-1980s | Minicomputers | **Unix** (Bell Labs; rewritten in C in the early 1970s): small kernel, files, pipes, processes | Portability and simplicity |
| 1980s-1990s | PCs | **MS-DOS, Mac OS, Windows, Linux (1991), Windows NT** | One user, cheap machines, GUIs, protected memory |
| 2000s | Multicore, servers, phones | **SMP kernels, virtualization (Xen, KVM)**, **iOS (2007), Android (2008)** | Parallel hardware; mobility; consolidation |
| 2010s-now | Cloud, containers | **Namespaces and cgroups, Docker (2013), Kubernetes (2014)**, eBPF, `io_uring` | Density, isolation, observability at scale |

```mermaid
flowchart LR
    A["No OS<br/>(manual)"] --> B["Batch<br/>+ Spooling"] --> C["Multiprogramming"] --> D["Time-sharing<br/>(Multitasking)"] --> E["Multiprocessing<br/>(SMP, multicore)"] --> F["Distributed and Cloud<br/>(VMs, containers)"]
    D --> G["Real-time and<br/>Embedded"]
    D --> H["Mobile"]
```

> [!tip] Real-World Scenario: what runs where today
> **Linux** dominates servers and the cloud, all of the TOP500 supercomputers, and (as the kernel under **Android**) billions of phones. **Windows** dominates desktops and enterprise; **macOS/iOS** (XNU kernel) run Apple devices; **RTOSes** (FreeRTOS, VxWorks, QNX) run cars, routers, medical devices and spacecraft. As a backend engineer you will mostly work with Linux, which is why this guide focuses on it.

---

## 1.2 Core Functions of an Operating System

The OS has **five core jobs** (plus supporting services). Every later chapter dives into one.

```mermaid
flowchart LR
    OS(("Operating<br/>System"))
    OS --> PM["1. Process management<br/>create, schedule, synchronize,<br/>terminate: Ch 2-5"]
    OS --> MM["2. Memory management<br/>allocate, protect, virtual memory:<br/>Ch 6-7"]
    OS --> FS["3. File system management<br/>files, directories, persistence:<br/>Ch 8"]
    OS --> IO["4. Device and I/O management<br/>drivers, interrupts, DMA, buffering:<br/>Ch 1 and 8"]
    OS --> SEC["5. Security and protection<br/>modes, permissions, isolation:<br/>Ch 1, 6, 9"]
    OS --> EX["Supporting: networking, shell/UI,<br/>IPC, error handling, accounting"]
```

| # | Function | What the OS does | Key mechanisms | Real-world example (Linux/JVM) |
|---|----------|------------------|----------------|--------------------------------|
| 1 | **Process management** | Creates and terminates processes/threads, **schedules** the CPU, provides **synchronization** and **IPC**, handles **deadlocks** | PCB, run queues, context switch, `fork/exec/clone`, locks, `futex` | `Thread.start()` becomes a `clone` syscall; CFS/EEVDF picks who runs |
| 2 | **Memory management** | Tracks who owns which memory, **allocates and frees** it, gives each process a **private virtual address space**, **protects** it, moves pages between RAM and disk | MMU, page tables, TLB, demand paging, swap, page replacement | `-Xmx` heap is `mmap`'d; OOM killer when RAM runs out |
| 3 | **File system management** | Names, stores, organizes and retrieves data **persistently**; manages free space, metadata, permissions; keeps data consistent after crashes | Inodes, directories, page cache, journaling, VFS | `Files.readAllBytes` becomes `open/read`; ext4 journal |
| 4 | **Device / I/O management** | Hides device differences behind drivers; handles **interrupts**, **DMA**, buffering, caching, spooling, and **queues** requests | Drivers, interrupt handlers, I/O schedulers, `epoll` | NIC interrupt wakes your socket read; `/dev/nvme0n1` |
| 5 | **Security and protection** | **Authenticates** users, **authorizes** access (permissions, capabilities), **isolates** processes and enforces **user/kernel mode**, **audits** | Mode bit, page-table permission bits, UID/GID, ACLs, seccomp, SELinux | `chmod 600 key.pem`; containers use namespaces + capabilities |
| + | **Networking** | Implements protocol stacks (TCP/IP), sockets, routing, firewalling | Socket layer, `netfilter`, NAPI | Java `Socket` becomes the kernel TCP stack |
| + | **User interface (shell / GUI)** | Lets humans and scripts drive the machine | `bash`, window system | Terminal + SSH |
| + | **Error detection and handling** | Detects hardware/software faults and responds (retry, kill, log, panic) | Exceptions, MCE, watchdogs | `SIGSEGV`, `dmesg` |
| + | **Accounting** | Tracks resource use per user/process/cgroup | `rusage`, `/proc`, cgroup stats | `top`, `docker stats` |

**Protection vs. security (a small but common distinction):** **Protection** is the *internal* mechanism that controls access of processes to resources (modes, permissions, memory isolation). **Security** is the *broader* goal of defending the system from internal and external attackers (authentication, encryption, firewalls, patching).

### One Command Touches All Five Functions: `cat notes.txt`

```mermaid
flowchart TD
    A["Shell forks and execs /bin/cat<br/>PROCESS MGMT: new process, scheduled on a CPU"] --> B["Kernel maps cat's code and libraries lazily;<br/>first touches cause page faults<br/>MEMORY MGMT: virtual memory, demand paging"]
    B --> C["open('notes.txt'): path lookup through directories to an inode<br/>FILE SYSTEM MGMT"]
    C --> D["Permission check: may this user read it?<br/>SECURITY AND PROTECTION"]
    D --> E["read(): data not in page cache, so the disk driver queues a request;<br/>DMA copies data into RAM, interrupt signals completion<br/>DEVICE AND I/O MGMT"]
    E --> F["write(1, ...): output goes to the terminal device<br/>I/O MGMT again; the process exits and the parent reaps it"]
```

---

## 1.3 Types of Operating Systems

### 1.3.1 How to Classify

OSes are grouped by **what they optimize for**, which depends on the **hardware** and the **users**: how many users/programs at once, whether the system is **interactive**, whether **deadlines** matter, whether it spans **one machine or many**, and how **resource-constrained** the device is.

```mermaid
flowchart TD
    A["Types of Operating Systems"] --> B["By job handling:<br/>Batch, Multiprogramming,<br/>Multitasking (Time-sharing)"]
    A --> C["By hardware:<br/>Multiprocessing (SMP / AMP)"]
    A --> D["By machines:<br/>Network OS vs Distributed OS"]
    A --> E["By timing guarantee:<br/>Hard / Firm / Soft Real-Time"]
    A --> F["By device class:<br/>Embedded, Mobile,<br/>Desktop, Server / Cloud"]
```

### 1.3.2 Batch Operating Systems and Spooling

**Idea.** Users prepare **jobs** offline (punched cards or tape, later files). An operator groups **similar jobs into batches** and feeds them to the computer. A resident **monitor** runs each job to completion, one after another, **with no user interaction** while it runs.

**Why it existed.** Computers were extremely expensive; loading a program by hand wasted precious CPU time. Batching amortized setup.

| Pros | Cons |
|------|------|
| High throughput for large non-interactive work | **No interactivity** (long turnaround; you wait for the whole batch) |
| Efficient use of an expensive machine | **CPU idle during I/O**: card readers and printers are thousands of times slower than the CPU |
| Simple to implement | One bug can stall the queue; hard to debug; **no priority** or fairness |

**[[Spooling]] (Simultaneous Peripheral Operations On-Line).** To stop the CPU waiting for slow devices, use **disk as a huge buffer**: input is first copied from cards/tape to a disk **input spool**; jobs read from there; output goes to an **output spool** on disk and a separate process prints it later. The CPU, reader and printer now all work **at the same time**, and jobs on disk can be **chosen in any order** (the seed of job scheduling and multiprogramming).

```mermaid
flowchart LR
    CR["Card reader / input device<br/>(slow)"] -- "read ahead" --> IS["INPUT SPOOL on disk"]
    IS --> CPU["CPU runs job"]
    CPU --> OS2["OUTPUT SPOOL on disk"]
    OS2 -- "print when printer is free" --> PR["Printer / output device<br/>(slow)"]
```

> [!tip] Real-World Scenario: batch and spooling today
> Batch is alive as **job schedulers and pipelines**: IBM mainframe **z/OS** runs batch work via **JCL**; HPC clusters use **Slurm**; the cloud has **AWS Batch**, Kubernetes **Jobs/CronJobs**, nightly **ETL**, and Spark/Hadoop jobs. **Spooling** survives in **print spoolers (CUPS)**, **mail queues** (Postfix), and the general pattern of **decoupling slow producers from consumers with a durable queue** (Kafka, SQS): Chapter 4's producer-consumer at system scale.

### 1.3.3 Multiprogramming vs. Multitasking vs. Multiprocessing (vs. Multithreading)

These four "multi-" words are a classic interview trap. They answer **different questions**:

| Term | Core idea | CPUs needed | Switching trigger | Goal | Interactive? |
|------|-----------|-------------|-------------------|------|--------------|
| **[[Multiprogramming]]** | **Several programs kept in memory at once**; when one waits for I/O, the CPU switches to another | 1 | Program **blocks on I/O** or ends (no time limit) | **Maximize CPU utilization** | Not necessarily |
| **Multitasking / [[Time-Sharing]]** | Multiprogramming plus a **timer-driven time slice**: the OS **preempts** a running task and rotates through all of them | 1 (or more) | **Timer interrupt** (quantum expires) **or** I/O | **Minimize response time**; interactivity | **Yes** |
| **Multiprocessing** | **Two or more CPUs/cores** execute instructions **truly in parallel** | **2 or more** | n/a (parallel hardware) | **Throughput, parallelism, reliability** | Yes |
| **Multithreading** | **Several threads within one process** share its address space (Chapter 2) | 1 or more | Scheduler | Concurrency inside an app | Yes |

**Multiprogramming dry run: why overlapping I/O with compute works.** Two identical jobs, each: **2 units CPU, 3 units I/O, 2 units CPU** (assume independent I/O devices).

*Uniprogramming: one job at a time, CPU idles during each I/O wait:*

```mermaid
gantt
    title Single-programming: total 14 units, CPU busy 8/14 = 57%
    dateFormat X
    axisFormat %s
    section CPU
    Job A compute :a1, 0, 2
    CPU IDLE :crit, i1, 2, 5
    Job A compute :a2, 5, 7
    Job B compute :b1, 7, 9
    CPU IDLE :crit, i2, 9, 12
    Job B compute :b2, 12, 14
    section I/O
    Job A I/O :io1, 2, 5
    Job B I/O :io2, 9, 12
```

*Multiprogramming: while A waits for I/O, the CPU runs B:*

```mermaid
gantt
    title Multiprogramming: total 9 units, CPU busy 8/9 = 89%
    dateFormat X
    axisFormat %s
    section CPU
    Job A compute :a1, 0, 2
    Job B compute :b1, 2, 4
    CPU idle :crit, i1, 4, 5
    Job A compute :a2, 5, 7
    Job B compute :b2, 7, 9
    section I/O
    Job A I/O :io1, 2, 5
    Job B I/O :io2, 4, 7
```

The same work finishes in **9 units instead of 14**, with CPU utilization rising from **57% to 89%**.

**The probabilistic model.** If each process spends a fraction **p** of its time waiting for I/O and there are **n** processes in memory (the **degree of multiprogramming**), then (assuming independence) the chance that *all* are waiting is `p^n`, so **CPU utilization = 1 - p^n**.

| Degree n | p = 0.8 (I/O-heavy): utilization |
|----------|----------------------------------|
| 1 | 1 - 0.8 = **20%** |
| 2 | 1 - 0.64 = **36%** |
| 4 | 1 - 0.41 = **59%** |
| 10 | 1 - 0.107 = **89%** |

More programs in memory means better utilization, with **diminishing returns** and a **memory cost** (limited by RAM: Chapter 6; push too far and you get **thrashing**).

**Multiprocessing flavors:**

| Flavor | Meaning | Example |
|--------|---------|---------|
| **SMP (Symmetric)** | All CPUs are **peers**, share memory and I/O, and run **one copy of the kernel**; any CPU can run any task | Linux, Windows, macOS on multicore PCs and servers |
| **AMP (Asymmetric)** | CPUs have **different roles**: a master runs the OS; others run assigned tasks (or each runs its own OS) | Embedded SoCs: a Cortex-A core runs Linux while a Cortex-M core runs an RTOS |
| **NUMA** | Memory is **closer to some CPUs than others** (multi-socket servers); OS must place threads near their data (Chapter 6 case) | Dual-socket Xeon/EPYC servers |
| **Heterogeneous (big.LITTLE)** | Fast and efficient cores in one chip; scheduler is **energy-aware** | Phones, Apple Silicon |

> [!warning] Common Trap
> "Multitasking and multiprogramming are the same." Multiprogramming switches **only when a program must wait** (to keep the CPU busy). Multitasking adds **preemption by a timer** so *every* task makes visible progress (for responsiveness). Also, you can multitask on **one** core; **multiprocessing** needs **more than one**. Concurrency (interleaving) is not parallelism (simultaneous).

### 1.3.4 Network OS vs. Distributed OS

| | **Network Operating System (NOS)** | **Distributed Operating System (DOS)** |
|---|------------------------------------|---------------------------------------|
| Idea | Each computer runs its **own full OS** and is **aware of the network**; machines offer services to each other | A set of independent computers appears to the user as **one single coherent system** (**single system image**) |
| User awareness | **Explicit**: you `ssh` to a host, mount a share, choose the server | **Transparent**: the OS decides where a process runs and where data lives |
| Transparency | Low | **High**: location, migration, replication, concurrency, failure transparency |
| Coupling | Loose | Tight (global resource management, global scheduler) |
| Failure handling | Each node handles its own; shared services may be single points of failure | Designed to **tolerate node failures** transparently |
| Examples | Windows Server (domains, file/print sharing), Linux with **NFS/SMB/SSH**, Novell NetWare (historical) | Research systems: **Amoeba, Plan 9, Sprite**, LOCUS. Modern **approximations**: **Kubernetes** (the "datacenter OS" idea), Google **Borg**, Apache **Mesos**, Hadoop **YARN** (these are cluster managers *on top of* per-node OSes, not true single-system-image kernels) |

```mermaid
flowchart LR
    subgraph NOS["Network OS: separate OSes, explicit access"]
        direction TB
        C1["Client A<br/>(own OS)"] -- "ssh / mount / HTTP" --> SV["Server<br/>(own OS, file/print service)"]
        C2["Client B<br/>(own OS)"] -- "ssh / mount / HTTP" --> SV
    end
    subgraph DOS["Distributed OS: one logical system"]
        direction TB
        U["User sees ONE machine"] --> G["Global OS layer<br/>placement, scheduling, naming, replication"]
        G --> N1["Node 1"]
        G --> N2["Node 2"]
        G --> N3["Node 3"]
    end
```

> [!info] Two meanings of "network OS"
> In **networking** (routers and switches), a "network operating system" means the OS *of a network device* (Cisco IOS, Juniper Junos, Arista EOS, SONiC). In **OS textbooks**, it means the server-and-clients model above. Clarify which one an interviewer means.

> [!tip] Real-World Scenario: why true distributed OSes never took over
> Making *everything* transparent is expensive and sometimes dangerous (hiding network latency and partial failure is the classic "fallacies of distributed computing" trap). The industry instead runs **standard per-node OSes (Linux)** plus **distributed middleware** (Kubernetes, databases, Kafka) that exposes failure semantics deliberately. That's the bridge from this guide to your **HLD** vault.

### 1.3.5 [[Real-Time OS (RTOS)]]

A **real-time system's correctness depends on both the *result* and the *time* at which it is produced.** A right answer delivered late is a **wrong** answer. The key property is **determinism** (bounded latency and low **jitter**), *not* raw speed.

| Class | Missing a deadline means | Examples | Typical OS |
|-------|--------------------------|----------|------------|
| **Hard real-time** | **Catastrophic failure**: harm to life or the mission; deadlines must **never** be missed | **Pacemakers**, airbag controllers, ABS brakes, **avionics/flight control**, industrial robots, nuclear plant control | VxWorks, QNX, INTEGRITY, RTEMS, FreeRTOS/Zephyr on microcontrollers |
| **Firm real-time** | The result becomes **useless** after the deadline, but there's **no catastrophe**; occasional misses tolerated | Video-conferencing frames, some trading/sensor feeds, a late frame is **dropped** | RTOS or tuned Linux |
| **Soft real-time** | A late result still has value but **quality degrades** | **Video/audio streaming**, online gaming, VoIP, interactive UIs | General-purpose OS with priorities (Linux, Windows, Android) |

**What makes an OS "real-time":**
- **Priority-based preemptive scheduling** with a **provably bounded** worst case (Rate Monotonic, **EDF**; Chapter 3).
- **Bounded interrupt and scheduling latency**; a small, predictable kernel; **no unbounded delays** from locks (**priority inheritance**: the Mars Pathfinder lesson in Chapter 3).
- **Deterministic memory**: avoid page faults and unbounded allocators (lock memory, pre-allocate pools); often **no virtual memory** at all on microcontrollers.
- Analysis of **WCET** (worst-case execution time) and **schedulability**.

**Dry run: a hard real-time schedule under Rate Monotonic.** Task T1 (period 4, run time 1) and T2 (period 6, run time 2). T1 has the shorter period so higher priority. CPU utilization = 1/4 + 2/6 = **0.58**, below the RM bound for two tasks (about 0.83), so it is **guaranteed schedulable**:

```mermaid
gantt
    title Rate Monotonic schedule (T1: period 4, C=1; T2: period 6, C=2)
    dateFormat X
    axisFormat %s
    section T1 (high priority)
    T1 job 1 :t1a, 0, 1
    T1 job 2 :t1b, 4, 5
    T1 job 3 :t1c, 8, 9
    section T2 (lower priority)
    T2 job 1 (deadline 6) :t2a, 1, 3
    T2 job 2 (deadline 12) :t2b, 6, 8
```

Every job finishes before its deadline (T2 job 1 at time 3 versus deadline 6; job 2 at time 8 versus deadline 12), and we could **prove** it before shipping. A general-purpose scheduler such as CFS gives **no such proof**.

> [!tip] Real-World Scenario: is Linux a real-time OS?
> Not by default: Linux optimizes for throughput and fairness, with unbounded worst-case latencies. It is fine for **soft real-time** (audio, video). For tighter bounds there are **`SCHED_FIFO`/`SCHED_DEADLINE`**, isolated cores and the **`PREEMPT_RT`** patchset, which was merged into mainline Linux in **version 6.12** (late 2024), making the kernel fully preemptible. True **hard real-time** safety systems still use certified RTOSes or dedicated microcontrollers. Real-time is also a **design discipline** for *applications*: avoid GC pauses, page faults and blocking calls on the critical path (why trading firms tune JVMs and pin threads).

### 1.3.6 Embedded and Mobile Operating Systems

**Embedded OS**: runs inside a **dedicated device** (router, TV, car ECU, washing machine, IoT sensor) with a **fixed purpose**, tight **resource limits** (KBs to MBs of RAM, slow CPU, often **no MMU**, flash storage), **no user installs**, and strong needs for **reliability, low power and fast boot**. Often an **RTOS** or **bare-metal loop**, or a trimmed **embedded Linux** (Yocto, OpenWrt). Typical extras: **watchdog timers** (hardware reset if the software hangs: connects to Section 1.7) and **OTA updates**.

**Mobile OS** (Android, iOS): a full multi-process, protected OS built around **battery**, **touch/sensors/radios**, **app sandboxing**, and **strict memory** limits.

```mermaid
flowchart TB
    APPS["Apps (Java/Kotlin, Swift) each in its own sandbox process"] --> FWK["Application framework / runtime<br/>(Android: ART + system services, iOS: Cocoa Touch)"]
    FWK --> HAL["Native libraries and Hardware Abstraction Layer"]
    HAL --> KERN["Kernel: Android = Linux, iOS = XNU (Mach + BSD)"]
    KERN --> HWM["SoC: CPU big.LITTLE, GPU, modem, sensors, secure enclave / TEE"]
```

| Mobile design point | How it works |
|---------------------|--------------|
| **App sandbox** | Each Android app runs as its **own Linux UID** in its own process with SELinux policy; iOS uses entitlements and a sandbox profile. Apps talk through **Binder** (Android) or XPC (iOS) IPC |
| **Memory pressure** | No big swap disk. **Android** uses compressed **zRAM** and the **low-memory killer (`lmkd`)** to kill background apps; **iOS** compresses memory and **`jetsam`** kills background apps. Apps must save state because they can be killed at any time |
| **Power management** | Aggressive **suspend** between events (Section 1.7), **wakelocks**, Doze/App Standby, scheduler aware of big.LITTLE cores |
| **App lifecycle** | Foreground, background, suspended, killed, with callbacks (`onPause`, `applicationWillResignActive`) |
| **Security** | Secure boot chain, hardware keystore/**Secure Enclave/TrustZone**, permission prompts, verified boot |

### 1.3.7 Other Categories (Quick Reference)

| Type | Notes | Examples |
|------|-------|----------|
| **Desktop / workstation** | Interactive, GUI, single primary user | Windows, macOS, Ubuntu Desktop |
| **Server / cloud** | Many users and services, headless, uptime and throughput | RHEL, Ubuntu Server, Windows Server, Amazon Linux |
| **Container-optimized host** | Minimal immutable OS that only runs a container runtime | Flatcar, Bottlerocket, Google COS |
| **Hypervisor (thin OS)** | Runs VMs instead of apps (Chapter 9) | VMware ESXi, Xen, KVM host |
| **Single-user vs multi-user** | Multi-user needs accounts, quotas, isolation | DOS (single) vs Unix (multi) |

### 1.3.8 Master Comparison Table

| Type | Key characteristic | Interaction | Primary goal | Scheduling style | Pros | Cons | Real-world examples |
|------|--------------------|-------------|--------------|------------------|------|------|---------------------|
| **Batch** | Jobs grouped and run in sequence, no interaction | None while running | **Throughput** | FCFS-like queue | Efficient for bulk work | Long turnaround, CPU idle on I/O | Early IBM mainframes; today z/OS JCL, Slurm, AWS Batch, cron/ETL |
| **Multiprogramming** | Many jobs in memory; switch on I/O wait | Limited | **CPU utilization** | Non-preemptive on I/O | Better utilization | Needs memory management and protection; no responsiveness guarantee | OS/360-era systems |
| **Multitasking (Time-sharing)** | Time slices + preemption | **Interactive** | **Response time** | Round robin, MLFQ, CFS | Responsive, fair | Context-switch overhead | Linux, Windows, macOS, Unix |
| **Multiprocessing** | Multiple CPUs/cores in parallel | Yes | **Throughput, reliability** | Per-CPU run queues + load balancing | Real parallelism | Synchronization, cache coherence, NUMA | Every modern server/phone |
| **Network OS** | Separate OSes, explicit remote access | Yes | **Resource sharing** | Local per machine | Simple, flexible | Not transparent; server as bottleneck | Windows Server, Linux + NFS/SSH |
| **Distributed OS** | Many machines as one system | Yes | **Transparency, scalability, fault tolerance** | Global placement | Scales, resilient | Hard to build; latency and partial-failure issues | Amoeba, Plan 9 (research); Kubernetes/Borg as approximations |
| **Hard real-time** | Deadlines never missed | Sensors/actuators | **Determinism** | Fixed priority (RM) / EDF | Predictable | Low flexibility, costly certification, limited features | VxWorks, QNX in avionics, pacemakers |
| **Soft real-time** | Deadlines mostly met | Media/UI | **Smooth quality** | Priority + RR | Flexible | No guarantees | Linux, Android audio/video |
| **Embedded** | Fixed-purpose device | Minimal | **Reliability, low footprint** | Priority-based or bare-metal | Tiny, cheap | Not general-purpose | FreeRTOS, Zephyr, OpenWrt, car ECUs |
| **Mobile** | Battery, sensors, sandbox | Touch | **Battery + UX** | Energy-aware, priority classes | Secure, efficient | Strict resource policing | Android, iOS |

> [!quote] Interview Gold
> When asked "types of OS", don't recite a list. Give the **organizing principle**: *each type exists because a hardware or usage constraint changed what to optimize* (CPU idle during I/O gave multiprogramming; the need for interactivity gave time-sharing; multicore gave multiprocessing; deadlines gave RTOS; batteries gave mobile OSes; many machines gave distributed systems). Then give one real example per type.

---

## 1.4 How Software Actually Runs on Hardware

### 1.4.1 Core Concept and Intuition

A computer is, at its heart, **three things connected by wires**:

1. **CPU** (Central Processing Unit): the only component that *computes*. It does one tiny, dumb thing at a time: add, compare, move a number, jump to another instruction. It just does this *billions of times per second*.
2. **RAM** (main memory): a huge array of numbered byte slots (the number is the **address**). It holds both your **instructions** and your **data**. It is volatile (loses content on power-off).
3. **Bus / interconnect**: the wires that carry addresses, data and control signals between CPU, RAM and devices.

The design that stores *program and data in the same memory* is called the **Von Neumann architecture**. Its profound consequence: **a program is just data that the CPU is told to treat as instructions**. That is why a compiler's output (a file of bytes) can be *loaded into RAM and run*, and also why buffer-overflow attacks exist (attacker data tricked into being executed).

> [!info] Under the Hood: what is an "instruction" physically?
> An instruction is a short bit pattern (for x86-64 it is 1 to 15 bytes; for ARM64 it is a fixed 4 bytes). Example: on x86-64 the bytes `48 01 D8` mean `ADD RAX, RBX` ("add the value in register RBX into register RAX"). The CPU's decode circuitry is literally a set of logic gates that look at those bits and switch on the right wires to the adder, registers and so on. There is no magic: **software is a sequence of bit patterns that steer electricity**.

#### The System Bus: Three Sets of Wires

The CPU, RAM and devices communicate over a **bus**: conceptually three groups of signals.

| Bus | Direction | Carries | Example and consequence |
|-----|-----------|---------|-------------------------|
| **Address bus** | CPU to memory/devices (one-way) | *Which* location is being accessed | A 32-bit address bus can name `2^32` bytes = **4 GB** (why 32-bit systems cap at 4 GB); x86-64 CPUs implement about 46-52 physical address bits |
| **Data bus** | **Both ways** | The *value* being read or written | A DDR memory channel is **64 bits wide**; a burst of 8 transfers moves a **64-byte cache line** in one go (why cache lines are 64 B) |
| **Control bus** | Both ways | Read vs write, clocks, **interrupt request lines**, bus-grant signals for **DMA**, reset | How the CPU tells RAM "this is a read" and how a device says "I need attention" (Section 1.9) |

Modern machines have replaced the single shared parallel bus with **fast point-to-point links**: an **integrated memory controller** with DDR channels, **PCIe** lanes to GPUs, NVMe SSDs and NICs, a link to the **chipset/PCH** for slower I/O, and **inter-socket links** (Intel UPI, AMD Infinity Fabric) on multi-socket servers (the origin of NUMA, Chapter 6).

```mermaid
flowchart LR
    CPU["CPU cores + caches<br/>(integrated memory controller)"] -- "DDR channels:<br/>address + data" --> DRAM["DRAM"]
    CPU -- "PCIe lanes" --> GPU["GPU"]
    CPU -- "PCIe lanes" --> NVME["NVMe SSD"]
    CPU -- "PCIe / DMI link" --> PCH["Chipset / I/O hub"]
    PCH --> NIC["NIC, USB, SATA, ..."]
```

> [!info] Under the Hood: how the CPU "talks to a device"
> Devices expose **registers** that the CPU reaches by ordinary load/store instructions to special addresses (**memory-mapped I/O (MMIO)**) or via special `IN`/`OUT` instructions (**port I/O**, x86 only; a *privileged* instruction: Section 1.8). A driver writing to a NIC's "doorbell" register is just a store to an address that the bus routes to the device instead of RAM. This is also why **uncached** mappings are used for device registers: a cached read could return stale device state.


### 1.4.2 From Java Source to Electrons

```mermaid
flowchart LR
    S["Java source<br/>int c = a + b;"] --> J["javac"]
    J --> B["Bytecode<br/>iload a, iload b, iadd, istore c"]
    B --> JVM["JVM interpreter<br/>then JIT compiler (C1/C2)"]
    JVM --> M["Machine code<br/>ADD EAX, EBX"]
    M --> CPU["CPU executes:<br/>fetch, decode, execute"]
```

- `javac` produces **bytecode** (platform-neutral).
- The **JVM** first interprets bytecode, then the **JIT** compiles hot methods into native machine code for *your* CPU.
- That machine code sits in RAM. The CPU fetches it instruction by instruction. **The OS is not involved in each instruction.** The OS only steps in for special events: system calls, interrupts, page faults and exceptions.

> [!warning] Common Trap
> Many candidates think "the OS runs my program instruction by instruction". **False.** Once the OS has set up the process and jumped to your code, the CPU runs your instructions *directly at full hardware speed*. The kernel only regains control on **events** (timer tick, syscall, fault, device interrupt). This is called **limited direct execution** and it is the foundation of both performance and protection.

### 1.4.3 The Memory Hierarchy (Why Cache Matters More Than You Think)

The CPU is *vastly* faster than RAM, so hardware inserts layers of small, fast memory (**caches**) in between.

```mermaid
flowchart TB
    R["Registers<br/>~0.3 ns, a few hundred bytes"]
    L1["L1 cache<br/>~1 ns, 32-64 KB per core"]
    L2["L2 cache<br/>~3-4 ns, 256 KB - 2 MB per core"]
    L3["L3 cache<br/>~10-20 ns, shared, many MB"]
    RAM["RAM (DRAM)<br/>~60-100 ns, GBs"]
    SSD["NVMe SSD<br/>~10-100 microseconds"]
    HDD["HDD<br/>~5-10 milliseconds"]
    NET["Network (same datacenter)<br/>~0.5 ms, cross-continent ~150 ms"]
    R --> L1 --> L2 --> L3 --> RAM --> SSD --> HDD --> NET
```

**Human-scale analogy** (scale 1 ns = 1 second):

| Operation | Approx. real time | If 1 ns were 1 second |
|-----------|-------------------|-----------------------|
| L1 cache hit | ~1 ns | 1 second |
| L2 cache hit | ~4 ns | 4 seconds |
| L3 cache hit | ~15 ns | 15 seconds |
| RAM access | ~80 ns | ~1.9 minutes |
| NVMe SSD read | ~50 microseconds | ~14 hours |
| HDD seek | ~8 ms | ~3 months |
| Cross-continent round trip | ~150 ms | ~5 years |

> [!info] Under the Hood: cache lines
> Memory moves between RAM and cache in **cache lines** (64 bytes on x86 and most ARM chips). Reading one `int` pulls its 63 neighbors for free. That is why iterating an `int[]` (contiguous) is dramatically faster than traversing a `LinkedList<Integer>` (nodes scattered across the heap): the array uses every byte of each cache line; the list wastes them and triggers cache misses.

> [!tip] Real-World Scenario: False Sharing
> Two Java threads update two *different* `long` counters that happen to sit in the **same 64-byte cache line**. Each write invalidates the other core's copy of that line, so the line ping-pongs between cores and throughput collapses (often 5-10x slower) even though there is *no logical sharing*. Fixes: pad fields, or use `@jdk.internal.vm.annotation.Contended` (used inside `LongAdder`'s `Cell` and `ConcurrentHashMap` counters). This is a classic "senior" interview probe and it is purely a hardware/OS-boundary concept.

### 1.4.4 The Fetch-Decode-Execute Cycle

Every instruction the CPU ever runs goes through this loop:

```mermaid
flowchart TD
    F["FETCH<br/>Read instruction at address in PC from memory/I-cache<br/>Place it in the Instruction Register (IR)"] --> I["INCREMENT PC<br/>PC = PC + instruction length"]
    I --> D["DECODE<br/>Control unit interprets the opcode<br/>and finds operands"]
    D --> E["EXECUTE<br/>ALU computes, or memory is accessed,<br/>or PC is changed by a jump"]
    E --> W["WRITE-BACK<br/>Store result into a register or memory"]
    W --> C{"Pending interrupt?"}
    C -- "No" --> F
    C -- "Yes" --> H["Save state, jump to interrupt handler<br/>(kernel takes control)"]
    H --> F
```

Note the diamond at the bottom: **between instructions, the CPU checks for interrupts.** This single check is the hook through which the OS regains control of the machine (see 1.9).

**Worked example: `c = a + b` at the machine level** (simplified x86-64 style assembly):

| Step | Instruction | What the hardware does |
|------|-------------|------------------------|
| 1 | `MOV RAX, [a]` | Fetch instruction. Execute: read memory at address of `a` (via cache), put value in register RAX |
| 2 | `ADD RAX, [b]` | Read `b` from memory, ALU adds to RAX |
| 3 | `MOV [c], RAX` | Write RAX into memory location `c` |
| 4 | `JMP next` | Set PC to the address of the next instruction |

> [!info] Under the Hood: modern CPUs cheat (safely)
> Real CPUs do not run one instruction at a time. They use:
> - **Pipelining**: while instruction N executes, N+1 is decoded and N+2 is fetched.
> - **Superscalar and out-of-order execution**: several instructions per cycle, reordered to hide memory delays.
> - **Branch prediction and speculation**: guess which way an `if` goes and run ahead.
>
> The illusion of "one instruction after another" is preserved architecturally. But **speculation leaked secrets** in 2018 (Spectre and Meltdown), which forced OS-level fixes (see Section 1.11).

### 1.4.5 Clock, Cores, Hyper-Threading

- The **clock** (for example 3.5 GHz) ticks 3.5 billion times per second; simple instructions take about 1 cycle (~0.3 ns), though a cache-missing load can stall for hundreds of cycles.
- A **core** is an independent execution engine with its own registers and L1/L2 caches. A 16-core CPU can run 16 instruction streams *truly in parallel*.
- **SMT / Hyper-Threading** presents 2 *logical* CPUs per physical core by sharing execution units. The OS sees `nproc` logical CPUs. (Java's `Runtime.getRuntime().availableProcessors()` returns logical CPUs, or the cgroup CPU limit inside a container.)

> [!quote] Interview Gold
> **Concurrency** = many tasks making progress by interleaving (possible on 1 core). **Parallelism** = many tasks executing at the *same instant* (needs multiple cores). The OS provides concurrency via scheduling and enables parallelism via multi-core.

---

## 1.5 CPU Internals: Registers, PC, IR, SP

### 1.5.1 Why Registers Exist

Even L1 cache takes ~4 cycles. An ALU needs its operands *immediately* (in under one cycle). So the CPU contains a tiny set of storage cells wired **directly** into the ALU: **[[Registers]]**. They are the fastest memory in the machine and the only place where arithmetic actually happens (on x86 you can write `ADD [mem], 5`, but internally the CPU loads into a temporary register first).

> [!info] Under the Hood
> Registers are built from flip-flops (about 6 transistors per bit as SRAM-like cells) placed physically next to the execution units. No address lookup is needed; the instruction encodes *which* register in a few bits (x86-64 has 16 general-purpose registers, so 4 bits). That is the whole trick: **no addressing, no cache lookup, no waiting.**

### 1.5.2 The Registers That Matter to an OS Engineer

| Register (x86-64 name) | Role | Why the OS cares |
|------------------------|------|------------------|
| **[[Program Counter (PC)]]** (`RIP`) | Address of the **next instruction** to fetch | Saved/restored on every [[Context Switching]]; overwriting it = hijacking control flow (ROP attacks) |
| **[[Instruction Register (IR)]]** | Holds the instruction currently being decoded | Internal to the CPU; not directly programmer-visible. Part of the pipeline, never saved by the OS |
| **[[Stack Pointer (SP)]]** (`RSP`) | Address of the **top of the current stack** | Each thread has its own stack, so each has its own saved RSP. Switching threads = switching RSP |
| **Base/Frame Pointer** (`RBP`) | Anchors the current function's stack frame | Used by debuggers and profilers to walk stack traces |
| **General-purpose** (`RAX, RBX, RCX, RDX, RSI, RDI, R8-R15`) | Operands, results, function arguments | Saved on context switch and on syscall entry |
| **Flags** (`RFLAGS`) | Zero, carry, sign, overflow flags, **interrupt-enable bit** | Kernel toggles the interrupt flag (`cli`/`sti`) to protect critical kernel code |
| **Control registers** (`CR0, CR2, CR3, CR4`) | Paging on/off, **CR3 = physical address of the current page table**, CR2 = faulting address | **CR3 switch = address-space switch** between processes (Chapter 6) |
| **Segment registers** (`FS`, `GS`) | Base pointers for thread-local data | Linux uses `FS` for thread-local storage (TLS); kernel uses `GS` for per-CPU data |
| **MSRs** (model-specific) | CPU configuration | `LSTAR` holds the syscall entry address (Section 1.9) |

### 1.5.3 Why Each One Is Necessary (First Principles)

- **Without a PC**, the CPU would not know *where it is* in the program. Sequential execution is just "PC += length". A jump is just "PC = new address". `if`, `for`, function calls, exceptions: all boil down to *writing the PC*.
- **Without an IR**, the control unit would have nothing stable to decode while the bus fetches the next instruction.
- **Without an SP**, function calls would be impossible. Recursion requires each call to have its *own private* local variables and return address; a stack (LIFO) is the natural structure, and SP tracks its top.

### 1.5.4 The Stack in Action (Function Calls)

When you call `foo(1, 2)`:

1. Arguments go in registers (`RDI`, `RSI` on Linux x86-64) or onto the stack.
2. The `CALL` instruction **pushes the return address** (the next PC value) onto the stack and sets PC to `foo`.
3. `foo` allocates its **stack frame** (`RSP -= frame_size`) for locals.
4. On `RET`, the CPU pops the return address into PC.

```mermaid
flowchart TB
    subgraph Stack["Thread stack, grows toward LOWER addresses"]
        direction TB
        A["main frame<br/>locals of main"]
        B["return address into main"]
        C["foo frame<br/>locals of foo, saved RBP"]
        D["return address into foo"]
        E["bar frame (currently executing)<br/>locals of bar"]
    end
    SP["RSP points here (top)"] -.-> E
    A --> B --> C --> D --> E
```

> [!tip] Real-World Scenario: `StackOverflowError`
> Each Java thread gets a fixed-size stack (default 512 KB to 1 MB on 64-bit Linux, tunable via `-Xss`). Infinite or very deep recursion keeps decrementing RSP until it crosses the **guard page** at the end of the stack; the CPU raises a page-fault exception; the JVM catches it and throws `StackOverflowError`. In C the same event is a `SIGSEGV` crash. **Same hardware mechanism, different runtime reaction.**

> [!warning] Common Trap
> "Is `StackOverflowError` caused by the heap running out?" No. Stack and heap are separate regions. `OutOfMemoryError` concerns the heap; `StackOverflowError` concerns a thread's call stack. A related one: `OutOfMemoryError: unable to create native thread` means the **OS** refused a new thread (per-thread stack memory x thread count exceeded RAM, `ulimit -u`, or cgroup pids limit).

### 1.5.5 What "State of a Running Program" Means

If you froze the CPU right now, the complete state of the running thread is: **all register values (including PC and SP) + the contents of its memory.** That is it. This is why the OS can pause a program by *saving the registers* and later resume it by *reloading them*. That is [[Context Switching]], the subject of Chapter 2.

---

## 1.6 The Boot Process

### 1.6.1 The Chicken-and-Egg Problem

The OS lives on disk. To load it, you need code that can read the disk. But code must be in RAM to run, and RAM is empty at power-on. Solution: a **tiny program in non-volatile flash memory** on the motherboard (the firmware) runs first. It bootstraps a chain of larger and larger programs. Hence the term **"booting"** (from *bootstrapping*, pulling yourself up by your bootstraps).

### 1.6.2 Boot Flowchart

```mermaid
flowchart TD
    P["1. Power on<br/>PSU stabilizes, 'Power Good' signal asserted"] --> R["2. CPU reset<br/>Registers set to defaults<br/>PC = reset vector 0xFFFFFFF0 (x86)<br/>CPU starts in 16-bit real mode"]
    R --> FW["3. Firmware runs from flash (SPI ROM)<br/>BIOS-UEFI"]
    FW --> POST["4. POST: Power-On Self Test<br/>Check CPU, RAM training, init buses and devices<br/>Fail = beep codes / error LEDs"]
    POST --> SEL["5. Select boot device<br/>per boot order / NVRAM entries"]
    SEL --> MODE{"Firmware type?"}
    MODE -- "Legacy BIOS" --> MBR["Read first 512-byte sector (MBR)<br/>signature 0x55AA, load to 0x7C00, jump"]
    MODE -- "UEFI" --> ESP["Read EFI System Partition (FAT32)<br/>Load .efi app (shim, grubx64.efi)<br/>Secure Boot verifies signature"]
    MBR --> BL["6. Bootloader: GRUB<br/>Shows menu, loads kernel image (vmlinuz)<br/>and initramfs into RAM, passes cmdline"]
    ESP --> BL
    BL --> KE["7. Kernel entry<br/>Decompress itself, switch to 64-bit mode,<br/>enable paging, set up interrupt table (IDT)"]
    KE --> KI["8. start_kernel()<br/>Init scheduler, memory manager, drivers,<br/>mount initramfs, create kthreadd (PID 2)"]
    KI --> RF["9. Mount real root filesystem<br/>switch_root from initramfs"]
    RF --> INIT["10. Launch PID 1: systemd<br/>Start services in dependency order"]
    INIT --> TGT["11. Reach target<br/>multi-user.target or graphical.target"]
    TGT --> LOGIN["12. Login prompt / SSH daemon / your app starts"]
```

### 1.6.3 Stage by Stage, Under the Hood

**Stage A: Reset vector.** On power-up the CPU hardware forces the PC to a fixed address (on x86: `0xFFFFFFF0`, just 16 bytes below the 4 GB boundary). The chipset maps the **firmware flash chip** at that address, so the very first instruction fetched comes from firmware, with *no OS, no RAM, no disk*. The first thing the firmware does is initialize the **DRAM controller** ("memory training"), because until then there is no usable RAM at all.

**Stage B: [[BIOS-UEFI|BIOS / UEFI]].**

| Aspect | Legacy BIOS | UEFI |
|--------|-------------|------|
| Era | 1980s | 2000s-present (default on all modern PCs/servers) |
| CPU mode | 16-bit real mode | Switches early to 32/64-bit mode |
| Boot disk layout | **MBR** (max 2 TB disk, 4 primary partitions) | **GPT** (disks up to 9.4 ZB, 128+ partitions) |
| Boot method | Executes 446 bytes of boot code in sector 0 | Loads `.efi` programs from the **ESP** (FAT32 partition) |
| Security | None | **Secure Boot**: firmware verifies each stage's cryptographic signature |
| Extras | Minimal | Network boot (PXE/HTTP boot), drivers, shell, NVRAM variables |

> [!info] Under the Hood: Secure Boot chain of trust
> Firmware (trusted keys burned in) verifies `shim` (signed by Microsoft CA) which verifies `GRUB` which verifies the **kernel** which verifies **kernel modules**. If any signature fails, boot halts. This blocks "bootkit" malware that infects the bootloader. Cloud VMs (AWS Nitro, Azure Trusted Launch) extend this with a **vTPM** and measured boot for attestation.

**Stage C: POST.** Verifies CPU, trains and tests RAM, enumerates PCIe devices (assigns them address ranges), initializes keyboard/storage controllers. Failure produces beep codes or debug LEDs (a server with "memory failure" LED never reaches the OS).

**Stage D: [[Bootloader]] (GRUB2).** Firmware only knows how to load a *small* program. GRUB is that program, and it understands filesystems (ext4, XFS, Btrfs). It lets you choose a kernel, edit kernel parameters (the *command line*), loads `vmlinuz` (compressed kernel) **and** `initramfs` (a tiny temporary root filesystem) into RAM, then jumps to the kernel.

**Stage E: [[Kernel]] initialization.** The kernel:
1. Decompresses itself; switches the CPU to 64-bit long mode and **turns on paging** (the MMU starts translating addresses; see Chapter 6).
2. Builds the **[[Interrupt Descriptor Table]]** (where to jump for each interrupt/exception) and installs the syscall entry point.
3. Initializes the memory allocator, scheduler, timers, and detects hardware (ACPI tables or **Device Tree** on ARM).
4. Runs the **initramfs** `/init`, which loads drivers needed to reach the real root filesystem (for example NVMe, RAID, LVM, encrypted LUKS volumes).
5. Mounts the real root FS, then executes **`/sbin/init`**.

**Stage F: [[Init and systemd]] (PID 1).** The *first user-space process*. It is the ancestor of all other processes. It reads unit files, starts services in parallel based on dependencies (`After=`, `Requires=`), mounts filesystems from `/etc/fstab`, brings up networking, and reaches a **target** (like runlevels).

> [!warning] Common Trap
> "What if PID 1 dies?" The kernel **panics** (`Attempted to kill init!`). PID 1 also has the special duty of **reaping orphaned children** (Chapter 2). This is why in Docker, running your app as PID 1 can leave **zombie processes** behind unless you use an init such as `tini` (`docker run --init`).

### 1.6.4 Boot on Other Platforms (Know the Differences)

| Platform | How it differs |
|----------|----------------|
| **ARM servers / phones / Raspberry Pi** | No BIOS. A **boot ROM** in the chip loads a first-stage loader (for example Trusted Firmware-A, U-Boot), then kernel plus a **Device Tree** describing hardware |
| **Apple Silicon Macs** | Boot ROM, then iBoot, then XNU kernel, with a signed chain of trust |
| **AWS EC2 (Nitro)** | The Nitro hypervisor presents virtual UEFI firmware; the guest kernel boots, then **cloud-init** configures hostname, SSH keys, user-data scripts |
| **Firecracker microVMs (Lambda, Fargate)** | Skip the legacy firmware entirely: the VMM loads the kernel *directly*, booting in roughly 125 ms |
| **Containers (Docker)** | **No boot at all.** They share the host's already-running kernel; starting a container is just creating a process with namespaces and cgroups (Chapter 9). That is why they start in milliseconds |

### 1.6.5 Lab: Observe a Real Boot

```bash
# What the kernel printed while booting (hardware detection, drivers, mounts)
dmesg -T | head -50

# Which firmware booted this machine?  (directory exists only under UEFI)
[ -d /sys/firmware/efi ] && echo "UEFI" || echo "Legacy BIOS"

# The kernel command line GRUB passed
cat /proc/cmdline

# How long did boot take, and which services were slowest?
systemd-analyze
systemd-analyze blame | head -15
systemd-analyze critical-chain

# Everything logged during the current boot
journalctl -b | head -100

# Who is PID 1?
ps -p 1 -o pid,comm,args
```

> [!tip] Real-World Scenario: "Server won't come back after reboot"
> Triage using the boot chain as a checklist: **No POST / no video** means hardware (RAM, PSU). **"No bootable device"** means disk/ESP/boot order/GPT damage. **GRUB prompt (`grub>` or `grub rescue>`)** means the config or kernel path is broken (reinstall with `grub-install`). **Kernel panic: VFS unable to mount root fs** means a missing initramfs driver (classic after a kernel update on LVM or RAID or a new NVMe/ENA driver in the cloud) or wrong `root=` parameter. **Emergency mode** means a bad `/etc/fstab` entry (a missing disk without the `nofail` option blocks boot). Each symptom maps to exactly one stage.

---

## 1.7 System Lifecycle: Shutdown, Reboot, Power States and Crashes

A computer's life is not just "boot, then run". It cycles through **boot, running, sleeping, shutting down, restarting, and (sometimes) crashing**. Each transition has a precise mechanism, and each one touches concepts from other chapters (signals, page cache, file systems, interrupts, firmware).

### 1.7.1 The Boot-to-Shutdown Lifecycle

```mermaid
flowchart TD
    OFF["POWERED OFF<br/>(ACPI G3 mechanical off or S5 soft off)"] -- "power button / cold start" --> FW["Firmware: reset vector, UEFI, POST"]
    FW --> BL["Bootloader (GRUB) loads kernel and initramfs"]
    BL --> KI["Kernel init: MMU, IDT, scheduler, drivers, mount root"]
    KI --> SD["PID 1 (systemd) starts services in dependency order"]
    SD --> RUN(("RUNNING<br/>ACPI S0<br/>normal operation"))
    RUN --> EV{"What happens next?"}
    EV -- "poweroff, shutdown -h,<br/>power button, UPS, cloud stop" --> GS["GRACEFUL SHUTDOWN"]
    EV -- "reboot, shutdown -r,<br/>kernel update" --> GR["GRACEFUL SHUTDOWN, then RESTART"]
    EV -- "lid close / sleep" --> S3["SUSPEND-TO-RAM (S3)<br/>RAM kept powered, CPU off"]
    EV -- "hibernate" --> S4["HIBERNATE (S4)<br/>RAM image written to disk, power off"]
    EV -- "kernel bug or hardware fault" --> KP["KERNEL PANIC / BSOD<br/>halt, log, memory dump"]
    EV -- "pull plug, power loss,<br/>hard reset button" --> HARD["HARD POWER-OFF<br/>no cleanup: next boot needs<br/>journal replay or fsck"]
    S3 -- "wake event" --> RUN
    S4 -- "power on: kernel finds image,<br/>restores RAM" --> RUN
    GS --> SEQ["1. SIGTERM, grace period, SIGKILL<br/>2. stop services<br/>3. sync dirty pages to disk<br/>4. unmount filesystems cleanly<br/>5. ACPI power-off"]
    SEQ --> OFF
    GR --> SEQ2["Same cleanup steps,<br/>then reset hardware (warm)<br/>or jump to a new kernel (kexec)"]
    SEQ2 -- "warm reset" --> FW
    SEQ2 -- "kexec: skip firmware" --> KI
    KP --> PD["kdump saves memory image, then<br/>auto-reboot (panic=N) or hang"]
    PD --> FW
    HARD --> OFF
```

### 1.7.2 [[Graceful Shutdown]] vs. Hard Power-Off

**Why shutting down is not "just cut the power":** at any moment RAM holds data the disk does not yet have (dirty pages in the **page cache**, Chapter 7), file systems are **mid-operation**, databases have in-memory state, and network peers expect a clean close. A graceful shutdown **drains all of that to stable storage first**, then asks the hardware to cut power.

**Step by step (Linux with systemd):**

| Step | What happens | Why it matters |
|------|--------------|----------------|
| 1. **Trigger** | `systemctl poweroff`, `shutdown -h now`, a power-button press (an **ACPI event** handled by `systemd-logind`), a UPS signal, or a cloud "stop" request | A request, not an action: the OS stays in control |
| 2. **Announce and block** | Warn logged-in users (`wall`), block new logins | Avoid new work during shutdown |
| 3. **Stop services (reverse dependency order)** | systemd runs each unit's stop action and sends **`SIGTERM`**; if a service has not exited after **`TimeoutStopSec` (default 90 s)** it gets **`SIGKILL`** | Lets apps finish requests, flush buffers, release locks, close sockets (Java **shutdown hooks** run on `SIGTERM`) |
| 4. **Kill everything left** | `systemd-shutdown` sends `SIGTERM` to **all remaining processes**, waits a short grace period, then **`SIGKILL`** | No process may hold files open during unmount |
| 5. **Flush: `sync()`** | Write **all dirty pages and metadata** from the page cache to disk; commit the **journal** | Otherwise recent writes vanish (Chapters 7-8) |
| 6. **Disable swap, unmount file systems (reverse order)** | `swapoff`, `umount`: each file system finishes its journal and writes a **"clean" flag** in the superblock; detach LVM/LUKS/RAID cleanly | The next mount skips recovery; no `fsck` |
| 7. **Flush device caches** | The kernel sends **FLUSH CACHE / NVMe Flush** (and `STANDBY IMMEDIATE`, parking HDD heads) | Disk **volatile write caches** are hardware RAM that would lose data on power loss |
| 8. **Final syscall** | `reboot(LINUX_REBOOT_CMD_POWER_OFF)`: the kernel calls each driver's `shutdown()` hook, disables interrupts, stops the other CPUs | Devices must not DMA into memory after we are gone |
| 9. **Signal the hardware via [[ACPI]]** | The kernel writes **`SLP_TYP | SLP_EN`** to the chipset's **PM1 control register**; the platform switches off the power rails (S5) | **Software cannot cut power itself**: it asks the hardware to |

```mermaid
sequenceDiagram
    autonumber
    participant A as Admin, power button or UPS
    participant SD as systemd (PID 1)
    participant APP as Services and apps
    participant K as Kernel
    participant FS as Filesystems and page cache
    participant D as Disk or SSD
    participant HW as ACPI hardware

    A->>SD: systemctl poweroff (or ACPI power-button event via logind)
    SD->>APP: Stop units in reverse dependency order, send SIGTERM
    Note over APP: Apps catch SIGTERM: finish requests, flush buffers,<br/>close connections (Java shutdown hooks run)
    APP-->>SD: Exit cleanly
    SD->>APP: After TimeoutStopSec (default 90 s): SIGKILL stragglers
    SD->>K: systemd-shutdown: SIGTERM then SIGKILL to ALL remaining processes
    SD->>FS: sync(): write every dirty page and metadata, commit journal
    FS->>D: Write-back plus cache FLUSH command
    SD->>FS: swapoff, umount filesystems in reverse order (mark clean)
    FS->>D: Final superblock write: filesystem state is clean
    SD->>K: reboot(LINUX_REBOOT_CMD_POWER_OFF) syscall
    K->>K: Call each driver shutdown hook, disable interrupts, stop other CPUs
    K->>HW: Write SLP_TYP and SLP_EN to ACPI PM1 control register
    HW-->>HW: Power rails switched off (S5)
```

**`SIGTERM` vs. `SIGKILL`** (the two-phase kill used in shutdown, `docker stop`, and Kubernetes pod termination):

| | `SIGTERM` (15) | `SIGKILL` (9) |
|---|----------------|---------------|
| Meaning | "Please terminate" | "Die now" |
| Can the process catch or ignore it? | **Yes**: runs a handler (cleanup, flush, deregister from the load balancer) | **No**: the kernel removes the process immediately; no handler, no `finally` blocks, no shutdown hooks |
| Use | First, polite request with a grace period | Last resort when the grace period expires |

> [!tip] Real-World Scenario: the same pattern at every layer
> **OS shutdown:** `SIGTERM`, wait 90 s, `SIGKILL`. **`docker stop`:** `SIGTERM` to PID 1, wait 10 s, `SIGKILL`. **Kubernetes:** `preStop` hook, then `SIGTERM`, wait **`terminationGracePeriodSeconds` (default 30 s)**, then `SIGKILL`. **AWS Spot:** a **2-minute interruption notice** before reclaim. **Java:** `Runtime.addShutdownHook` and `ExecutorService.shutdown()` (Chapter 4). **PostgreSQL** offers shutdown modes: *smart* (wait for clients), *fast* (default: roll back and checkpoint cleanly), *immediate* (abort: needs **crash recovery** on next start). A service that ignores `SIGTERM` (or runs as a shell PID 1 that never forwards it: Chapter 2) gets **`SIGKILL`ed mid-request**, which shows up as dropped connections during every deploy.

### Why Yanking the Power Cord Corrupts Data

| What is lost or damaged | Why |
|-------------------------|-----|
| **Recent writes** | `write()` only reaches the **page cache** (write-back caching). Linux may hold dirty data in RAM for up to **~30 seconds** (`vm.dirty_expire_centisecs` default 3000, flusher interval 5 s) before writing it |
| **File-system consistency** | A single logical change updates several structures (bitmap, inode, data). Power loss between them leaves **inconsistent metadata**. **Journaling** (Chapter 8) repairs *structure*, not un-synced data; non-journaled systems need a long `fsck` |
| **Disk write caches** | HDDs and SSDs have **volatile DRAM caches**; acknowledged writes may not be on the platters or flash yet (enterprise drives add **power-loss-protection capacitors**; consumer drives often don't) |
| **Torn writes** | A 4 KB page or a sector may be **half-written**; cheap SSDs can even corrupt their **FTL mapping tables** |
| **Application state** | A config file half rewritten, a database in the middle of a transaction (it needs **WAL replay / crash recovery**), a cache or index file truncated |
| **Peers** | TCP connections vanish without `FIN` (peers wait for timeouts) |

| | **Graceful shutdown** | **Hard power-off** |
|---|-----------------------|--------------------|
| Duration | Seconds to minutes | Instant |
| Dirty pages | Flushed with `sync` | **Lost** |
| File systems | Unmounted, flagged **clean** | Flagged **dirty**: journal replay or `fsck` on next boot |
| Applications | Notified (`SIGTERM`), can clean up | Never notified |
| Databases | Clean checkpoint | Crash recovery (slower start, risk if hardware lies about flushes) |
| Risk | Minimal | Data loss and corruption, rare unrecoverable damage |

> [!info] Under the Hood: the Magic SysRq "REISUB" escape hatch
> When a Linux machine is frozen but the kernel still responds, **Magic SysRq** (`Alt+SysRq+<key>`, or `echo <key> > /proc/sysrq-trigger` when `kernel.sysrq` is enabled) is a **best-effort emergency shutdown**: **R** (take keyboard back from X), **E** (`SIGTERM` all), **I** (`SIGKILL` all), **S** (**Sync** disks), **U** (remount read-only, i.e., **Unmount** cleanly), **B** (**Reboot**). Mnemonic: *"Reboot Even If System Utterly Broken."* It is exactly the graceful sequence compressed into six keystrokes.

### 1.7.3 [[Reboot]]: Cold Boot, Warm Boot and `kexec`

A **reboot** is a shutdown followed by a restart. What differs is **how much hardware state is reset**:

```mermaid
flowchart LR
    subgraph COLD["Cold boot (power cycle)"]
        direction TB
        C1["Power removed, then restored"] --> C2["Full firmware init, memory training, full POST"] --> C3["Bootloader"] --> C4["Kernel"]
    end
    subgraph WARM["Warm boot (reset without power loss)"]
        direction TB
        W1["Kernel: reboot syscall, then chipset reset line or ACPI reset register"] --> W2["Firmware restarts (POST may be shortened)"] --> W3["Bootloader"] --> W4["Kernel"]
    end
    subgraph KEX["kexec (fast kernel reboot)"]
        direction TB
        K1["Load new kernel into RAM (kexec -l)"] --> K2["kexec -e: shut down devices, jump to new kernel entry"] --> K3["New kernel starts: NO firmware, NO POST, NO bootloader"]
    end
```

| Type | How it works | RAM contents | Speed | Used for |
|------|--------------|--------------|-------|----------|
| **Cold boot** | **Power is removed and restored**; every device and rail resets | Lost (DRAM decays in seconds to minutes, slower when cold) | Slowest (full POST: **minutes on big servers**) | Clearing stuck hardware, first power-on, after firmware flashing |
| **Warm boot (soft reboot)** | **Reset without removing power**: `reboot`, `Ctrl+Alt+Del`. The kernel finishes shutdown, then triggers a CPU/chipset reset (ACPI reset register, keyboard-controller pulse, or triple fault) | **Not cleared by hardware** (basis of *cold-boot attacks* that read leftover RAM) | Faster (firmware may skip memory test) | Normal reboots, patches |
| **`kexec`** | The running kernel **loads a new kernel image** and **jumps straight to it**, bypassing firmware, POST and bootloader | Preserved if needed (kdump uses a reserved region) | **Fastest** (saves tens of seconds to minutes) | **Fast server patching**, and **`kdump`** (the crash kernel, Section 1.7.5) |
| **Userspace soft-reboot** (`systemctl soft-reboot`, newer systemd) | Restarts **only userspace** (PID 1 and services), **keeps the kernel running** | Kernel state stays | Very fast | Userspace updates without a kernel change |

> [!warning] Common Trap
> `kexec` is not a magic upgrade path: **hardware is not reset**, so drivers must re-initialize devices from an **arbitrary state** (some devices misbehave), firmware and microcode **are not re-run**, and Secure Boot/measured boot guarantees differ. For kernel *security* patching without any reboot, production fleets use **live patching** (kpatch/livepatch). And in the cloud, **EC2 "reboot"** restarts the guest OS on the **same host**, while **stop/start** moves the instance to a **new host** (power cycle at the hypervisor level).

### 1.7.4 Power States and [[ACPI]]

**ACPI (Advanced Configuration and Power Interface)** is the standard (first released **1996** by Intel, Microsoft and Toshiba; now managed by the UEFI Forum) through which the **firmware tells the OS what hardware exists and how to power-manage it**. It provides: (1) **tables** describing devices and power capabilities (the OS reads them at boot), (2) **AML bytecode methods** (small firmware routines the OS interpreter runs, e.g., "turn this device off"), (3) **events** (power button, lid, battery, thermal) delivered as an interrupt (**SCI**), and (4) the **register interface** for entering sleep and power-off states. The design is **OSPM**: **OS-Directed Power Management**: the OS decides *when*; the firmware provides *how*.

**The state families:**

| Family | States | Meaning |
|--------|--------|---------|
| **Global (G)** | G0 working, G1 sleeping, G2 soft off, G3 mechanical off | What the user sees |
| **Sleep (S)** | **S0** working, S1/S2 (rare light sleeps), **S3** suspend-to-RAM, **S4** hibernate, **S5** soft off | System-wide |
| **Device (D)** | D0 (on) to D3 (off) | Per-device (the OS powers down idle devices) |
| **CPU idle (C)** and **performance (P)** | C0 running, C1..Cn deeper idle (more savings, longer wake); P-states = frequency/voltage steps | Fine-grained, constant while running |

```mermaid
stateDiagram-v2
    [*] --> G3_MechOff
    G3_MechOff --> S0_Working: Power on (boot)
    S0_Working --> S3_SuspendToRAM: Sleep or lid close
    S3_SuspendToRAM --> S0_Working: Wake event (fast, RAM intact)
    S0_Working --> S4_Hibernate: Hibernate (RAM image saved to disk)
    S4_Hibernate --> S0_Working: Power on, image restored
    S3_SuspendToRAM --> S4_Hibernate: Hybrid sleep or battery critical
    S0_Working --> S5_SoftOff: Shutdown
    S5_SoftOff --> S0_Working: Power button or Wake-on-LAN (full boot)
    S5_SoftOff --> G3_MechOff: Unplug or battery removed
    S4_Hibernate --> G3_MechOff: Safe to unplug
```

**The two sleeping states, side by side:**

```mermaid
flowchart TB
    subgraph S3P["Suspend-to-RAM (S3)"]
        direction TB
        A1["Freeze user processes"] --> A2["Sync filesystems, suspend devices (driver callbacks)"] --> A3["Take other CPUs offline, save boot CPU state"] --> A4["Write ACPI sleep type: DRAM goes to self-refresh, almost everything else unpowered"] --> A5["WAKE event: CPU restarts at firmware waking vector, minimal init, jump to OS resume code"] --> A6["Restore CPU state, resume devices, thaw processes"]
    end
    subgraph S4P["Hibernate (S4)"]
        direction TB
        B1["Freeze user processes"] --> B2["Snapshot all of RAM into an image (compressed)"] --> B3["Write image to swap partition or hibernation file"] --> B4["Power off completely (zero draw)"] --> B5["Next boot: normal firmware and bootloader"] --> B6["Kernel finds valid image in swap, reads it back over RAM, resumes exactly where it stopped"]
    end
```

| | **Sleep (S3, Suspend-to-RAM)** | **Hibernate (S4, Suspend-to-Disk)** | **Hybrid sleep** | **Shutdown (S5)** |
|---|-------------------------------|-------------------------------------|------------------|-------------------|
| Where state lives | **RAM** (kept in self-refresh) | **Disk** (swap or `hiberfil.sys`) | Both | Nowhere (fresh boot) |
| Power draw while "off" | Small but nonzero (battery slowly drains) | **Zero** | Small | ~Zero (WoL/button circuits) |
| Resume time | **~1-3 s** (typical) | Slower: must read the image (**tens of seconds** for large RAM) | Fast if power held, else like S4 | Full boot |
| Survives power loss? | **No** (RAM contents vanish, unsaved work is lost) | **Yes** | **Yes** (falls back to the disk image) | n/a |
| Needs | Hardware S3 (or "Modern Standby" S0ix) support | Swap/hibernation file at least large enough for the (compressed) RAM image; in Linux the `resume=` kernel parameter | Both | Nothing |

> [!info] Under the Hood: why S3 resume is fast and fragile
> In S3 the DRAM chips stay in **self-refresh** (they keep their charge using a tiny current), while the CPU, caches and nearly all devices lose power. The one thing that survives is a **resume pointer** in the firmware's ACPI "waking vector". On wake the CPU starts from the reset vector, the firmware does a **minimal** init (no memory training or POST, since RAM is intact) and jumps to the OS's saved resume code, which **restores the registers it saved** (Section 1.5) and re-initializes the devices. If the battery dies in S3, DRAM loses its contents and **everything unsaved is gone**: hence **hybrid sleep** and Windows/macOS "safe sleep".

> [!tip] Real-World Scenario: power states in the cloud and on phones
> **EC2 Hibernate** writes the RAM image to the (encrypted) root EBS volume so an instance can stop and later resume with processes intact (supported on selected instance types). **Phones** constantly **suspend between events** (S3-like; Android uses **wakelocks** so apps can keep the CPU awake and Doze mode restricts them); **servers** rarely sleep and instead rely on **C/P-states** (idle states and frequency scaling) to save power. Linux commands: `systemctl suspend|hibernate|hybrid-sleep`, `cat /sys/power/state`, `cat /sys/power/mem_sleep` (`s2idle` vs `deep`); Windows `powercfg /a`; macOS `pmset -g`.

### 1.7.5 System Crashes: [[Kernel Panic]] (Linux/macOS) and BSOD (Windows)

**A user-mode crash is contained; a kernel crash is not.** When an app crashes, the kernel notices (a `SIGSEGV`), kills **that process**, and carries on (Chapter 1's protection model). But the **kernel itself** runs in **Ring 0 with full privilege in one shared address space** (monolithic design: Section 1.10). If the *kernel's own* code hits an unrecoverable fault, nothing above it can safely step in.

**Why does the OS halt immediately instead of continuing?** The **fail-stop principle**: a kernel that has detected corruption of **its own state** cannot trust *anything*: its data structures, its memory allocator, its file-system code, its permission checks. Carrying on risks **silent data corruption** (writing garbage to the disk), **security holes** (running with corrupted credentials), and **cascading failures**. Halting immediately, loudly, and preserving a **memory image for diagnosis** is the safest response. (It is also why **clusters prefer fail-fast**: crash, reboot, and let redundancy cover.)

**Typical causes:**

| Cause | Example |
|-------|---------|
| **Buggy kernel code or driver** (the #1 cause) | **NULL pointer dereference in kernel mode**, use-after-free, buffer overflow, invalid IRQ handling |
| **Failed assertion** | `BUG()`/`BUG_ON()` in Linux |
| **Hardware faults** | Uncorrectable **memory errors** (ECC detects but cannot fix), **Machine Check Exception (MCE)**, overheating, failing CPU/disk |
| **Can't mount the root file system** | Missing initramfs driver (Section 1.6 lab) |
| **PID 1 died** | `Attempted to kill init!` (Chapter 2) |
| **Watchdog trips** | **Soft/hard lockup** (a CPU stuck with interrupts off), **hung task**, NMI watchdog |
| **Kernel stack overflow, double fault** | Kernel stacks are small (16 KB on x86-64 Linux) |
| **Policy choices** | `vm.panic_on_oom`, `kernel.panic_on_oops` |

**Linux: oops vs. panic.** An **oops** means the kernel detected a bug, **kills the offending task** and may continue in a **tainted** state (`/proc/sys/kernel/tainted`). A **panic** means it **stops**. Production fleets often set **`kernel.panic_on_oops=1`** and **`kernel.panic=10`** (reboot after 10 s) so a sick node **fails fast** instead of limping.

```text
BUG: kernel NULL pointer dereference, address: 0000000000000008
#PF: supervisor read access in kernel mode
RIP: 0010:my_driver_read+0x2a/0x90 [my_driver]
Call Trace:
 vfs_read+0x9d/0x1a0
 ksys_read+0x5f/0xe0
 do_syscall_64+0x59/0x90
Kernel panic - not syncing: Fatal exception
---[ end Kernel panic - not syncing: Fatal exception ]---
```

*Read it like an investigator:* **a page fault (`#PF`) in kernel mode** at address `0x8` (a NULL struct pointer plus offset 8) inside `my_driver_read` (a module), reached through a `read()` syscall; the kernel concluded it cannot continue. Note the words **"not syncing"**: the panic path **deliberately does not flush file systems**, because the FS code may itself be corrupted: **un-`fsync`ed data is lost**.

**What the panic handler does:**

```mermaid
sequenceDiagram
    autonumber
    participant C as Faulting kernel code (Ring 0)
    participant P as Kernel panic handler
    participant O as Other CPUs
    participant KD as kdump crash kernel (preloaded)
    participant ST as Disk or network storage
    participant FW as Firmware / BMC
    C->>P: Unrecoverable error (NULL deref in kernel, BUG_ON, machine check, init died)
    P->>P: Disable interrupts and preemption, print oops, registers, call trace
    P->>O: Stop all other CPUs (NMI / IPI)
    alt kdump configured
        P->>KD: kexec into the reserved-memory crash kernel (no firmware, no POST)
        KD->>ST: Save /proc/vmcore (memory image) for post-mortem analysis
        KD->>FW: Reboot
    else no kdump
        P->>P: Run panic notifiers, flush console and pstore logs
    end
    alt panic timeout N is greater than 0
        P->>FW: Wait N seconds, then restart the machine
    else panic timeout is 0
        P->>P: Halt forever (hang): needs a watchdog or manual reset
    end
    Note over P,ST: "not syncing" means dirty page cache is NOT flushed, so recent un-fsynced writes are lost
```

**Windows BSOD (Bug Check).** The kernel calls **`KeBugCheckEx`** with a **stop code**, halts all processors, displays the **blue (recent Windows 11 builds: black) screen** with the code, writes a **memory dump** (minidump, kernel dump or complete dump, via the pagefile, ending up in `C:\Windows\MEMORY.DMP`), and **auto-restarts** by default. Analysis uses **WinDbg**. Common codes:

| Stop code | Name | Typical meaning |
|-----------|------|-----------------|
| `0x0000000A` | IRQL_NOT_LESS_OR_EQUAL | Driver touched invalid memory at too high an interrupt level |
| `0x0000001E` | KMODE_EXCEPTION_NOT_HANDLED | Kernel-mode code threw an unhandled exception |
| `0x00000050` | PAGE_FAULT_IN_NONPAGED_AREA | Reference to invalid memory that must be resident |
| `0x0000007E` | SYSTEM_THREAD_EXCEPTION_NOT_HANDLED | A system thread (often a driver) faulted |
| `0x000000EF` | CRITICAL_PROCESS_DIED | A critical process (like `csrss`) exited: the Windows analogue of init dying |
| `0x00000124` | WHEA_UNCORRECTABLE_ERROR | **Hardware** error (CPU, RAM, bus) |

**macOS** shows a "Your computer restarted because of a problem" screen and writes a `.panic` report under `/Library/Logs/DiagnosticReports`. **Android** kernel panics reboot the phone (logs can survive in **pstore/ramoops** RAM regions). **Containers do not panic the host, but a host kernel panic kills every container on it** (they share one kernel: Chapter 9).

| | **User-process crash** | **Kernel panic / BSOD** | **Hang (freeze)** |
|---|------------------------|-------------------------|-------------------|
| What dies | That process | **The whole machine** | Machine appears alive but unresponsive |
| Who notices | Kernel (`SIGSEGV`) | Kernel's own panic path | Nobody, unless a **watchdog** exists |
| Recovery | Restart the process | Reboot (auto if `panic=N`) | **Hardware watchdog**/BMC power cycle, Magic SysRq |
| Evidence | Core dump | **kdump / MEMORY.DMP**, oops log | Logs may be silent |

> [!tip] Real-World Scenario: CrowdStrike (July 2024), Linux fleets, and cloud crashes
> The CrowdStrike incident (Section 1.11) was a **kernel-mode driver** bug: a **BSOD loop at boot**, because the faulty code loaded early every time. On fleets, teams enable **`kdump`** (so every panic leaves a `vmcore` for the `crash` utility), set **`kernel.panic`** for auto-reboot, ship **`pstore`/`netconsole`** logs, and use **hardware watchdogs** (`RuntimeWatchdogSec` in systemd). On AWS you can see failed **instance status checks** and trigger a **diagnostic interrupt (NMI)** to force a crash dump of a hung instance. Kubernetes marks a panicked node **`NotReady`** and reschedules its pods.

```bash
# Lab (use a disposable VM!): lifecycle and crash tooling
systemctl list-jobs; systemd-analyze                  # boot and unit timing (Section 1.6)
last -x | head                                        # login, shutdown, reboot, crash history
journalctl -b -1 -k | tail -30                        # kernel log of the PREVIOUS boot (post-crash clues)
sysctl kernel.panic kernel.panic_on_oops kernel.sysrq # panic policy
cat /proc/sys/kernel/tainted                          # nonzero = tainted (oops, proprietary module...)
ls /sys/firmware/acpi/ 2>/dev/null; cat /sys/power/state   # supported sleep states: freeze mem disk
sudo systemctl suspend                                # S3 (or s2idle)
# DANGER, VM ONLY: deliberately crash the kernel to test kdump and panic=N
# echo c | sudo tee /proc/sysrq-trigger
```

---

## 1.8 Dual-Mode Operation: User Mode vs. Kernel Mode

### 1.8.1 Why It Exists

If any program could execute any instruction, a buggy or malicious app could: overwrite another process's memory, reprogram the disk controller, disable interrupts to hog the CPU forever, or read other users' files. **The OS can only protect resources if it has powers that applications do not.** The hardware provides this via a **mode bit**.

### 1.8.2 How It Works in Hardware

The CPU has a field (on x86: the **Current Privilege Level, CPL**, in the low 2 bits of the code segment selector) indicating the current privilege.

- **[[User Mode vs. Kernel Mode|Kernel mode]]** (supervisor, **Ring 0**): all instructions allowed, all memory accessible, all I/O ports and device registers accessible.
- **User mode** (**Ring 3**): *privileged instructions* trap, and memory marked "supervisor only" in page tables is inaccessible.

```mermaid
stateDiagram-v2
    [*] --> KernelMode: Power on / boot
    KernelMode --> UserMode: Kernel executes sysret / iret<br/>to start or resume an app
    UserMode --> KernelMode: syscall instruction
    UserMode --> KernelMode: Exception or fault (page fault, divide by zero)
    UserMode --> KernelMode: Hardware interrupt (timer, NIC, disk)
    KernelMode --> KernelMode: Handle request, schedule
```

> [!info] Under the Hood: how protection is enforced (not just "a flag")
> Protection comes from **three hardware mechanisms working together**:
> 1. **Privileged instructions.** Instructions like `HLT`, `LGDT`/`LIDT` (load descriptor tables), `MOV CR3` (switch page tables), `IN`/`OUT` (port I/O), `CLI`/`STI` (toggle interrupts) raise a **General Protection Fault** if executed in Ring 3.
> 2. **Memory protection via the [[MMU (Memory Management Unit)]].** Every page-table entry has a **User/Supervisor (U/S) bit**. A user-mode access to a supervisor-only page triggers a page fault. Each process has its own page tables (CR3), so it literally cannot *name* another process's memory.
> 3. **Timer interrupt.** The OS programs a hardware timer to interrupt the CPU periodically, guaranteeing the kernel regains control even from an infinite loop. Without it, `while(true){}` would freeze the machine (this is how cooperative systems like Windows 3.1 and classic Mac OS used to hang).

### 1.8.3 Protection Rings

x86 defines four rings; mainstream OSes use only two (0 and 3). Virtualization added a more privileged level underneath.

```mermaid
flowchart TB
    subgraph R["Privilege levels (more privileged toward the top)"]
        direction TB
        HV["Hypervisor (VMX root mode, 'Ring -1')<br/>KVM, Xen, Hyper-V, Nitro"]
        R0["Ring 0: Kernel and drivers<br/>full hardware access"]
        R12["Rings 1 and 2: rarely used"]
        R3["Ring 3: User applications<br/>JVM, browsers, databases, your code"]
    end
    HV --> R0 --> R12 --> R3
```

| Ring | Typical occupant | Capabilities |
|------|------------------|--------------|
| -1 (hypervisor) | KVM/Xen/Hyper-V | Controls what guest "Ring 0" can see; traps sensitive guest operations |
| 0 | Kernel, device drivers | Everything |
| 1-2 | Unused on Linux/Windows/macOS | (Designed for drivers/services) |
| 3 | Applications | Compute and memory access only within own address space |

> [!info] ARM equivalent
> ARM64 calls these **Exception Levels**: EL0 (user), EL1 (kernel), EL2 (hypervisor), EL3 (secure monitor/TrustZone). The concept is identical.

### 1.8.4 The Virtual Address Space Split

On 64-bit Linux, every process sees the same layout: **user half** (its own private memory) and **kernel half** (mapped into *every* process but accessible only in Ring 0).

```mermaid
flowchart TB
    subgraph VA["Virtual address space of ONE process (x86-64 Linux, 48-bit)"]
        direction TB
        K["Kernel space (upper half)<br/>0xFFFF800000000000 and above<br/>Same kernel code mapped in every process<br/>Supervisor-only"]
        HOLE["Non-canonical hole (unusable)"]
        U["User space (lower half)<br/>0x0000000000000000 to 0x00007FFFFFFFFFFF<br/>Stack, mmap region, heap, data, text<br/>Private to this process"]
    end
    K --- HOLE --- U
```

Why map the kernel into every process? So that when a syscall happens, the CPU can jump into kernel code **without changing page tables** (cheap). The price of that convenience became visible with Meltdown (Section 1.11).

### 1.8.5 Real-World Consequences

- **A user-mode crash kills one process; a kernel-mode crash kills the machine.** That is why the kernel is written conservatively and why a buggy kernel driver causes a **kernel panic (Linux) or BSOD (Windows)**.
- **JVM, Node.js, Go and Python all run in Ring 3.** Garbage collection, JIT, thread libraries: all user mode. The only door into the kernel is a system call.
- **Containers share the host kernel.** All containers on a host are Ring 3 processes talking to *one* Ring 0 kernel, so a kernel vulnerability can enable a **container escape**. VMs have a separate guest kernel behind a hypervisor (a smaller attack surface, higher overhead). **gVisor** and **Firecracker** exist precisely to harden this boundary for multi-tenant code (Google Cloud Run/App Engine, AWS Lambda).
- **Syscall filtering** (`seccomp-bpf`) lets Docker/Chrome/Kubernetes shrink the set of syscalls a process may even attempt, cutting kernel attack surface.

> [!quote] Interview Gold
> "Applications can't touch hardware directly because: (1) device-access instructions are **privileged** and fault in Ring 3, (2) device registers and kernel memory are **mapped supervisor-only** in the page tables, and (3) the OS keeps control through the **timer interrupt**. To request a service they must use a **system call**, which is a controlled gate where the hardware switches to Ring 0 at a *kernel-chosen* entry address, never at an address the app chooses."

---

## 1.9 Interrupts, Traps, Exceptions and System Calls

### 1.9.1 Vocabulary (Interviewers Love Precision Here)

All of these are "**control transfers to the kernel**". They differ by *who triggers them* and *whether they are synchronous*.

| Type | Trigger | Synchronous to the instruction stream? | Examples | Returns to |
|------|---------|----------------------------------------|----------|------------|
| **Hardware interrupt** (async) | External device raises a signal line (via the APIC) | **No**: can arrive between *any* two instructions | Timer tick, NIC packet arrived, disk I/O complete, keyboard | Next instruction |
| **Exception: Fault** | The current instruction **cannot complete** | Yes | **Page fault** (vector 14), General Protection Fault (13) | **Same** instruction (retried after the fix) |
| **Exception: Trap** | Deliberate or after-the-fact event | Yes | `syscall`, breakpoint (`int3`, debuggers), single-step | **Next** instruction |
| **Exception: Abort** | Unrecoverable hardware/machine error | Yes | Machine check (bad RAM), double fault | Never returns (kernel panic) |
| **Software interrupt** | Software executes an interrupt instruction | Yes | Legacy `int 0x80` Linux syscalls | Next instruction |

> [!warning] Common Trap
> Many sources say "a trap is a software interrupt". Strictly: **interrupts** are *asynchronous* (from devices); **traps/faults/aborts** are *synchronous* **exceptions** caused by the running instruction. The word "trap" is often used loosely for "any entry into the kernel", so state your definition in the interview. The **page fault** is a fault, **not** an error: it is a normal, frequent mechanism used for demand paging, copy-on-write and `mmap` (Chapter 6).

### 1.9.2 How the CPU Handles an Interrupt (Hardware Mechanics)

The **[[Interrupt Descriptor Table]] (IDT)** is an array of 256 entries, set up by the kernel at boot. Each entry holds the address of a handler. When vector *N* fires:

```mermaid
flowchart TD
    A["Device raises IRQ, routed by I/O APIC to a Local APIC / CPU core"] --> B["CPU finishes current instruction"]
    B --> C{"Interrupts enabled? (IF flag)"}
    C -- "No" --> D["Pending, delivered after kernel sets IF"]
    C -- "Yes" --> E["CPU automatically:<br/>1. Switches to kernel stack<br/>2. Pushes SS, RSP, RFLAGS, CS, RIP<br/>3. Switches to Ring 0<br/>4. Looks up IDT[vector], sets PC = handler"]
    E --> F["TOP HALF (hard IRQ handler)<br/>Runs with interrupts masked<br/>Acknowledge device, copy minimal data, MUST be very short"]
    F --> G["Schedule BOTTOM HALF<br/>softirq / tasklet / workqueue / NAPI poll"]
    G --> H["BOTTOM HALF<br/>Heavy work with interrupts enabled<br/>e.g. TCP/IP processing, wake blocked process"]
    H --> I["IRET: restore RIP, RFLAGS, RSP, back to user mode<br/>or scheduler picks another process"]
```

> [!info] Under the Hood: why the top half / bottom half split?
> While a handler runs, that interrupt line (or all interrupts) is masked. A long handler means **dropped packets and laggy input**. So Linux does the minimum in the *top half* (acknowledge hardware, grab data) and defers real work to the *bottom half*. Under heavy network load, **NAPI** switches the NIC from interrupt-driven to *polling* to avoid an "interrupt storm" (livelock).

**The timer interrupt is the heartbeat of the OS.** A hardware timer (the Local APIC timer) fires periodically (Linux `HZ` = 250 or 1000 per second, or "tickless" `NO_HZ` on idle cores). On each tick the kernel updates time, decrements the running process's time slice, and, if the slice is exhausted, calls the **scheduler** (**preemption**; Chapter 3). This is the mechanism that makes **time-sharing** possible.

### 1.9.3 System Calls: The Controlled Door into the Kernel

A [[System Calls|system call]] is the *only* sanctioned way for a user program to ask the kernel for a privileged service: open a file, send a packet, create a thread, allocate memory (`mmap`), exit.

**Why not just call a kernel function like any normal function?** Because a normal `CALL` would let the app (a) jump into the *middle* of kernel code, bypassing checks, and (b) stay in Ring 3 where privileged instructions fault. The syscall instruction solves both: the CPU **atomically** raises the privilege to Ring 0 **and** jumps to *one fixed entry point* configured by the kernel (the `LSTAR` MSR). The app cannot choose where it lands.

**The x86-64 Linux syscall ABI:**

| Item | Register |
|------|----------|
| Syscall number | `RAX` (for example `read` = 0, `write` = 1, `open` = 2, `mmap` = 9, `fork` = 57, `epoll_wait` = 232) |
| Arguments 1 to 6 | `RDI, RSI, RDX, R10, R8, R9` |
| Return value | `RAX` (a value from -4095 to -1 means `-errno`; libc converts it to `errno = ...; return -1`) |
| Clobbered by CPU | `RCX` (saves return RIP) and `R11` (saves RFLAGS) |

**What `syscall` does in hardware:** save the return PC in `RCX`, save flags in `R11`, load PC from `LSTAR`, switch to Ring 0. The kernel entry code then switches to the **kernel stack**, saves all user registers (a `pt_regs` structure), and uses `RAX` to index the **syscall table** `sys_call_table[RAX]`. When finished it executes `sysret`, which restores PC, flags and Ring 3.

> [!info] Under the Hood: `libc` is the middleman
> Your Java/C code calls `read(fd, buf, n)` in **glibc**. It is a thin wrapper that puts the number and arguments in the right registers and executes the `syscall` instruction. Languages differ only in how many layers sit above libc (Java: `FileInputStream.read` calls native JNI code, which calls libc `read`).

### 1.9.4 Sequence Diagram: Life of a `read()` System Call

Scenario: a Java service calls `FileInputStream.read(buf)` on a file. Two outcomes are shown: **page-cache hit** (fast path, no disk) and **cache miss** (the process sleeps while the disk works).

```mermaid
sequenceDiagram
    autonumber
    participant App as User App (Ring 3)<br/>JVM / your code
    participant Libc as libc wrapper
    participant CPU as CPU hardware
    participant K as Kernel (Ring 0)<br/>syscall entry + VFS
    participant PC as Page Cache (RAM)
    participant Drv as Block driver
    participant Disk as Disk / SSD (DMA)
    participant Sch as Scheduler

    App->>Libc: read(fd, buf, 4096)
    Libc->>CPU: RAX=0 (read), RDI=fd, RSI=buf, RDX=4096<br/>execute SYSCALL
    Note over CPU: Save return PC in RCX and flags in R11<br/>Switch to Ring 0, PC = LSTAR
    CPU->>K: Enter kernel entry stub (kernel stack)
    K->>K: Save user registers, validate syscall number
    K->>K: sys_read() then vfs_read()<br/>fd to struct file, check permissions
    K->>PC: Is the page already cached?
    alt Page cache HIT (fast path)
        PC-->>K: Data present in RAM
        K->>App: copy_to_user(buf) after validating the buffer address
    else Page cache MISS (slow path)
        K->>Drv: Submit block I/O request
        K->>Sch: Block this process (state = waiting)
        Sch->>Sch: Context switch to another ready process
        Drv->>Disk: Program controller, DMA target = page cache page
        Note over Disk: Device DMAs data into RAM<br/>CPU is NOT busy copying
        Disk-->>CPU: Hardware interrupt: I/O complete
        CPU->>K: Interrupt handler (top half then bottom half)
        K->>Sch: Wake the process (state = ready)
        Sch->>K: Process scheduled again
        K->>App: copy_to_user(buf)
    end
    K->>CPU: Place byte count in RAX, execute SYSRET
    Note over CPU: Restore PC from RCX, flags from R11<br/>Switch back to Ring 3
    CPU-->>Libc: Return value in RAX
    Libc-->>App: returns n (or -1 with errno set)
```

> [!tip] Real-World Scenario: what this diagram explains in production
> - **Why "blocking I/O" threads sit idle:** on a cache miss the thread is moved to a *waiting* state; the CPU does other work. A Java thread blocked in `read()` consumes **no CPU**, only memory (its stack).
> - **Why the second read of a file is 100x faster:** page-cache hit, no disk, no interrupt. This is why `free -m` shows most RAM as "buff/cache" and why databases care about the OS page cache.
> - **Why a `read` into a user buffer involves a copy:** `copy_to_user` moves data from the kernel's page cache to your buffer. **Zero-copy** techniques such as `sendfile` and `mmap` avoid it (Chapter 8; this is how Kafka serves consumers).
> - **Why the kernel validates every pointer:** `buf` is untrusted. A malicious app could pass a kernel address; `copy_to_user` checks it first.

### 1.9.5 Mode Switch vs. Context Switch (Never Confuse These)

| | **Mode switch** (user to kernel) | **Context switch** (process/thread to process/thread) |
|---|---|---|
| Trigger | syscall, interrupt, exception | Scheduler decision (time slice over, blocking I/O, higher-priority task) |
| What changes | Privilege level and stack (to the kernel stack) | The **entire running task** (registers, stack, often address space CR3) |
| Same process? | **Yes**, same task continues | **No**, a different task runs |
| Typical cost | ~100 ns to a few hundred ns (more with security mitigations) | ~1-5 microseconds direct, plus indirect cache/TLB warm-up cost |
| Caches/TLB flushed? | Normally no (unless KPTI/mitigations) | Cross-process switch changes address space (TLB impact) |

> [!warning] Common Trap
> "Does every system call cause a context switch?" **No.** `getpid()` or a cache-hit `read()` returns straight to the same process (mode switch only). A context switch happens only if the syscall **blocks** (disk miss, `recv` with no data, `sleep`, lock wait) or the scheduler decides to preempt on the way out.

### 1.9.6 Why Syscalls Are Expensive and How Production Systems Reduce Them

A single syscall is not slow in absolute terms, but at **millions per second** it adds up. Costs: privilege transition, saving/restoring registers, security mitigations, and polluting L1/L2 cache and the branch predictor with kernel code.

| Technique | How it cuts syscalls | Where you see it |
|-----------|----------------------|------------------|
| **Buffering** | Do 1 `write` of 8 KB instead of 8,192 one-byte writes | `BufferedOutputStream`, `printf` buffering, Kafka producer batching |
| **Vectored I/O** (`readv`/`writev`) | Many buffers, 1 syscall | Netty `gathering writes` |
| **vDSO** | Kernel maps a small shared page into user space so `gettimeofday()`/`clock_gettime()` run **entirely in user mode** (no syscall) | `System.nanoTime()` on Linux is cheap for this reason |
| **I/O multiplexing** (`epoll`) | One syscall watches thousands of sockets | Nginx, Netty, Node.js, Redis |
| **[[io_uring]]** | Shared ring buffers let you *submit* many I/O requests and *reap* completions with few or zero syscalls | Modern high-performance servers and databases |
| **Lock fast paths: futex** | Uncontended lock = atomic user-space instruction, **no syscall**; kernel entered only on contention | Java `synchronized`/`ReentrantLock`, pthread mutexes |

> [!tip] Real-World Scenario: the "unbuffered logging" outage
> A service writes each log line with `System.out.println` straight to a pipe or file with autoflush at 50,000 lines/s. `strace -c` shows `write` consuming a huge share of time and `%sys` CPU at 40%. Fix: use async, buffered logging (Log4j2 async appenders, Logback `AsyncAppender`, or a ring-buffer such as the LMAX Disruptor), batching many lines into one `write`. **Same logic, 50x fewer mode switches.**

### 1.9.7 Java and the JVM at the Boundary

| Java operation | What happens in the OS |
|----------------|------------------------|
| `new FileInputStream(f).read()` | JNI to libc `read()` to **`read` syscall** |
| `Files.readAllBytes` / `FileChannel` | `open`, `fstat`, `read`/`mmap` syscalls |
| `FileChannel.transferTo()` | **`sendfile`** syscall (zero-copy) |
| `Thread.start()` | `pthread_create` to **`clone`** syscall (creates a kernel thread; Chapter 2) |
| `synchronized` (contended) | **`futex`** syscalls (park/unpark); uncontended stays in user mode |
| `Object.wait()/Thread.sleep()` | `futex` / `nanosleep`: thread leaves the run queue |
| `ServerSocket.accept()` | `accept` syscall (blocks) |
| NIO `Selector.select()` | **`epoll_wait`** syscall (Chapter 8) |
| JVM heap growth | `mmap`/`brk` syscalls |
| GC safepoint, `System.gc()` | User-mode JVM work (plus `madvise`/`munmap` calls to return memory) |

### 1.9.8 Lab: See System Calls with Your Own Eyes

```bash
# 1. Trace every syscall of a simple command
strace -f -tt cat /etc/hostname 2>&1 | head -40
#   Look for: openat(...), read(...), write(1, ...), close(...), exit_group(0)

# 2. Summarize: which syscalls, how many, how much time?
strace -c ls /usr/lib > /dev/null
#   The table ("% time, calls, errors, syscall") is a profile of the kernel boundary.

# 3. Compare buffered vs unbuffered copying
dd if=/dev/zero of=/tmp/t1 bs=1   count=2000000   # 2 million write syscalls
dd if=/dev/zero of=/tmp/t2 bs=1M  count=2         # 2 write syscalls
#   Same 2 MB, wildly different time. Run each under `strace -c` to see why.

# 4. Attach to a live JVM and watch its syscalls (needs permissions)
strace -f -p <JAVA_PID> -e trace=network,futex -c
#   Press Ctrl-C to print a summary.

# 5. User vs kernel CPU time of a process
time dd if=/dev/zero of=/dev/null bs=1 count=5000000
#   'user' = Ring 3 time, 'sys' = Ring 0 time (syscalls), 'real' = wall clock.
```

> [!info] Reading `top`/`vmstat` CPU columns through the lens of this chapter
> `us` = time in **user mode**; `sy` = time in **kernel mode** (syscalls, drivers); `hi`/`si` = **hard/soft interrupt** handling; `wa` = idle while waiting for I/O; `st` = time stolen by the hypervisor (noisy neighbor on a shared VM). A high `sy` points at a syscall storm or lock contention; high `si` at network packet load.

---

## 1.10 Kernel Architectures

### 1.10.1 The Design Question

The kernel must do many things: scheduling, memory management, filesystems, networking, device drivers, IPC. The architectural question: **which of these run in Ring 0 (fast, dangerous) and which run in Ring 3 (safer, slower)?**

### 1.10.2 Monolithic Kernel (Linux, classic Unix, BSDs)

**Everything** (scheduler, memory manager, filesystems, network stack, drivers) runs in one big program in kernel space. Components call each other as plain function calls.

```mermaid
flowchart TB
    subgraph US["User space (Ring 3)"]
        A1["Applications"]
        A2["Libraries (libc)"]
    end
    subgraph KS["Kernel space (Ring 0): ONE address space, one big program"]
        SC["System call interface"]
        PM["Process mgmt<br/>and scheduler"]
        MM["Memory mgmt"]
        VFS["VFS and filesystems<br/>ext4, XFS, NFS"]
        NET["Network stack<br/>TCP/IP"]
        DRV["Device drivers"]
        LKM["Loadable kernel modules"]
    end
    HW["Hardware"]
    A1 --> A2 --> SC
    SC --> PM
    SC --> MM
    SC --> VFS
    SC --> NET
    VFS --> DRV
    NET --> DRV
    DRV --> HW
    LKM -.-> DRV
```

| Pros | Cons |
|------|------|
| **Fastest**: no message passing between subsystems, just function calls | One buggy driver can **corrupt kernel memory and crash everything** |
| Simple data sharing inside the kernel | Huge codebase (Linux has ~30+ million lines), large attack surface |
| Mature, highly optimized | Harder to reason about and verify formally |

> [!info] Under the Hood: Linux is "monolithic, but modular"
> **Loadable Kernel Modules (LKMs)** (`.ko` files, managed with `lsmod`, `insmod`, `modprobe`) can be inserted into the running kernel without reboot (drivers, filesystems). But once loaded they run with full Ring 0 privilege inside the same address space, so it is still a monolithic design. Also, **eBPF** lets you load small, *verified-safe* programs into the kernel for tracing, networking (Cilium, Facebook's Katran load balancer) and security (Falco), **extending the kernel without writing a module**. This is how Meta/Netflix/Google do production observability.

### 1.10.3 Microkernel (QNX, MINIX 3, seL4, Google Fuchsia's Zircon)

Keep **only the bare minimum** in Ring 0: address-space management, basic scheduling, and **IPC (message passing)**. Everything else (drivers, filesystems, network stack) runs as **separate user-space server processes**.

```mermaid
flowchart TB
    subgraph US["User space (Ring 3): isolated processes"]
        APP["Application"]
        FS["File server"]
        NET["Network server"]
        DRV["Device driver server"]
    end
    subgraph KS["Microkernel (Ring 0): tiny"]
        IPC["IPC message passing"]
        SCH["Basic scheduling"]
        VM["Address space / memory primitives"]
    end
    HW["Hardware"]
    APP <-->|"message"| IPC
    FS <-->|"message"| IPC
    NET <-->|"message"| IPC
    DRV <-->|"message"| IPC
    IPC --- SCH --- VM --- HW
```

| Pros | Cons |
|------|------|
| **Fault isolation**: a crashed driver is just a crashed process; restart it, the OS survives | **Performance overhead**: a request like "read file" becomes multiple IPC messages and context switches between servers |
| Tiny trusted code base: **seL4 is formally verified** | Harder to design efficient servers |
| Easier to secure and to port | Less ecosystem and driver support |

**Where it matters:** QNX (cars, medical devices, nuclear plant controllers where "must never crash" is the requirement), seL4 (defense/aerospace), Fuchsia (Google's experimental OS), Apple's **Secure Enclave** firmware (L4-family).

### 1.10.4 Hybrid Kernel (Windows NT, macOS/iOS XNU)

A pragmatic compromise: microkernel-inspired *structure*, but with performance-critical services (file system, network stack, graphics drivers) kept **in kernel space** for speed.

```mermaid
flowchart TB
    subgraph US["User space"]
        APP["Applications"]
        SUBSYS["Environment subsystems / system services"]
    end
    subgraph KS["Kernel space (hybrid)"]
        EXEC["Executive services:<br/>I/O manager, memory mgr,<br/>security reference monitor"]
        DRV["Many drivers still in kernel"]
        MK["Microkernel core:<br/>scheduling, interrupts, sync"]
        HAL["Hardware Abstraction Layer"]
    end
    HW["Hardware"]
    APP --> SUBSYS --> EXEC
    EXEC --> MK
    EXEC --> DRV
    MK --> HAL --> HW
    DRV --> HAL
```

- **Windows NT**: Executive + microkernel + HAL, but device drivers and the graphics stack run in kernel mode.
- **macOS/iOS (XNU = "X is Not Unix")**: **Mach microkernel** (tasks, threads, IPC, virtual memory) + a **BSD layer** (POSIX API, filesystems, networking) + **IOKit** (drivers) all linked into the *same* kernel address space. Apple has been moving drivers out into user space (**DriverKit**, **System Extensions**) to improve stability and security.

### 1.10.5 Comparison Table

| Feature | Monolithic (Linux) | Microkernel (QNX, seL4) | Hybrid (Windows NT, XNU) |
|---------|--------------------|-------------------------|--------------------------|
| Code in Ring 0 | Everything | Minimal | Large, but structured |
| Performance | Highest | Lowest (IPC overhead) | High |
| Stability / fault isolation | Lower (driver bug = crash) | Highest | Medium |
| Security surface | Large | Small | Medium-large |
| Extensibility | Modules, eBPF | Add user-space servers | Drivers/extensions |
| Typical use | Servers, cloud, Android, supercomputers | Embedded/safety-critical | Desktops, phones, workstations |

### 1.10.6 Other Architectures (Bonus: Staff-Level Awareness)

| Design | Idea | Example |
|--------|------|---------|
| **Exokernel** | Kernel only *multiplexes and protects* hardware; apps (library OSes) manage resources themselves | MIT research |
| **Unikernel** | Single app + minimal OS library compiled into **one image** that runs on a hypervisor, with no user/kernel split | MirageOS, Unikraft |
| **Layered** | OS built in strict layers (old design; efficiency penalty) | THE, early designs |
| **Kernel-bypass** | Move the data path out of the kernel to user space for ultra-low latency | **DPDK**, **SPDK**, RDMA in HFT and storage engines |

> [!tip] Real-World Scenario: why the cloud is built on a monolithic kernel after all
> Despite microkernels being "cleaner", the cloud is overwhelmingly **Linux** because raw performance, the vast driver ecosystem, and tooling (eBPF, cgroups, namespaces) won. Where isolation matters more, companies add layers *around* Linux: **KVM + Firecracker** microVMs (AWS Lambda/Fargate), **gVisor** (Google; a user-space kernel that intercepts syscalls). Architects pick the isolation boundary to match the threat model.

---

## 1.11 Industry Problem Lab: Real Incidents Explained by Chapter 1

### Case 1: CrowdStrike outage (July 19, 2024): why kernel mode is dangerous

A faulty update to a security vendor's content file made its Windows **kernel-mode driver** read invalid memory. Because the driver ran in **Ring 0** and was loaded early in boot, the fault caused a **BSOD**, and the machine crashed again **on every reboot** (boot loop). Millions of Windows machines (airlines, hospitals, banks) were down at once.
- **Lessons:** (1) a Ring 0 bug takes down the whole machine, not just one app; (2) software loaded in early boot is a single point of failure; (3) staged rollouts/canaries matter. This incident revived the debate about moving security tooling out of the kernel (Linux eBPF-based agents, macOS System Extensions) and is the best modern argument for **microkernel-style isolation**.

### Case 2: Meltdown/Spectre (2018) and KPTI: when the CPU's speculation breaks the user/kernel wall

Out-of-order and speculative execution let user code *transiently* read kernel memory and leak it via cache timing, even though the U/S bit forbids it architecturally.
- **OS fix (KPTI/PTI):** stop mapping most kernel memory into user page tables; switch page tables (CR3) on each kernel entry/exit. **Cost:** every syscall/interrupt got more expensive (about 5-30% overhead on syscall-heavy workloads such as databases and I/O servers, depending on CPU generation and PCID support).
- **Lesson:** the "map the kernel into every process" optimization from Section 1.8.4 had a hidden price. Hardware and OS design are **coupled**, and security mitigations show up as `%sys` CPU and latency.

### Case 3: "Our API's CPU is 60% `sy`, and the throughput is low"

**Symptoms:** `top` shows `sy` very high, `us` low. **Diagnosis path:**
1. `strace -c -f -p <pid>` shows millions of `write`/`futex`/`clock_gettime` calls.
2. Cause candidates: unbuffered logging, tiny socket writes (disable Nagle? no: *batch* them), a lock under heavy contention (futex storms), or a container whose clock source forces real syscalls instead of vDSO.
3. **Fixes:** buffering/batching, async logging, `epoll` plus fewer threads, lock-free structures or sharded locks, check `clocksource`.

### Case 4: "Docker container as PID 1 is accumulating zombies and ignoring SIGTERM"

The app runs as PID 1 in its namespace. PID 1 gets **no default signal handlers** (the kernel ignores signals to PID 1 unless it installs handlers) and must **reap orphaned children**. A Java or shell entrypoint that does neither leaves zombies and fails to shut down gracefully (`docker stop` waits 10 s, then SIGKILL; Kubernetes pods show slow terminations).
- **Fix:** `docker run --init` / `tini` / `dumb-init`, or `exec java ...` in the entrypoint so the JVM *is* PID 1 and handles SIGTERM (shutdown hooks), plus proper signal propagation.

### Case 5: "After the kernel update, the server won't boot: `VFS: Unable to mount root fs`"

Walk the boot chain (Section 1.6): GRUB loaded the kernel fine, so firmware/bootloader are healthy; the kernel started but the **initramfs lacks the driver** (storage controller, LVM, RAID, or encrypted volume) to find the root device. **Fix:** boot an older kernel entry from GRUB, regenerate the initramfs (`dracut -f` / `update-initramfs -u`), verify `root=` and UUIDs in the kernel command line. A great interview answer because it *demonstrates the boot model*.

---

## 1.12 FAANG Interview POV

> [!quote] Interview Gold: how to answer
> Use the **three-layer format**: (1) what the application does, (2) what the kernel does, (3) what the hardware does. Then add one **trade-off** or **production consequence**. Keep each answer to about 60-90 seconds.

### Q1. "What happens between pressing the power button and getting a login prompt?" (Under-the-hood classic)

**Ideal answer.** The PSU asserts *Power Good*, and the CPU resets with its PC at the reset vector, which maps to firmware in flash. **UEFI** initializes RAM and devices (POST), then finds an EFI application on the **ESP** (verifying signatures if Secure Boot is on). That is the **bootloader (GRUB)**, which loads the **kernel and initramfs** into RAM and jumps to the kernel. The kernel switches to 64-bit mode, enables **paging**, sets up the **IDT** and syscall entry, initializes the scheduler and memory manager, probes devices, runs initramfs to find and mount the real root filesystem, then executes **PID 1 (systemd)**, which starts services in dependency order until it reaches the target that starts `sshd`/`getty`/the login manager. *(Bonus: on cloud VMs `cloud-init` runs; containers skip all of this because they share the running kernel.)*

### Q2. "Why can't a user program access hardware or other processes' memory directly? How is that enforced?" (Conceptual + hardware)

**Ideal answer.** Three hardware mechanisms: (1) **dual-mode operation**: device-touching instructions (`IN/OUT`, `MOV CR3`, `LIDT`, `HLT`) are *privileged* and fault in Ring 3; (2) **virtual memory protection**: each process has its own page tables selected by `CR3`, and kernel/device pages have the supervisor-only bit, so a process cannot even *form an address* for someone else's memory; (3) the **timer interrupt**, which guarantees the kernel can preempt any program. Programs request services via **system calls**, a gate that moves to Ring 0 at a kernel-defined address after which the kernel validates arguments and permissions.

### Q3. "Walk me through what happens when my Java code calls `inputStream.read()` on a file." (Trap: "what happens under the hood")

**Ideal answer.** The JVM (user mode) goes through JNI to libc `read`, which loads the syscall number into `RAX` and args into `RDI/RSI/RDX`, then executes `syscall`. The CPU saves the return PC, goes to Ring 0 and jumps to the address in `LSTAR`. The kernel saves registers, indexes the syscall table, converts the fd to a file object via the **VFS**, and checks the **page cache**. **Hit:** `copy_to_user` and return, with no context switch. **Miss:** the kernel submits a block request, marks the thread **waiting**, and the scheduler runs something else; the disk **DMAs** data into RAM and raises an **interrupt**; the handler wakes the thread; it is rescheduled, the data is copied to the user buffer, and `sysret` returns to Ring 3. *Production consequence:* that's why blocking threads cost memory but not CPU, why the page cache speeds up repeat reads, and why zero-copy (`sendfile`) helps.

### Q4. "What's the difference between an interrupt, a trap, and a system call? And between a mode switch and a context switch?" (Precision trap)

**Ideal answer.** An **interrupt** is *asynchronous* and caused by external hardware (timer, NIC, disk). A **trap/exception** is *synchronous*, caused by the current instruction: a **fault** (like a page fault, retried after fixing), a **trap** (like `syscall` or a breakpoint, resumes at the next instruction), or an **abort** (fatal). A **system call** is a *deliberate* trap used as the user-to-kernel API. All of them cause a **mode switch** (Ring 3 to Ring 0 on the same task). A **context switch** replaces the *running task* with another (saves/restores registers and possibly the address space). A syscall causes a context switch only if it blocks or the scheduler preempts on return.

### Q5. "Compare monolithic and microkernel designs. Why is Linux monolithic? Where would you choose a microkernel?" (Design trade-off)

**Ideal answer.** Monolithic puts all services in Ring 0 as plain function calls: **fastest**, but a driver bug can crash the whole OS and the attack surface is large. Microkernels keep only IPC, scheduling and memory primitives in Ring 0; drivers/filesystems are isolated user-space servers: **better fault isolation and security** but **IPC overhead**. Linux stays monolithic for performance and ecosystem, mitigating risk with modules, **eBPF**, **seccomp**, and virtualization (KVM/Firecracker) around it. I'd choose a microkernel (QNX/seL4) for safety-critical or high-assurance systems (automotive, medical, defense) where reliability beats peak throughput. Hybrid kernels (Windows NT, XNU) compromise by keeping hot paths in the kernel. *(Add the CrowdStrike example to show real-world awareness.)*

### Q6. "Containers don't boot an OS. So what actually is a container?" (Bridges to Chapter 9)

**Ideal answer.** A container is just a **normal Linux process** (Ring 3) started with **namespaces** (a restricted view of PIDs, mounts, network, users, hostname) and **cgroups** (CPU/memory/IO limits), usually plus **seccomp** filters and a layered root filesystem. It shares the **host kernel**, so starts in milliseconds but has a weaker isolation boundary than a VM, whose guest has its own kernel behind a hypervisor.

### Q7. "What is an operating system? What are its goals and core functions?" (Fundamentals: the opener)
**Ideal answer.** An OS is **system software that manages the hardware resources and gives programs and users clean abstractions and services**. Two complementary views: a **resource manager** (it allocates, arbitrates, protects and accounts for the CPU, memory, storage and devices, sharing them by **time multiplexing** (CPU, printer) and **space multiplexing** (RAM, disk)) and an **extended machine** (it hides messy hardware behind processes, virtual memory, files and sockets). Its goals are **convenience and efficiency** (which pull against each other) plus **protection, fairness, reliability and portability**; a key design rule is **separating mechanism from policy**. The five core functions are **process management, memory management, file-system management, device/I-O management, and security/protection**. Then show you know the boundaries: the **kernel** is the privileged core, while the **shell**, utilities and libraries are user-space programs, and a **distribution** (Ubuntu) bundles kernel + userland. *Close with the `cat file` example that touches all five functions.*

### Q8. "Multiprogramming vs multitasking vs multiprocessing vs multithreading?" (Classic trap)
**Ideal answer.** **Multiprogramming**: several programs in memory, the CPU switches **only when one blocks on I/O**, to **maximize utilization** (`1 - p^n` for I/O-wait fraction `p` and `n` programs: with `p = 0.8`, 4 programs give 59%, 10 give 89%). **Multitasking (time-sharing)**: multiprogramming **plus a timer interrupt for preemption**, to **minimize response time** so everything feels simultaneous on one core. **Multiprocessing**: **multiple CPUs/cores executing truly in parallel** (SMP, AMP, NUMA). **Multithreading**: **multiple threads inside one process** sharing its address space. They are independent axes: a laptop is multiprogrammed *and* multitasking *and* multiprocessing, and a Java service adds multithreading on top. Concurrency (interleaving) is not parallelism (simultaneous).

### Q9. "Compare network vs distributed OS, hard vs soft real-time, and batch vs time-sharing. Which would you pick for X?" (Types)
**Ideal answer.** A **network OS** gives each machine its own full OS with **explicit** remote access (`ssh`, NFS mounts); a **distributed OS** makes many machines look like **one system with transparency** (location, migration, failure). In practice the industry runs Linux nodes plus middleware (Kubernetes, Borg) rather than a true distributed kernel. **Hard real-time**: a missed deadline is **catastrophic** (pacemaker, airbag, flight control), so it needs a **certified RTOS** (VxWorks, QNX, FreeRTOS) with bounded latency and analyzable scheduling (**Rate Monotonic**, **EDF**); **soft real-time**: a late result just degrades quality (video streaming, audio, games), which a general-purpose OS with priorities handles. **Batch** optimizes **throughput** for non-interactive work (z/OS, Slurm, nightly ETL, with spooling decoupling slow I/O); **time-sharing** optimizes **response time** for interactive users. Picking: *throughput for bulk work, interactivity for users, determinism for safety, power and sandboxing for mobile, minimal footprint for embedded.* The organizing idea: **each type exists because a constraint (idle CPU, interactivity, multicore, deadlines, battery, many machines) changed what to optimize.**

### Q10. "What does a graceful shutdown do, and why does pulling the power cord corrupt data?" (Under the hood)
**Ideal answer.** A graceful shutdown **drains RAM state to stable storage, then asks the hardware to cut power**: (1) stop services in reverse dependency order with **`SIGTERM`**, so apps flush buffers and close connections (Java shutdown hooks run); (2) after a grace period (systemd's default **90 s**) send **`SIGKILL`** to stragglers, then to every remaining process; (3) **`sync()`** writes all dirty pages and metadata and commits the journal; (4) `swapoff` and **unmount file systems** so each is marked **clean**; (5) flush the device write caches; (6) the **`reboot(POWER_OFF)`** syscall runs driver shutdown hooks and finally writes the sleep type into the **ACPI PM1 control register**, so the platform cuts power (software cannot switch off the power rails itself). Pulling the cord skips all of that: **dirty pages in the page cache are lost** (Linux may hold data for ~30 s), **multi-step metadata updates are cut mid-way** (journaling restores *structure*, not un-synced data), **disk volatile caches vanish** unless the drive has power-loss protection, writes can be **torn**, and databases need crash recovery. *Production tie-in:* the same `SIGTERM` then grace then `SIGKILL` pattern governs `docker stop` (10 s) and Kubernetes (30 s), so services must handle `SIGTERM`.

### Q11. "What happens during a kernel panic, and why does the OS halt instead of continuing?" (Trap)
**Ideal answer.** The kernel runs in **Ring 0 in one shared address space**, so when it detects an **unrecoverable fault in its own code or state** (a NULL dereference in kernel mode, `BUG_ON`, a machine-check hardware error, failure to mount root, PID 1 dying, a lockup watchdog), it can no longer trust its data structures, allocator or file-system code. Continuing could **corrupt disks silently or break security checks**, so it applies the **fail-stop principle**. The `panic()` path: disable interrupts and preemption, **print the oops, registers and call trace**, **stop the other CPUs**, optionally **`kexec` into a preloaded `kdump` crash kernel** that saves the memory image (`vmcore`) for post-mortem, then either **reboot after `kernel.panic=N` seconds** or **hang forever**. The message says *"not syncing"* because it **deliberately does not flush file systems**, so un-`fsync`ed data is lost. Windows does the same with a **BSOD/bug check** (stop code, memory dump, auto-restart). A user-process crash only kills that process, but a kernel panic takes **every container on the host** with it (shared kernel). Fleets set `panic_on_oops` and `kernel.panic=10` to **fail fast and reboot**, and keep kdump for root-causing.

### Q12. "Sleep vs hibernate? Cold vs warm boot vs kexec?" (Power and restart)
**Ideal answer.** **Sleep (ACPI S3, suspend-to-RAM)**: the CPU and most devices lose power, **DRAM stays powered in self-refresh**, and resume is fast (about 1-3 s) but **everything unsaved is lost if power fails**. **Hibernate (S4)**: the kernel **snapshots RAM to disk** (swap or a hibernation file) and powers off completely (zero draw); on next power-on the kernel finds the image and **restores memory and registers**, so it **survives power loss** but resumes slower. **Hybrid sleep** does both. **Cold boot** removes power (full POST, RAM cleared); **warm boot** resets without removing power (faster; RAM may still hold old data, the basis of cold-boot attacks); **`kexec`** jumps from the running kernel straight into a new one, **skipping firmware, POST and the bootloader** (saves minutes on big servers; also how `kdump` boots its crash kernel), but it doesn't reset hardware or re-run firmware. Cloud notes: EC2 **reboot** keeps the host, **stop/start** moves hosts, and **EC2 Hibernate** saves RAM to EBS.


### Bonus Rapid-Fire (Answer in One Sentence Each)

| Question | One-line answer |
|----------|-----------------|
| What is the PC? | Register holding the address of the next instruction; changed by jumps, calls, interrupts. |
| Why do we need a stack pointer? | Tracks the top of the thread's call stack so function calls, returns and locals work. |
| What is `CR3`? | Holds the physical address of the current page-table root, so writing it switches address spaces. |
| What's PID 1's special duty? | Runs first in user space, adopts and reaps orphans, and killing it panics the kernel. |
| What is the vDSO? | A kernel-provided user-space page that makes `clock_gettime` etc. avoid the syscall. |
| Which kernel type is Windows? Linux? macOS? | Hybrid (NT), monolithic with modules (Linux), hybrid (XNU: Mach + BSD). |
| Is a page fault always an error? | No. Most are normal events for demand paging, CoW and `mmap`; only invalid access leads to `SIGSEGV`. |
| What is KPTI? | Kernel page-table isolation, the Meltdown mitigation that unmaps kernel memory from user page tables, adding syscall overhead. |
| `us` vs `sy` in `top`? | CPU time in user mode vs kernel mode. |
| What lets the kernel regain control from `while(true){}`? | The hardware timer interrupt (preemption). |
| Define an OS in one line. | System software that manages hardware resources and gives programs clean abstractions and services. |
| Multiprogramming vs multitasking? | Multiprogramming switches on I/O wait (utilization); multitasking adds timer preemption (responsiveness). |
| Multiprogramming CPU utilization? | `1 - p^n` (p = I/O-wait fraction, n = programs in memory). |
| What is spooling? | Buffering input/output on disk so slow devices overlap with CPU work. |
| Hard vs soft real-time? | Hard: a missed deadline is catastrophic; soft: it only degrades quality. |
| Is Linux a hard real-time OS? | No (soft real-time); `PREEMPT_RT` (mainline since 6.12) tightens latency. |
| `SIGTERM` vs `SIGKILL`? | Catchable polite request vs uncatchable immediate kill. |
| What does `sync` do? | Flushes dirty pages and metadata to disk. |
| Why "not syncing" in a panic message? | The panic path deliberately skips flushing file systems. |
| What does ACPI do? | Lets firmware describe hardware and lets the OS drive sleep and power-off states. |
| S3 vs S4? | S3: state in powered RAM (fast, lost on power loss). S4: state on disk (slower, survives). |
| What is kexec? | Jumping directly into a new kernel, skipping firmware and bootloader. |

---

## 1.13 Chapter 1 Cheat Sheet

> [!summary] Key Takeaways
> 1. A program is **bytes in RAM**; the CPU runs a **fetch-decode-execute** loop driven by the **PC**. State of a running task = **registers + memory**.
> 2. **Registers** exist because only they are fast enough to feed the ALU; **PC** = where, **SP** = stack top, **IR** = what is being decoded, **CR3** = which address space.
> 3. The memory hierarchy spans ~1 ns (L1) to ~10 ms (HDD); **locality and cache lines** often matter more than algorithmic constants.
> 4. **Boot chain:** reset vector, UEFI/POST, bootloader (GRUB), kernel (+initramfs), PID 1 (systemd), services. Each failure symptom maps to a stage.
> 5. **Dual-mode** protection = privileged instructions + MMU page permissions + timer interrupt. Apps reach the kernel only through **system calls**.
> 6. **Interrupts** are async (devices); **exceptions** are sync (faults, traps, aborts); **syscalls** are deliberate traps. All use the **IDT** or `LSTAR` to enter the kernel at a kernel-chosen address.
> 7. **Mode switch is not context switch.** Syscalls are cheap-ish but add up; reduce them with buffering, batching, `epoll`, `io_uring`, vDSO, futex.
> 8. **Linux = monolithic + modules + eBPF**, **Windows NT/XNU = hybrid**, **QNX/seL4 = microkernel**. Containers share one kernel; VMs have their own.
> 9. **An OS is a resource manager plus an abstraction layer**; goals: convenience vs efficiency (plus protection, fairness, reliability); separate **mechanism from policy**. Five core functions: **process, memory, file system, device/I-O, security/protection**. Kernel is not shell is not distribution.
> 10. **Types of OS:** batch (+ spooling), multiprogramming (utilization `1 - p^n`), multitasking (timer preemption), multiprocessing (SMP/AMP/NUMA), network vs distributed (explicit vs transparent), RTOS (hard/firm/soft: determinism), embedded and mobile. Each exists because a constraint changed what to optimize.
> 11. **Lifecycle:** graceful shutdown = `SIGTERM`, grace, `SIGKILL`, stop services, `sync`, unmount clean, ACPI power-off. Hard power-off loses dirty pages and dirties the FS. Reboot = cold / warm / `kexec`. **S3** keeps state in RAM, **S4** writes it to disk. **Kernel panic** is fail-stop ("not syncing"); `kdump` captures memory; BSOD is the Windows analogue.

```mermaid
flowchart LR
    APP["App Ring 3"] -- "syscall / fault / interrupt" --> KER["Kernel Ring 0"]
    KER -- "sysret / iret" --> APP
    KER -- "programs and controls" --> HW["Hardware"]
    HW -- "interrupts" --> KER
```

### Spaced-Repetition Flashcards (Obsidian *Spaced Repetition* plugin format)

What does the Program Counter hold?::The address of the next instruction to fetch.
Why does the CPU have registers when it has caches?::Registers are wired directly to the ALU with no addressing, so operands arrive in under a cycle; even L1 takes several cycles.
Name 3 privileged instructions.::`HLT`, `MOV CR3`, `LIDT`, `IN`/`OUT`, `CLI`/`STI` (any three).
What makes the kernel regain control from an infinite user loop?::The hardware timer interrupt.
What register picks the syscall in x86-64 Linux?::`RAX` holds the syscall number; args go in `RDI, RSI, RDX, R10, R8, R9`.
Difference between interrupt and exception?::Interrupts are asynchronous and from devices; exceptions are synchronous and caused by the executing instruction.
Is a page fault always a bug?::No; it is the normal mechanism behind demand paging, copy-on-write and `mmap`.
What is PID 1 and why special?::The first user-space process (systemd); reaps orphans; if it dies the kernel panics.
Mode switch vs context switch?::Mode switch changes privilege within the same task; context switch swaps the running task.
Which kernel design is Linux?::Monolithic with loadable modules (plus eBPF for safe extension).
What is a unikernel?::A single app plus minimal OS library compiled into one image, running without a user/kernel split.
Why can a container escape be worse than a VM escape?::Containers share the host kernel, so a kernel bug breaks isolation; a VM adds a hypervisor boundary.
Define an operating system.::System software that manages hardware resources and provides abstractions and services to programs and users.
Resource manager vs extended machine view?::Resource manager allocates and protects CPU, memory, storage and devices; extended machine hides hardware behind clean abstractions (process, file, socket).
Time multiplexing vs space multiplexing?::Time: take turns (CPU, printer). Space: each gets a part at once (RAM, disk).
What is spooling?::Using disk as a buffer so slow I/O devices overlap with CPU work (input and output spools).
Multiprogramming CPU utilization formula?::1 - p^n (p = I/O wait fraction, n = degree of multiprogramming).
Multiprogramming vs multitasking?::Multiprogramming switches when a program blocks on I/O; multitasking adds timer-driven preemption for responsiveness.
Network OS vs distributed OS?::Network OS: separate OSes with explicit remote access. Distributed OS: many machines appear as one system with transparency.
Hard vs soft real-time?::Hard: missing a deadline is catastrophic (pacemaker). Soft: late results degrade quality (streaming).
SIGTERM vs SIGKILL?::SIGTERM can be caught for cleanup; SIGKILL cannot be caught and kills immediately.
What does sync() do?::Flushes dirty pages and metadata from the page cache to disk.
Why does pulling the plug corrupt data?::Dirty pages and disk caches are lost and multi-step metadata updates may be interrupted.
S3 vs S4?::S3 (sleep) keeps state in powered RAM, fast resume, lost if power fails; S4 (hibernate) saves RAM to disk, zero power, survives power loss.
What is kexec?::Loading and jumping to a new kernel directly, skipping firmware and bootloader.
Cold boot vs warm boot?::Cold: power removed and restored. Warm: reset without removing power.
What does "Kernel panic - not syncing" mean?::The kernel hit an unrecoverable error and halts without flushing file systems.
Why does the kernel halt on a panic?::Its own state is corrupt, and continuing risks data corruption and security failures (fail-stop).
What is kdump?::A preloaded crash kernel (via kexec) that saves a memory image (vmcore) after a panic.
What is ACPI?::The standard through which firmware describes hardware and the OS controls power states and power-off.

### Self-Check Before Moving On

- [ ] I can draw the fetch-decode-execute loop and mark where interrupts are checked.
- [ ] I can narrate the boot chain and name one failure symptom per stage.
- [ ] I can draw the `read()` sequence diagram from memory, including the page-cache hit/miss branches.
- [ ] I can explain mode switch vs context switch and give a case where a syscall does *not* context switch.
- [ ] I can state two reasons Linux is monolithic and one scenario favoring a microkernel.
- [ ] I ran the `strace` and `systemd-analyze` labs at least once.
- [ ] I can define an OS, explain the resource-manager and abstraction views, and list the five core functions.
- [ ] I can compare all OS types, compute multiprogramming utilization, and justify why each type exists.
- [ ] I can narrate graceful shutdown, hard power-off, cold/warm/`kexec` reboot, S3 vs S4, and a kernel panic with `kdump`.

### Forward Links (Preview of What Comes Next)

- The **timer interrupt** and **blocking syscalls** are the two triggers for [[Context Switching]] and the scheduler (Chapters 2 and 3).
- **CR3 switching**, the **U/S bit** and **page faults** are the seeds of [[Virtual Memory]] and [[Paging]] (Chapter 6).
- **futex** is the primitive beneath [[Mutex]] and `synchronized` (Chapter 4).
- **epoll, sendfile, io_uring, DMA** are expanded in Chapter 8.
- **Namespaces and cgroups** get a full treatment in Chapter 9.
- Thread pools and the executor shutdown recipe mirror the OS shutdown sequence (`SIGTERM`, grace, `SIGKILL`): Chapter 4.

---

> [!success] Chapter 1 complete
> Continue with **Chapter 2: Processes, Threads and Context Switching**.


---
---

# Chapter 2 - Processes, Threads and Context Switching
### How the OS turns one CPU into many, and how Java threads map onto it

**Chapter goals.** Explain what a process *physically is* in memory and in kernel data structures; trace every state transition; describe a context switch register by register and justify its cost; use `fork/exec/wait` correctly (and explain zombies and orphans); state precisely what threads share; map Java platform threads and virtual threads onto OS threads; and choose the right IPC mechanism for a given system.

```mermaid
flowchart LR
    A["2.1 Program vs Process<br/>Memory layout"] --> B["2.2 States and PCB"]
    B --> C["2.3 Context switching"]
    C --> D["2.4 fork, exec, wait<br/>Zombies, Orphans"]
    D --> E["2.5 Processes vs Threads"]
    E --> F["2.6 User vs Kernel threads<br/>Java and Virtual Threads"]
    F --> G["2.7 IPC"]
    G --> H["2.8 Industry lab"]
    H --> I["2.9 Interview POV"]
```

---

## 2.1 Program vs. Process and the Memory Layout

### 2.1.1 Core Concept

- A **program** is *passive*: a file on disk (an ELF binary on Linux, a `.jar` for the JVM). Bytes that sit there doing nothing.
- A **process** is the *active instance* of a program: the program loaded into memory **plus** the kernel's bookkeeping about it (open files, registers, address space, credentials). One program can have many simultaneous processes (ten `chrome` processes, one binary).

**Why does the process abstraction exist?** Because the hardware has one set of registers per core and one pool of RAM. The OS needs a unit that it can **pause, resume, isolate, account for and kill**. A process bundles the two illusions the OS gives you:
1. **Private CPU** (the illusion that your code runs uninterrupted), implemented by scheduling and [[Context Switching]].
2. **Private memory** (the illusion that you own all addresses), implemented by virtual memory (Chapter 6).

### 2.1.2 Memory Layout of a Process (64-bit Linux)

```mermaid
flowchart TB
    subgraph PROC["Virtual address space of one process: high addresses at the top"]
        direction TB
        KS["Kernel space<br/>not accessible from user mode"]
        ST["STACK (grows DOWN)<br/>locals, return addresses, one per thread"]
        GAP1["... unmapped gap, guard pages ..."]
        MM["MEMORY-MAPPED REGION (mmap)<br/>shared libraries (libc.so), mmap'd files, thread stacks, JVM heap"]
        GAP2["... unmapped gap ..."]
        HP["HEAP (grows UP via brk)<br/>malloc / new for small allocations"]
        BSS["BSS: uninitialized globals, zero-filled"]
        DATA["DATA: initialized globals and statics"]
        TXT["TEXT: machine code, read-only and executable"]
    end
    KS --- ST --- GAP1 --- MM --- GAP2 --- HP --- BSS --- DATA --- TXT
```

| Segment | Contents | Permissions | Notes |
|---------|----------|-------------|-------|
| **Text (code)** | Machine instructions | Read + Execute, **not writable** | Shared between processes of the same binary (one physical copy) |
| **Data** | Initialized globals/statics (`int x = 5;` at file scope) | Read + Write | Loaded from the file |
| **BSS** | Uninitialized globals | Read + Write | Not stored in the file; the OS zero-fills pages on first touch |
| **Heap** | Dynamic allocations (`malloc`) | Read + Write | Grows upward; large `malloc`s use `mmap` instead of `brk` |
| **mmap region** | Shared libraries, memory-mapped files, big allocations | Varies | Where `libc`, the JVM heap and thread stacks usually live |
| **Stack** | Call frames, locals, return addresses | Read + Write, **non-executable (NX)** | Grows downward; one **per thread** |

> [!info] Under the Hood: what the OS does on `exec`
> The kernel does **not** read the whole binary into RAM. It *maps* the ELF segments into the address space (`mmap`-style) and jumps to the entry point. Pages are loaded **lazily on first access** (a page fault pulls the page from disk/page cache; Chapter 6). That is why a 2 GB binary can "start" instantly. Security features: **ASLR** randomizes stack/heap/mmap base addresses each run; **NX** forbids executing the stack and heap; **stack canaries** detect overflows.

> [!tip] Real-World Scenario: What a JVM process looks like
> A Java service is **one OS process** whose address space contains: the **Java heap** (a huge reserved `mmap` region, committed lazily), **Metaspace** (class metadata), the **code cache** (JIT-compiled machine code), **one native stack per thread** (default 1 MB each), **direct ByteBuffers** (off-heap, used by Netty/Kafka), and **GC data structures**. This is why a container with `-Xmx2g` can still be OOM-killed by the kernel at 3 GB: **RSS = heap + metaspace + code cache + thread stacks + direct memory + native libs**. Inspect it with `pmap -x <pid>`, `cat /proc/<pid>/smaps_rollup`, or JVM's `-XX:NativeMemoryTracking=summary`.

```bash
# Lab: look at a real process layout
cat /proc/$$/maps | head -20        # $$ = your shell's PID: see text/heap/stack/libs
pmap -x $$ | tail -5                # sizes (virtual vs resident)
ls -l /proc/$$/exe /proc/$$/fd      # the binary and the open file descriptors
```

> [!warning] Common Trap
> "Stack grows down and heap grows up, so they collide." On modern 64-bit systems they are separated by an astronomically large gap; the real limits are **`ulimit -s`** (main-thread stack, typically 8 MB), `-Xss` for Java threads, and RAM/cgroup limits for the heap.

---

## 2.2 Process States and the Process Control Block (PCB)

### 2.2.1 The Five-State Model

At any instant, a process is in exactly one of these states. Understanding *which events cause which transitions* is the key to understanding scheduling and I/O.

```mermaid
stateDiagram-v2
    [*] --> New: fork() creates the process
    New --> Ready: Admitted (resources allocated, PCB created)
    Ready --> Running: Scheduler dispatch (CPU assigned)
    Running --> Ready: Preempted (time slice expired or higher priority arrived)
    Running --> Waiting: Blocks (I/O, lock, sleep, wait for child)
    Waiting --> Ready: Event completes (I/O done interrupt, lock released)
    Running --> Terminated: exit() or killed
    Terminated --> [*]: Parent reaps via wait()
```

| Transition | Trigger | Who causes it |
|------------|---------|---------------|
| Ready to Running | **Dispatch** | The scheduler picks it from the run queue |
| Running to Ready | **Preemption** | Timer interrupt (slice expired) or a higher-priority task became runnable |
| Running to Waiting | **Blocking call** | The process itself (`read` on an empty socket, `sleep`, `lock`) |
| Waiting to Ready | **Wake-up** | An interrupt handler or another thread signals the event |
| Waiting to Running | **Never directly** | A woken process must go through Ready and be scheduled |

> [!warning] Common Trap
> There is **no** `Waiting -> Running` arrow. After the I/O completes the process is only *runnable*; it still has to win the CPU. This is why, under CPU saturation, a service's **I/O latency inflates**: the wake-up is instant but the wait in the **run queue** is long.

**Linux's actual states** (visible in `ps` and `top` as the `STAT`/`S` column):

| Code | Name | Meaning |
|------|------|---------|
| `R` | Running/Runnable | On a CPU or in the run queue |
| `S` | Interruptible sleep | Waiting for an event; can be woken by signals (most idle processes) |
| `D` | **Uninterruptible sleep** | Waiting on I/O in the kernel; **cannot be killed**, even by `kill -9`, until the I/O returns. Counts toward **load average** |
| `T` | Stopped | `SIGSTOP`/Ctrl-Z or being traced by a debugger |
| `Z` | **Zombie** | Exited, but parent has not yet called `wait()` |

> [!tip] Real-World Scenario: "Load average is 40 but CPU is idle"
> On Linux, **load average counts `R` plus `D` tasks**. A hung NFS mount or a dying disk piles up threads in `D` state: load skyrockets while CPU usage is near zero and `kill -9` does nothing. Find them with `ps -eo state,pid,wchan:30,cmd | awk '$1=="D"'` and check `dmesg` and `iostat -x 1`. Interviewers love this because it proves you know load average is *not* CPU utilization.

### 2.2.2 The Process Control Block (PCB)

The [[Process Control Block (PCB)]] is the kernel's data structure that **represents a process**. When the process is not running, the PCB *is* the process: it stores everything needed to resume it. In Linux the PCB is `struct task_struct` (several KB).

| Field group | Contents |
|-------------|----------|
| **Identity** | PID, PPID (parent), process group, session, UID/GID, capabilities |
| **State** | Running/ready/waiting/zombie... plus exit code |
| **CPU context** | Saved registers: **PC**, **SP**, general-purpose, flags, FPU/SIMD state |
| **Scheduling info** | Priority/nice, `vruntime` (CFS), time slice used, CPU affinity, run-queue links |
| **Memory management** | Pointer to the address-space descriptor (`mm_struct`: page-table root, memory regions list) |
| **I/O and files** | **File descriptor table** (pointers to open file descriptions), current dir, root |
| **Signals** | Pending signals, handlers, masks |
| **Accounting** | CPU time (user/sys), page faults, context switch counts |
| **Relationships** | Parent, children, thread group |
| **Namespaces and cgroup** | Which PID/net/mount namespaces and which cgroup it belongs to (Chapter 9) |

> [!info] Under the Hood: PCB and the kernel stack
> Each task also has a small **kernel stack** (16 KB on x86-64 Linux) used while the task executes in kernel mode (syscalls, interrupts). A context switch is essentially "save this task's registers into its PCB/kernel stack, load the other's". Everything you can see about a process lives in `/proc/<pid>/` (`status`, `stat`, `fd/`, `maps`, `limits`, `sched`).

```bash
grep -E 'State|Threads|voluntary_ctxt|nonvoluntary_ctxt|VmRSS' /proc/$$/status
ls /proc/$$/fd           # open file descriptors (0 stdin, 1 stdout, 2 stderr, ...)
cat /proc/$$/limits      # per-process ulimits
```

> [!quote] Interview Gold
> "In Linux there is no separate 'process' versus 'thread' structure. Both are `task_struct`s; the difference is *what they share* (decided by `clone()` flags). The scheduler schedules **tasks**, i.e., threads."

---

## 2.3 Context Switching

### 2.3.1 Definition and Why It Exists

A **[[Context Switching|context switch]]** is the act of **stopping one task and starting another** on the same CPU core: save the outgoing task's execution state, load the incoming task's state. It exists because we want more runnable tasks than cores (time-sharing) and because blocked tasks (waiting for I/O) should *yield* the CPU instead of wasting it.

**Two flavors:**
- **Voluntary**: the task blocks (I/O, lock, `sleep`, `yield`). Counted as `voluntary_ctxt_switches`.
- **Involuntary**: the kernel forces it (time slice expired, higher-priority task woke). Counted as `nonvoluntary_ctxt_switches`.

> [!tip] Reading the counters
> High **voluntary** switches means the app is I/O- or lock-bound (it keeps waiting). High **involuntary** switches means **CPU contention** (more runnable threads than cores). This one distinction diagnoses many production issues.

### 2.3.2 Exact Mechanics, Step by Step

```mermaid
sequenceDiagram
    autonumber
    participant A as Process A (running)
    participant HW as CPU hardware
    participant K as Kernel scheduler
    participant B as Process B (ready)

    A->>HW: Executing user instructions
    HW->>K: Timer interrupt fires, or A makes a blocking syscall
    Note over HW,K: Mode switch to Ring 0<br/>CPU pushes A's PC, flags, SP onto A's kernel stack
    K->>K: Save A's remaining registers into its PCB / kernel stack
    K->>K: Update A's state (Ready or Waiting), charge CPU time
    K->>K: schedule(): pick next task by policy (B)
    K->>K: Switch address space: load B's page-table root into CR3<br/>(skipped if same process, i.e. threads)
    K->>K: Switch kernel stack pointer to B's, restore B's registers
    Note over K,B: B's saved PC and SP are restored last
    K->>B: Return to user mode (iret / sysret)
    B->>HW: B resumes exactly where it stopped
```

What is saved/restored:

| Item | Saved/restored? | Notes |
|------|-----------------|-------|
| General-purpose registers, **PC**, **SP**, flags | Yes | The core of the switch |
| FPU / SSE / AVX state | Yes (can be lazy) | Large (AVX-512 state is ~2 KB); cost is non-trivial for vector-heavy code |
| **Page-table base (CR3)** | Yes, **only on process switch** | Thread-to-thread switch inside one process skips this (same address space) |
| Kernel stack pointer | Yes | Each task has its own kernel stack |
| Thread-local storage base (`FS`) | Yes | So `ThreadLocal`/`errno` stay per-thread |
| Cache contents | **No, but they become stale** | The *indirect cost* (below) |

### 2.3.3 Why It Is Expensive

**Direct cost** (roughly 1 to 5 microseconds on modern hardware): entering the kernel, saving/restoring state, running the scheduler's pick logic, switching stacks.

**Indirect cost (often larger):** the new task's working set is *not in the CPU caches* (L1/L2 hold the old task's data), so it suffers a burst of **cache misses**. If the address space changed, the **[[TLB (Translation Lookaside Buffer)]]** (cache of address translations) is invalidated or partly useless, causing slow **page-table walks** on every new page touched. Branch predictor state is also polluted. Modern CPUs reduce the TLB penalty with **PCID/ASID tags** so entries from different address spaces can coexist, but mitigations for Spectre-class bugs can add costs back.

| Switch type | Cost ordering |
|-------------|----------------|
| Thread to thread, **same process** | Cheapest of the kernel-level switches (no address space change, TLB mostly preserved) |
| Process to process | More expensive (CR3 change, TLB effects, colder caches) |
| User-level thread switch (virtual thread, goroutine) | Cheapest: no kernel entry at all (see 2.6) |
| VM to VM | Most expensive (hypervisor world switch, many structures) |

> [!info] Under the Hood: "Why not just switch very rapidly for fairness?"
> Because the overhead is **pure waste** (no useful work during a switch). If a switch costs ~5 microseconds and the slice is 10 microseconds, a third of the CPU is spent switching. This is the exact tension in the **[[Time Quantum]]** choice in Chapter 3.

```bash
# Lab: measure context switches
vmstat 1 5                                # 'cs' column = system-wide switches/second, 'in' = interrupts
pidstat -w -p <PID> 1 5                   # cswch/s (voluntary), nvcswch/s (involuntary)
grep ctxt /proc/<PID>/status              # cumulative counters
perf stat -e context-switches,cpu-migrations,page-faults -p <PID> -- sleep 5
```

> [!tip] Real-World Scenario: "We scaled the thread pool from 50 to 2000 and got *slower*"
> A CPU-bound service with a 2000-thread pool on a 16-core machine: `vmstat` shows `cs` in the hundreds of thousands per second, `us` is high but throughput falls, p99 latency spikes. **Cause:** too many runnable threads, so involuntary context switches, cache thrashing and run-queue waits dominate. **Rule of thumb:** CPU-bound pool size is about `cores + 1`; I/O-bound pool size is about `cores x (1 + wait_time / compute_time)`; or use virtual threads/async I/O so blocked tasks do not hold OS threads. Also **CPU migrations** (`perf stat`) hurt caches, so pinning/affinity (`taskset`, NUMA awareness) matters for latency-critical systems (trading systems, Netty event loops).

> [!warning] Common Trap
> "Context switch = system call?" No (Chapter 1). And "does a thread switch inside one process flush the TLB?" Not for the user address space, since the page tables are the same, so it is cheaper than a process switch.

---

## 2.4 Process Creation and Lifecycle: `fork()`, `exec()`, `wait()`, Zombies and Orphans

### 2.4.1 Unix Philosophy: Create by Cloning, Then Replace

Unix separates "create a process" (`fork`) from "load a new program" (`exec`). This lets the shell set up **redirections, pipes and environment in the child between the two calls**, which is why `ls > out.txt | wc` is trivial to implement.

| Call | What it does | Returns |
|------|--------------|---------|
| `fork()` | Creates a **near-identical copy** of the calling process (new PID, copy of the address space and fd table) | **Twice**: child PID in the parent; `0` in the child; `-1` on error |
| `exec*()` (`execve`) | **Replaces** the current process image with a new program (same PID); old memory is discarded, stack/heap rebuilt | Never returns on success |
| `wait()/waitpid()` | Parent blocks until a child exits and **collects its exit status** (reaping) | Child PID and status |
| `exit()` | Terminate: close fds, free memory, notify parent with `SIGCHLD`; the PCB stays as a **zombie** until reaped | N/A |

```mermaid
sequenceDiagram
    participant Sh as Shell (parent)
    participant K as Kernel
    participant Ch as Child process

    Sh->>K: fork()
    K-->>Sh: returns child PID (e.g. 4242)
    K-->>Ch: returns 0 (child is a copy of the shell)
    Note over Sh,Ch: Copy-on-write: both share physical pages until someone writes
    Sh->>K: waitpid(4242)  (parent blocks, state = Waiting)
    Ch->>Ch: Set up redirections: dup2(), close(), chdir()
    Ch->>K: execve("/bin/ls", args)
    Note over Ch,K: Kernel discards the shell image<br/>maps /bin/ls, resets stack, heap
    Ch->>Ch: ls runs...
    Ch->>K: exit(0)
    K-->>Sh: SIGCHLD, waitpid returns exit status
    Note over K: PCB freed after parent reaps (zombie ends)
```

Illustrative C pseudocode (the Unix API is C; Java wraps it for you):

```c
pid_t pid = fork();
if (pid == 0) {                   // child
    execl("/bin/ls", "ls", "-l", NULL);
    _exit(127);                   // only reached if exec failed
} else if (pid > 0) {             // parent
    int status;
    waitpid(pid, &status, 0);     // reap the child
}
```

### 2.4.2 Copy-on-Write: Why `fork()` Isn't Insanely Expensive

Naively copying a 10 GB address space on every `fork` would be hopeless. Instead, the kernel **copies only the page tables** and marks every shared page **read-only**. Parent and child point at the *same physical frames*. When either writes, the CPU raises a page fault; the kernel allocates a new frame, copies that single 4 KB page, and remaps it writable. **Pages are duplicated only when modified** ([[Virtual Memory]] details in Chapter 6).

> [!tip] Real-World Scenario: Redis `BGSAVE` / AOF rewrite
> Redis snapshots by calling `fork()`. The child writes a consistent point-in-time view to disk while the parent keeps serving writes. CoW makes this cheap **until** the parent modifies many pages: each write copies a page, so memory can **nearly double**. Two classic production problems: (1) **`fork()` latency** on a very large instance (copying huge page tables can stall the main thread for tens to hundreds of ms), and (2) **Transparent Huge Pages** making each CoW copy 2 MB instead of 4 KB, causing latency spikes and memory blow-up (Redis docs recommend disabling THP). Also `vm.overcommit_memory=1` is commonly needed so the `fork` itself is not refused. Great answer for "why does Redis memory spike during persistence?"

> [!info] Under the Hood: `vfork`, `posix_spawn`, `clone`
> `fork` of a big process still costs time (page-table copy). `vfork` (child borrows the parent's address space until `exec`) and **`posix_spawn`** avoid it. **Java's `ProcessBuilder` uses `posix_spawn` via a helper (jspawnhelper) on Linux** rather than a plain fork of the (possibly huge) JVM. Under the hood Linux implements `fork`, `vfork` and thread creation all with the **`clone()`** syscall and different flags.

### 2.4.3 Zombie Processes

A **zombie** (state `Z`, shown as `<defunct>`) is a process that has **already exited** but whose **PCB entry remains** so the parent can still read its **exit status**. It holds **no memory or CPU**, only a PID slot and a tiny kernel struct. It disappears when the parent calls `wait()`.

- **Why they exist:** the exit status must be stored somewhere until the parent asks. The kernel can't discard it.
- **Why they matter:** a parent that never reaps (a bug) leaks zombies; enough of them exhaust the **PID table** (`kernel.pid_max`, default 32768 or up to 4M), so `fork` fails with `EAGAIN` ("Resource temporarily unavailable").
- **You cannot `kill` a zombie** (it is already dead). Fix the parent (make it call `wait`/handle `SIGCHLD`) or kill the parent, after which **init adopts and reaps** the zombies.

### 2.4.4 Orphan Processes

An **orphan** is a process whose **parent died first** while the child is still running. The kernel **re-parents it to PID 1** (or the nearest "subreaper" process, e.g., a container runtime shim) which will `wait()` for it when it exits. So orphans are normally harmless and are cleaned up automatically. (**Daemons** are intentionally orphaned by the "double fork" trick so they detach from the terminal.)

| | Zombie | Orphan |
|---|--------|--------|
| Process state | **Dead** (exited) | **Alive** (running) |
| Problem | Parent hasn't reaped | Parent is gone |
| Resource use | Only a PID/PCB slot | Normal |
| Resolution | Parent calls `wait()`; or kill parent so init reaps | Auto-adopted by init/subreaper |
| Danger | PID exhaustion | Usually none (but may lose controlling terminal, get `SIGHUP`) |

```mermaid
flowchart LR
    subgraph Z["Zombie"]
        direction TB
        Z1["Child exits"] --> Z2["Parent still alive<br/>but NEVER calls wait()"] --> Z3["Child stays as Z state<br/>until parent reaps or dies"]
    end
    subgraph O["Orphan"]
        direction TB
        O1["Parent exits first"] --> O2["Child still running"] --> O3["Kernel re-parents child to PID 1<br/>which reaps it later"]
    end
```

```bash
# Lab: create and observe a zombie (child exits, parent sleeps without wait)
python3 - << 'PY' &
import os, time
if os.fork() == 0:
    os._exit(0)          # child exits immediately
time.sleep(60)           # parent never calls wait()
PY
sleep 1; ps -eo pid,ppid,stat,cmd | grep -E ' Z|defunct'
```

> [!tip] Real-World Scenario: Docker + zombies + signals (ties to Chapter 1)
> In a container the entrypoint is **PID 1 of its PID namespace**. If it's a shell script or app that spawns children but never reaps them, zombies accumulate. Also, PID 1 ignores signals without explicit handlers, so `docker stop`'s `SIGTERM` is ignored and after 10 s Docker sends `SIGKILL` (no graceful shutdown, dropped requests). Use `exec` in the entrypoint, `--init`/`tini`, and a JVM shutdown hook.

---

## 2.5 Processes vs. Threads

### 2.5.1 Core Idea

A **thread** is a **unit of execution inside a process**: its own PC, SP and registers, but sharing the process's address space and resources. It exists because **processes are heavy to create and awkward to share data between**: creating one needs a new address space, and communicating needs IPC (copying through the kernel). Threads give **parallelism with cheap sharing**, at the cost of **no memory isolation** (a bug in one thread can corrupt all; races become possible, which is why Chapter 4 exists).

```mermaid
flowchart TB
    subgraph P["ONE PROCESS (one address space)"]
        direction TB
        subgraph SH["SHARED by all threads"]
            direction LR
            S1["Code / Text"]
            S2["Heap and Globals"]
            S3["Open files (fd table)"]
            S4["Signal handlers, PID, cwd, credentials"]
            S5["Page tables / address space"]
        end
        subgraph T1["Thread 1 (private)"]
            direction TB
            T1a["Own stack"]
            T1b["Own registers and PC"]
            T1c["Thread ID, TCB, errno, TLS"]
        end
        subgraph T2["Thread 2 (private)"]
            direction TB
            T2a["Own stack"]
            T2b["Own registers and PC"]
            T2c["Thread ID, TCB, errno, TLS"]
        end
    end
    T1 --> SH
    T2 --> SH
```

### 2.5.2 What Is Shared vs. Private

| Resource | Shared among threads? |
|----------|----------------------|
| Code (text), global/static data | **Shared** |
| **Heap** | **Shared** (so Java objects are visible to all threads, and need synchronization) |
| Open file descriptors, sockets | **Shared** (one thread closes an fd, it closes for all) |
| Signal handlers, process ID, UID, working dir | **Shared** |
| Page tables / address space | **Shared** |
| **Stack** | **Private** (one per thread; stack variables are naturally thread-safe) |
| **Registers, PC, SP** | **Private** |
| **Thread Control Block (TCB)**: thread ID, state, priority, saved context | **Private** |
| **Thread-local storage** (`ThreadLocal` in Java, `errno`) | **Private** |
| Signal mask | Private (per-thread) |

> [!info] Under the Hood: the Thread Control Block
> In Linux there is no separate TCB type: each thread is its own `task_struct` that **points to the same `mm_struct`, `files_struct`, and `sighand_struct`** as its siblings. All threads of a process share a **TGID** (the "PID" reported by `getpid()`), while each has a unique **TID**. `clone(CLONE_VM | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD ...)` creates a thread; `fork()` is `clone` with *none* of the sharing flags. In `ps -eLf` the `LWP` column shows TIDs; `top -H` displays threads.

### 2.5.3 Comparison

| Aspect | Process | Thread |
|--------|---------|--------|
| Address space | Separate | Shared |
| Creation cost | High (copy page tables, set up memory) | Low (allocate a stack + task struct) |
| Context switch | Heavier (address space switch) | Lighter (same address space) |
| Communication | IPC (pipe, socket, shared memory) | Direct shared memory (plus synchronization) |
| Isolation / fault containment | **Strong**: one crash does not take down others | **Weak**: a segfault or unhandled corruption kills the whole process |
| Security boundary | Yes (different UIDs, sandboxes) | No |
| Typical uses | Browser tabs, PostgreSQL backends, Nginx workers, microservices | Web server request handlers, parallel computation, GC threads |

> [!tip] Real-World Scenario: Why Chrome uses processes and Nginx uses worker processes
> **Chrome**: one renderer process per site/tab so that a crashing or compromised page cannot read or kill others (**isolation > efficiency**). **PostgreSQL**: one backend **process** per connection (robust, but memory-hungry, so use **PgBouncer** pooling for thousands of clients; MySQL uses threads per connection). **Nginx**: a few single-threaded **event-loop workers** (about one per core) to avoid context-switch and lock overhead. **Node.js**: one event-loop thread + a libuv thread pool for blocking work (file I/O, DNS, crypto). Different trade-offs between isolation, memory, and context-switch cost.

> [!warning] Common Trap
> "Threads are faster than processes, so always use threads." Not always: sharing mutable state creates races/deadlocks, one thread's `SIGSEGV` kills everything, and a thread-based design can't use OS-level sandboxing per task. Also in CPython, the **GIL** prevents CPU-parallel threads; multiprocessing is used instead.

---

## 2.6 User-Level vs. Kernel-Level Threads, and How Java Maps to the OS

### 2.6.1 Two Places Threads Can Live

| | **Kernel-level thread (KLT)** | **User-level thread (ULT)** |
|---|-------------------------------|------------------------------|
| Managed by | The OS kernel (scheduler knows about it) | A user-space library/runtime (kernel sees only the process or carrier threads) |
| Switch cost | Needs a kernel entry (mode switch) | **No syscall**: just save/restore a few registers in user space (tens of ns) |
| Blocking syscall | Blocks only that thread | Naive ULT: blocks the **whole process** (kernel can't see other ULTs) |
| Multi-core parallelism | Yes: kernel schedules threads on different cores | Only if the runtime maps ULTs onto multiple kernel threads |
| Examples | Linux pthreads, Java platform threads | Go goroutines, Java **virtual threads**, Erlang processes, Kotlin coroutines, green threads |

### 2.6.2 Threading Models

```mermaid
flowchart TB
    subgraph M1["Many-to-One (M:1)"]
        direction LR
        U1["ULT"] --> KA["1 kernel thread"]
        U2["ULT"] --> KA
        U3["ULT"] --> KA
    end
    subgraph O1["One-to-One (1:1): Linux pthreads, Java platform threads"]
        direction LR
        V1["Thread"] --> KB1["Kernel thread"]
        V2["Thread"] --> KB2["Kernel thread"]
        V3["Thread"] --> KB3["Kernel thread"]
    end
    subgraph MM["Many-to-Many (M:N): Go, Java virtual threads"]
        direction LR
        W1["ULT"] --> KC1["Kernel thread (carrier)"]
        W2["ULT"] --> KC1
        W3["ULT"] --> KC2["Kernel thread (carrier)"]
        W4["ULT"] --> KC2
    end
```

| Model | Pros | Cons |
|-------|------|------|
| **M:1** | Fastest switching | No parallelism; one blocking call freezes all (old Java "green threads", obsolete) |
| **1:1** | True parallelism, simple, blocking is fine | Each thread costs a kernel task + stack (about 1 MB reserved virtual, ~tens of KB committed); limited to thousands (C10K problem) |
| **M:N** | Millions of lightweight tasks, cheap switching, parallelism | Complex runtime; blocking syscalls need special handling (runtime intercepts or uses non-blocking I/O) |

### 2.6.3 Java Threads on the OS

- **Platform thread (`java.lang.Thread`, classic)**: **1:1** with a native OS thread. `Thread.start()` leads the JVM to call `pthread_create`, which uses the `clone` syscall. The OS schedules it (CFS). Java thread priorities are mostly *hints* and typically ignored on Linux. Cost: about 1 MB stack (reserved virtual address space; physical pages committed as used), kernel structures, and context-switch overhead. Practical limit: a few thousand to tens of thousands.
- **Virtual thread (Java 21+, JEP 444, `Thread.ofVirtual()`)**: **M:N**. A virtual thread is a *heap object* (its stack is stored as growable stack chunks in the heap) scheduled by the JVM onto a small pool of **carrier threads** (platform threads in a `ForkJoinPool`, sized by default to the number of cores). When a virtual thread hits a **blocking operation** (socket read, `Thread.sleep`, `LockSupport.park`, `BlockingQueue.take`), the JVM **unmounts** it (copies its stack to the heap), **frees the carrier**, and later remounts it when the I/O is ready (internally using `epoll`). To your code it still looks like simple blocking code. **Pinning:** a virtual thread can get stuck to its carrier when blocking inside native frames or (before JDK 24) inside a `synchronized` block; JDK 24 (JEP 491) removed the `synchronized` pinning problem. Prefer `ReentrantLock` on older versions.

```mermaid
sequenceDiagram
    participant VT as Virtual Thread (heap object)
    participant C as Carrier Thread (OS thread)
    participant JVM as JVM scheduler
    participant EP as epoll (OS)

    JVM->>C: Mount VT on carrier
    C->>VT: Run VT code (user-level context switch only)
    VT->>JVM: socket.read() would block
    JVM->>EP: Register socket with epoll (non-blocking)
    JVM->>C: Unmount VT (stack copied to heap), carrier is FREE
    C->>C: Runs other virtual threads
    EP-->>JVM: Socket readable
    JVM->>C: Remount VT on some carrier, continue
```

```java
import java.time.Duration;
import java.util.concurrent.Executors;
import java.util.stream.IntStream;

public class ThreadsDemo {
    public static void main(String[] args) throws Exception {
        // 1) Platform thread: 1:1 with an OS thread (pthread / clone)
        Thread platform = new Thread(() ->
            System.out.println("Platform: " + Thread.currentThread()));
        platform.start();
        platform.join();

        // 2) One virtual thread: M:N, scheduled by the JVM on carrier threads
        Thread.ofVirtual().name("vt-1").start(() ->
            System.out.println("Virtual : " + Thread.currentThread())).join();

        // 3) 100,000 blocking tasks, one virtual thread each
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            IntStream.range(0, 100_000).forEach(i ->
                executor.submit(() -> {
                    Thread.sleep(Duration.ofSeconds(1)); // blocks, but unmounts the carrier
                    return i;
                }));
        } // close() waits for all tasks to finish
    }
}
```

**Line-by-line walkthrough**
1. `new Thread(...).start()` creates a **platform thread**: JVM calls `pthread_create`, kernel creates a `task_struct` via `clone`; `join()` waits for it (a `futex` wait inside).
2. `Thread.ofVirtual().start(...)` creates a **virtual thread**: no OS thread is created; it is queued on the carrier pool. Printing it shows `VirtualThread[#N,vt-1]/runnable@ForkJoinPool-1-worker-1`, where the worker is the *carrier*.
3. `newVirtualThreadPerTaskExecutor()` starts a **new virtual thread per task** (do not pool virtual threads; they are cheap).
4. `Thread.sleep(Duration)` in a virtual thread **parks** it and releases the carrier, so 100,000 sleepers need only ~`cores` OS threads. With 100,000 *platform* threads you would hit `OutOfMemoryError: unable to create native thread` or the pid/thread limits.
5. The `try-with-resources` closes the executor, which blocks until all tasks complete.

> [!warning] Common Trap
> Virtual threads help **I/O-bound** concurrency (many waiting tasks). They do **not** speed up **CPU-bound** work (still limited by cores), and you should **not** pool them. Also, `ThreadLocal` with millions of virtual threads can bloat memory; and a CPU-bound loop never yields, so it can hog a carrier.

> [!info] Other runtimes, same ideas
> **Go**: goroutines (M:N) scheduled by the Go runtime's **GMP** model onto OS threads; a blocking syscall hands the P (processor) to another thread. **Node.js**: a single JS thread running an event loop on **`epoll`**; blocking work offloaded to a libuv thread pool (default 4). **Python**: OS threads, but the **GIL** allows only one to run bytecode at a time. **Kotlin**: coroutines are user-level tasks. **Erlang/Elixir**: millions of lightweight processes (BEAM scheduler).

```bash
# Lab: see threads as kernel tasks
ps -eLf | grep java | head          # LWP column = kernel thread IDs
top -H -p <JAVA_PID>                # per-thread CPU: find the hot thread
jstack <JAVA_PID> | grep -A3 "nid=" # 'nid' = native thread id in hex; convert: printf '%d\n' 0x1a2b
```

> [!tip] Real-World Scenario: finding the hot thread in a spinning JVM
> `top -H -p <pid>` shows thread `25011` at 99% CPU. Convert to hex (`printf '%x' 25011` gives `61b3`), then `jstack <pid> | grep -A20 'nid=0x61b3'` reveals the Java stack: an infinite loop or runaway regex. This **OS thread to Java thread** bridge is a staple of senior interviews.

---

## 2.7 Inter-Process Communication (IPC)

### 2.7.1 Why IPC Exists

Process isolation (the whole point of processes) means they **cannot read each other's memory**. To cooperate (a pipeline, a web server and database, browser tabs) they need kernel-mediated channels. Two fundamental paradigms:

```mermaid
flowchart LR
    subgraph MP["Message passing"]
        direction LR
        PA["Process A"] -- "send(msg) via kernel (copy)" --> KM["Kernel buffer"] -- "receive(msg)" --> PB["Process B"]
    end
    subgraph SM["Shared memory"]
        direction LR
        PC["Process C"] --> SHM["Shared physical pages<br/>mapped into both address spaces"]
        PD["Process D"] --> SHM
    end
```

| Paradigm | Advantages | Disadvantages |
|----------|-----------|----------------|
| **Message passing** | Simple, kernel handles synchronization, works across machines (sockets) | Each message costs syscalls + copies |
| **Shared memory** | **Fastest** (after setup no kernel involvement, no copies) | You must **synchronize yourself** (semaphores/atomics); only on one machine |

### 2.7.2 Mechanisms

| Mechanism | How it works | Direction / scope | Typical use |
|-----------|--------------|-------------------|-------------|
| **Anonymous pipe** (`pipe()`, `\|` in shell) | Kernel-held **byte-stream buffer** (64 KB default on Linux) with a read-end and write-end fd; writer blocks when full, reader blocks when empty | **Unidirectional**, only between **related** processes (parent and child inherit fds) | Shell pipelines: `cat log \| grep ERR \| wc -l` |
| **Named pipe (FIFO)** (`mkfifo`) | A pipe with a **name in the filesystem** | Unidirectional, **unrelated** processes on the same host | Simple local producer/consumer |
| **Message queue** (POSIX `mq_*`, System V `msgget`) | Kernel-managed queue of **discrete typed messages**, supports priorities | Local, any related/unrelated processes | Structured local messaging (also used as a *concept* in Kafka/RabbitMQ, which are network-level) |
| **Shared memory** (`shm_open` + `mmap`, `shmget`) | Both processes map the same physical pages | Local, fastest | Databases (Postgres shared buffers), high-frequency trading, video pipelines, ML data loaders |
| **Sockets** | Endpoints for bidirectional streams/datagrams. **Unix domain sockets** (local, filesystem path, can pass fds and credentials) and **TCP/UDP** (network) | **Bidirectional**, local or **across machines** | Everything: HTTP, gRPC, Docker daemon (`/var/run/docker.sock`), DB clients |
| **Signals** | Tiny asynchronous notification (`SIGTERM`, `SIGKILL`, `SIGHUP`, `SIGCHLD`, `SIGINT`) | Carries almost no data | Termination, reload config, child exit |
| **Memory-mapped files** (`mmap`) | A file mapped into address space; processes mapping the same file share pages | Local | Lucene/Elasticsearch, LMDB, Kafka log index |

**How a pipe works under the hood:** `pipe()` returns two fds that point to a kernel **ring buffer**. `write` copies bytes into it (blocking if full: back-pressure); `read` copies bytes out (blocking if empty). `fork()` duplicates the fds so parent and child hold both ends; each closes the end it doesn't use. When all write-ends close, readers get **EOF**; writing with no readers raises `SIGPIPE` (that is why `yes | head -1` terminates).

```mermaid
sequenceDiagram
    participant P as Parent
    participant K as Kernel
    participant C as Child
    P->>K: pipe() returns fd[0] read-end, fd[1] write-end
    P->>K: fork()
    K-->>C: Child inherits both fds
    P->>P: close(fd[0])  (parent only writes)
    C->>C: close(fd[1])  (child only reads)
    P->>K: write(fd[1], "hello")
    K->>K: Copy bytes into kernel pipe buffer
    C->>K: read(fd[0]) (blocks if empty)
    K-->>C: "hello" copied to the child's buffer
    P->>K: close(fd[1])
    C->>K: read(fd[0])
    K-->>C: returns 0 = EOF
```

### 2.7.3 Java Equivalents

| Need | Java tool |
|------|-----------|
| Talk to a child process's stdin/stdout | `ProcessBuilder` / `Process` (`getInputStream()`, `getOutputStream()`): pipes under the hood |
| In-process thread pipe | `PipedInputStream/PipedOutputStream` (rare; prefer `BlockingQueue`) |
| Shared memory between processes | `FileChannel.map()` returning `MappedByteBuffer` (mmap of a file in `/dev/shm`), or the modern **Foreign Function and Memory API** (`MemorySegment`) |
| Local sockets | `java.nio.channels.SocketChannel` with `UnixDomainSocketAddress` (Java 16+) |
| Network | `Socket`/`ServerSocket`, NIO `Selector` (epoll), Netty, gRPC |
| Signals | `Runtime.addShutdownHook` runs on `SIGTERM`/`SIGINT` (cannot trap `SIGKILL`) |

> [!tip] Real-World Scenario: choosing IPC in a design discussion
> *Two services on the same host exchange 100k small messages/s.* Options: **TCP loopback** (simple, kernel copies and TCP overhead), **Unix domain socket** (lower overhead, still syscalls and copies; used by Envoy to local processes, Postgres local connections, Docker), or **shared-memory ring buffer** (lowest latency, used by LMAX/Aeron/Chronicle Queue in finance; you own synchronization and crash-recovery). Mention the trade-off: *each step toward speed costs simplicity and isolation*.

> [!warning] Common Trap
> "Pipes work between any two processes." Anonymous pipes need a **common ancestor** (inherited fds); unrelated processes need a **FIFO**, **socket** or **shared memory**. Another one: signals are *not* a general IPC channel since they carry no payload and can coalesce (two `SIGCHLD`s may deliver as one, so always loop on `waitpid(WNOHANG)`).

---

## 2.8 Industry Problem Lab

### Case 1: "`java.lang.OutOfMemoryError: unable to create native thread` but the heap is fine"
- **Cause:** the *OS* refused a new thread: per-process/user limit (`ulimit -u`), `kernel.threads-max`, `vm.max_map_count` (each thread stack is a mapping), cgroup **pids.max** (Kubernetes `pids` limit), or total virtual/RSS memory for stacks (`threads x -Xss`).
- **Diagnosis:** `ps -eLf | wc -l`, `cat /sys/fs/cgroup/pids.max`, `jcmd <pid> Thread.print | grep -c '"'`. Often a leak from `Executors.newCachedThreadPool()` or one new thread per request.
- **Fix:** bounded pools, virtual threads for blocking I/O, fix the leak, raise limits judiciously.

### Case 2: "p99 latency worsens when CPU is only 60%"
Check `pidstat -w` (involuntary switches), run-queue length (`vmstat` `r` column versus core count) and **CFS throttling** in containers (`cat /sys/fs/cgroup/cpu.stat`, field `nr_throttled`; Chapter 3). Over-sized thread pools plus a container CPU limit produce **throttle stalls** while average CPU looks fine.

### Case 3: "Redis latency spikes every few minutes"
`INFO persistence` shows `latest_fork_usec` large during `BGSAVE`. Cause: **fork() copying page tables + CoW page-faults** (Section 2.4.2). Fixes: smaller instances/sharding, disable THP, schedule persistence on replicas, use `io_uring`/AOF settings carefully.

### Case 4: "Thousands of `<defunct>` processes after a deploy"
A supervisor or Java service using `Runtime.exec` without consuming the child's output and calling `waitFor()`; or PID 1 in a container that doesn't reap. **Fix:** always `waitFor()` (and drain stdout/stderr, else the pipe fills and the child blocks forever: a classic deadlock-by-pipe), or `--init`.

### Case 5: "Postgres falls over at 5,000 connections"
Process-per-connection: each backend uses several MB plus context-switch cost; **thousands of processes thrash**. Fix: **connection pooling** (PgBouncer in transaction mode, RDS Proxy), cap `max_connections`, and size pools at about `cores x 2 + effective_spindles`. This illustrates **process vs thread trade-offs** concretely.

---

## 2.9 FAANG Interview POV

### Q1. "What is the difference between a process and a thread? What do they share and what is private?"
**Ideal answer.** A process is an instance of a program with its **own address space** and kernel resources (PCB, fd table). A thread is an execution unit *inside* a process: threads **share** code, heap, globals, open files and address space, and each has a **private** stack, register set (PC/SP), TLS and TCB. Consequence: threads communicate cheaply through shared memory and switch faster, but lack isolation, so need synchronization and a thread crash can take the process down. Processes are heavier but isolated, so need IPC. *In Linux both are `task_struct`s created with `clone()`; the difference is which resources are shared.*

### Q2. "Walk me through a context switch. Why is it expensive?"
**Ideal answer.** Triggered by a timer interrupt (preemption) or a blocking syscall. The CPU enters kernel mode; the kernel **saves the outgoing task's registers, PC, SP and FPU state** into its PCB/kernel stack, updates its state and accounting, the scheduler **picks the next task**, and the kernel **switches the page-table root (CR3)** if it's a different process, then restores the incoming task's context and returns to user mode. The **direct cost** is a few microseconds. The **indirect cost is larger**: cold L1/L2 caches, TLB misses/flush after an address-space change, and branch predictor pollution. Thread switches within a process are cheaper (no CR3 change). That is why thread pools are sized near core count for CPU-bound work and why event loops/virtual threads exist.

### Q3. "What happens when you call `fork()`? Why is it cheap? What is `exec()` for?" (Under the hood)
**Ideal answer.** `fork` creates a child with a new PID by **copying the PCB and page tables** (not the memory). Pages are marked read-only and shared **copy-on-write**; on the first write a page fault copies only that page. Returns the child PID to the parent and 0 to the child. `exec` replaces the process image with a new program (same PID); the gap between fork and exec lets the shell set up redirects/pipes. The parent uses `wait()` to reap the child. *Real-world:* Redis `BGSAVE` relies on CoW for point-in-time snapshots, and its latency spikes come from fork's page-table copy and CoW faults.

### Q4. "What are zombie and orphan processes? How do you deal with each?" (Trap)
**Ideal answer.** A **zombie** has *exited* but the parent hasn't `wait()`ed, so its PCB/exit status lingers (state `Z`); it consumes no CPU/memory but a PID slot, and you can't `kill` it: fix or kill the **parent** (init then reaps). An **orphan** is *still running* but its parent died; the kernel re-parents it to **PID 1** (or a subreaper), which reaps it on exit, so it is normally harmless. In containers, PID 1 must reap and handle signals, so use `tini`/`--init`.

### Q5. "How do Java threads map to OS threads? What changes with virtual threads?"
**Ideal answer.** Platform threads are **1:1** with kernel threads (`pthread_create` to `clone`), scheduled by the OS, costing ~1 MB stack and kernel resources, which limits them to thousands. **Virtual threads (Java 21)** are **M:N**: lightweight heap objects scheduled by the JVM onto a few **carrier** platform threads; a blocking call **unmounts** the virtual thread and frees the carrier (using non-blocking I/O/`epoll` internally), enabling millions of concurrent blocking tasks with simple code. They don't speed up CPU-bound work, shouldn't be pooled, and can be **pinned** (native frames, and `synchronized` before JDK 24).

### Q6. "Pipes vs shared memory vs sockets: which would you pick and why?" (Scenario)
**Ideal answer.** *Parent to child stream, simple:* **pipe**. *Unrelated local processes needing request/response, maybe passing fds:* **Unix domain socket**. *Different machines:* **TCP sockets** (gRPC/HTTP). *Maximum local throughput/lowest latency with large data:* **shared memory + synchronization** (mmap, ring buffer), at the cost of complexity and no kernel-provided ordering. Message passing is safer (kernel mediates, copies); shared memory is fastest (zero-copy after setup) but you own the races.

### Bonus Rapid-Fire

| Question | One-line answer |
|----------|-----------------|
| What is a PCB? | The kernel structure holding a process's state, saved registers, memory map, fd table, scheduling info (`task_struct`). |
| Voluntary vs involuntary context switch? | Voluntary = task blocks/yields; involuntary = preempted by the scheduler. |
| Why does load average count `D` state? | Linux counts tasks that are runnable *or* uninterruptibly waiting on I/O as demand on the system. |
| What does `exec` keep from the old process? | PID, open fds (unless close-on-exec), env (as passed), cwd, parent relationship. |
| Max threads in Java? | Limited by memory for stacks (`-Xss`), `ulimit -u`, `threads-max`, `max_map_count`, cgroup pids limit. |
| Can threads of one process run on different cores? | Yes, the kernel schedules each thread independently. |
| Do threads share the stack? | No: private stacks; they share the heap. |
| Does a virtual thread have an OS thread? | Only while mounted on a carrier; no dedicated one. |
| `kill -9` fails on a process: why? | It's in `D` (uninterruptible) state, or is a zombie (already dead). |
| Which IPC is fastest? | Shared memory (no copies, no syscalls after setup), but needs synchronization. |

---

## 2.10 Chapter 2 Cheat Sheet

> [!summary] Key Takeaways
> 1. **Program = file; process = program + memory + kernel state.** Layout: text, data, BSS, heap (up), mmap region, stack (down).
> 2. **States:** New, Ready, Running, Waiting, Terminated. Waiting never goes straight to Running. Linux adds `D` (uninterruptible) and `Z` (zombie).
> 3. **PCB (`task_struct`)** holds everything needed to resume a task: registers, PC, SP, memory map, fds, scheduling and accounting.
> 4. **Context switch** = save regs and state, pick next, switch CR3 (if different process), restore. Direct cost is microseconds; **indirect** cache/TLB cost dominates.
> 5. **fork** (CoW clone) then **exec** (replace image) then **wait** (reap). **Zombie** = dead but unreaped; **orphan** = alive but parentless (adopted by PID 1).
> 6. **Threads** share address space, heap, fds; own stack, registers, TLS. Linux threads are tasks created by `clone` with sharing flags.
> 7. **Java platform threads = 1:1 kernel threads; virtual threads = M:N on carrier threads.** Use virtual threads for blocking I/O concurrency, sized pools for CPU-bound work.
> 8. **IPC:** pipes (related, stream), FIFOs (unrelated), message queues (discrete messages), shared memory (fastest), sockets (bidirectional, network), signals (notifications only).

```mermaid
flowchart LR
    A["Program on disk"] -- "exec / load" --> B["Process: PCB plus address space"]
    B -- "clone with sharing flags" --> C["Threads: own stack and regs,<br/>shared heap"]
    B -- "timer / block" --> D["Context switch<br/>save, schedule, restore"]
    B -- "pipes, shm, sockets" --> E["Other processes"]
```

### Flashcards

What is stored in a PCB?::Process state, saved registers (PC, SP), memory map, open file table, scheduling info, accounting, parent/child links.
Why can't a process go from Waiting directly to Running?::A woken process becomes Ready and must be selected by the scheduler.
fork() return values?::Child PID in the parent, 0 in the child, -1 on failure.
Why is fork() cheap?::Copy-on-write: only page tables are copied; pages are duplicated lazily on first write.
Zombie vs orphan?::Zombie: exited but not reaped. Orphan: still running with a dead parent, adopted by PID 1.
What do threads NOT share?::Stack, registers (PC/SP), thread-local storage, TCB.
Cost of thread switch vs process switch?::Thread switch skips the address-space (CR3) change, so it is cheaper with better TLB retention.
Java platform thread maps to?::One kernel thread (1:1) via pthread_create/clone.
What happens to a virtual thread on blocking I/O?::It is unmounted from its carrier, which becomes free; it remounts when I/O is ready.
State `D` in ps?::Uninterruptible sleep, usually waiting on I/O; unkillable; counts in load average.
Which IPC supports communication across machines?::Sockets (TCP/UDP).
Why do high involuntary context switches matter?::They signal CPU contention: more runnable threads than cores.

### Self-Check

- [ ] I can draw the process memory layout and state diagram from memory.
- [ ] I can narrate a context switch and separate direct from indirect cost.
- [ ] I can explain CoW and give the Redis example.
- [ ] I can distinguish zombie vs orphan and say how to fix each.
- [ ] I can state what threads share and what is private, and the Linux `clone` view.
- [ ] I can explain virtual threads vs platform threads, including pinning.
- [ ] I can pick an IPC mechanism for a scenario and justify it.

### Forward Links
- [[Context Switching]] is triggered by the scheduler: Chapter 3.
- Shared heap implies **races**, so [[Mutex]], [[Semaphores]], [[Monitors]]: Chapter 4.
- CoW, page tables, TLB: [[Virtual Memory]] and [[Paging]] in Chapter 6.
- Namespaces, cgroups and PID 1 in containers: Chapter 9.


---
---

# Chapter 3 - CPU Scheduling Algorithms and Trade-offs
### Who runs next, for how long, and what that does to latency and throughput

**Chapter goals.** Define every scheduling metric precisely and compute them by hand; classify algorithms as preemptive, non-preemptive, or both; dry-run FCFS, SJF, SRTF, Priority, Round Robin, MLQ and MLFQ with Gantt charts; explain convoy effect, starvation, aging and quantum selection; and describe how Linux's CFS/EEVDF and container CPU limits actually behave in production.

```mermaid
flowchart LR
    A["3.1 Why schedule<br/>When it runs"] --> B["3.2 Metrics"]
    B --> C["3.3 Preemptive vs<br/>Non-preemptive"]
    C --> D["3.4 Algorithms<br/>FCFS, SJF, SRTF, Priority,<br/>RR, MLQ, MLFQ"]
    D --> E["3.5 Real systems<br/>CFS, RT, containers"]
    E --> F["3.6 Industry lab"]
    F --> G["3.7 Interview POV"]
```

---

## 3.1 Why Scheduling Exists and When the Scheduler Runs

### 3.1.1 Core Concept

There are usually far more runnable tasks than CPU cores. The **CPU scheduler** is the kernel component that picks *which ready task runs on which core, and for how long*. The **dispatcher** is the small piece that performs the hand-off (the [[Context Switching]] from Chapter 2); **dispatch latency** is the time it takes to stop one task and start another.

**Why is this hard?** Goals conflict:

| Goal | Meaning | Conflicts with |
|------|---------|----------------|
| **Throughput** | Maximize jobs finished per unit time | Responsiveness (more switching = less work done) |
| **Low latency / response time** | Interactive tasks react quickly | Throughput, fairness to long jobs |
| **Fairness** | Every task gets a reasonable share | Strict priorities |
| **CPU utilization** | Keep cores busy | Power saving |
| **Predictability / deadlines** | Real-time tasks meet deadlines | Fairness, throughput |
| **Low overhead** | Scheduler itself must be cheap (O(1) or O(log n)) | Sophisticated decisions |

There is **no best algorithm**, only trade-offs for a workload.

### 3.1.2 CPU-Burst / I/O-Burst Cycle

Processes alternate between **CPU bursts** (computing) and **I/O bursts** (waiting). Most programs have *many short* CPU bursts and *few long* ones. A **CPU-bound** task (video encoding, ML training) has long bursts; an **I/O-bound** task (web handler, editor) has short bursts between waits. Good schedulers give I/O-bound tasks **quick access** to the CPU, since they use it briefly then release it, keeping devices busy and the system responsive.

### 3.1.3 The Four Decision Points

The scheduler is invoked when:

```mermaid
flowchart TD
    E1["1. Running to Waiting<br/>(blocking I/O, wait for child, lock)"] --> S
    E2["2. Running to Ready<br/>(timer interrupt, slice expired)"] --> S
    E3["3. Waiting to Ready<br/>(I/O completes, a higher-priority task wakes)"] --> S
    E4["4. Running to Terminated<br/>(exit)"] --> S
    S{"Scheduler:<br/>pick next from run queue"} --> D["Dispatcher:<br/>context switch to chosen task"]
```

- Events **1 and 4** *must* trigger a decision (the CPU is free). A scheduler that decides **only** at these points is **non-preemptive**.
- Events **2 and 3** are *optional* decisions: the kernel could let the current task keep running. A scheduler that also acts at these points is **preemptive**.

---

## 3.2 Scheduling Metrics

Let each process have: **AT** (Arrival Time), **BT** (Burst Time, total CPU time needed), **ST** (time it first gets the CPU), **CT** (Completion Time).

| Metric | Formula | Meaning | Who cares |
|--------|---------|---------|-----------|
| **Arrival Time (AT)** | given | When the process enters the ready queue | |
| **Burst Time (BT)** | given | CPU time required | |
| **Completion Time (CT)** | observed | Clock time when it finishes | |
| **Turnaround Time (TAT)** | `CT - AT` | Total time from submission to completion | Batch systems |
| **Waiting Time (WT)** | `TAT - BT` | Time spent **in the ready queue** (not running) | Fairness analysis |
| **Response Time (RT)** | `ST - AT` | Time until the **first** time it gets the CPU | **Interactive** systems |
| **Throughput** | `jobs completed / total time` | Work rate | Servers, batch |
| **CPU utilization** | `busy time / total time` | Fraction of time the CPU is working | Cost efficiency |

> [!warning] Common Trap
> **Response time is *not* waiting time or turnaround time.** Response is the delay to the *first* CPU grant; waiting time includes *all* time in the ready queue (including after preemptions). In non-preemptive algorithms, response time == waiting time (a process waits once, then runs to completion). In preemptive algorithms they differ. Also note: the **waiting time excludes I/O waiting** in these textbook formulas: only ready-queue time.

### The Master Dataset (used throughout this chapter)

| Process | AT | BT |
|---------|----|----|
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 9 |
| P4 | 3 | 5 |

Total burst = 26, so every work-conserving algorithm finishes at **t = 26** (no idle gaps). The algorithms differ in **order** and therefore in averages.

---

## 3.3 Preemptive vs. Non-Preemptive Scheduling

**[[Preemptive vs. Non-Preemptive Scheduling|Non-preemptive]]:** once a process gets the CPU, it keeps it **until it terminates or voluntarily blocks/yields**. Simple, low overhead, no races inside the scheduler's decisions, but one long job delays everyone (poor responsiveness).

**Preemptive:** the OS can **forcibly take the CPU away** from a running process (timer interrupt, or a higher-priority task became ready). Needed for interactive systems and fairness. Costs: more context switches and care with shared kernel data (the kernel itself must be preemptible or use critical sections; Chapter 4).

> [!info] Under the Hood
> Preemption is implemented with the **timer interrupt** (Chapter 1): on each tick the kernel checks whether the running task should be preempted and, if so, sets a `need_resched` flag; the switch happens on the next safe return-to-user or kernel preemption point. Linux kernel preemption models: `PREEMPT_NONE` (server), `PREEMPT_VOLUNTARY`, `PREEMPT` (desktop), `PREEMPT_RT` (real-time; almost fully preemptible).

### Master Classification Table

| Algorithm | Classification | Selection rule | Optimizes | Main weakness |
|-----------|----------------|----------------|-----------|---------------|
| **FCFS** | **Non-preemptive only** | Earliest arrival | Simplicity | **Convoy effect**, poor average WT |
| **SJF** | **Non-preemptive** | Smallest total burst | Minimal average WT (among non-preemptive) | Needs burst prediction; **starves long jobs** |
| **SRTF** | **Preemptive** (the preemptive form of SJF) | Smallest *remaining* time | Minimal average WT overall (optimal) | Starvation; frequent switches; needs prediction |
| **Priority** | **Can be BOTH** | Highest priority | Importance / deadlines | **Starvation** (fix: aging); priority inversion |
| **Round Robin** | **Preemptive only** (time-based) | FIFO queue + fixed quantum | Fairness, response time | Overhead if quantum small; poor TAT |
| **HRRN** (Highest Response Ratio Next) | **Non-preemptive** | Max `(WT + BT) / BT` | Balances short and long jobs (built-in aging) | Needs burst estimate |
| **Multilevel Queue (MLQ)** | **Can be BOTH** (preemptive between queues; each queue has its own policy) | Fixed class of queue, then queue policy | Separation of workload classes | Rigid; low queues starve |
| **MLFQ** | **Preemptive** | Highest non-empty queue, RR inside, tasks move | Response time AND turnaround without knowing bursts | Tuning, gaming |
| **Linux CFS / EEVDF** | **Preemptive** | Smallest virtual runtime / earliest eligible virtual deadline | Proportional fairness | Complexity |
| **EDF / Rate Monotonic** (real-time) | **Preemptive** | Earliest deadline / shortest period | Meeting deadlines | Needs known periods/WCET |

> [!quote] Interview Gold
> "Which algorithms can be both preemptive and non-preemptive?" **Priority scheduling** (and MLQ as a framework). *SJF vs SRTF* are the same selection idea (shortest job) in non-preemptive and preemptive forms; FCFS is always non-preemptive; RR is always preemptive.

---

## 3.4 Deep Dive into the Algorithms

### 3.4.1 FCFS (First-Come, First-Served)

**Rule:** a FIFO queue; the CPU goes to the process that arrived first and runs it to completion.

**Gantt (master dataset):**

```mermaid
gantt
    title FCFS Gantt (time units)
    dateFormat X
    axisFormat %s
    section CPU
    P1 :a1, 0, 8
    P2 :a2, 8, 12
    P3 :a3, 12, 21
    P4 :a4, 21, 26
```

| Process | AT | BT | Start | CT | TAT = CT-AT | WT = TAT-BT | RT = Start-AT |
|---------|----|----|-------|----|-------------|-------------|---------------|
| P1 | 0 | 8 | 0 | 8 | 8 | 0 | 0 |
| P2 | 1 | 4 | 8 | 12 | 11 | 7 | 7 |
| P3 | 2 | 9 | 12 | 21 | 19 | 10 | 10 |
| P4 | 3 | 5 | 21 | 26 | 23 | 18 | 18 |
| **Avg** | | | | | **15.25** | **8.75** | **8.75** |

**[[Convoy Effect]]:** one long CPU-bound job at the front makes many short jobs wait behind it, like a slow truck on a single-lane road. Short I/O-bound jobs finish quickly and then idle the devices while the CPU hog runs, wasting both CPU and I/O utilization.

*Convoy dry run*: P1 BT=24, P2 BT=3, P3 BT=3, all AT=0.

```mermaid
gantt
    title FCFS order P1, P2, P3 (WT = 0, 24, 27 = avg 17)
    dateFormat X
    axisFormat %s
    section CPU
    P1 :c1, 0, 24
    P2 :c2, 24, 27
    P3 :c3, 27, 30
```

```mermaid
gantt
    title Shortest first P2, P3, P1 (WT = 0, 3, 6 = avg 3)
    dateFormat X
    axisFormat %s
    section CPU
    P2 :d1, 0, 3
    P3 :d2, 3, 6
    P1 :d3, 6, 30
```

Same work, average waiting time drops from **17 to 3** just by reordering. That's the motivation for SJF.

| Pros | Cons |
|------|------|
| Trivial, O(1), no starvation, fair by arrival | Convoy effect; bad average WT; not suitable for interactive |

**Where used:** batch queues, simple job runners, within one level of MLQ, FIFO queues in print spoolers, and `SCHED_FIFO` within a priority level in real-time.

### 3.4.2 SJF (Shortest Job First): Non-Preemptive

**Rule:** among arrived, ready processes pick the one with the **smallest burst**; run to completion. **Provably optimal for average waiting time** among non-preemptive algorithms (swapping a longer job ahead of a shorter one always increases total waiting).

**Dry run (master dataset):**
- t=0: only P1 has arrived, so it runs 0-8 (non-preemptive: P2, P3, P4 arrive meanwhile).
- t=8: ready = {P2 (4), P3 (9), P4 (5)}. Pick **P2** (4): 8-12.
- t=12: ready = {P3 (9), P4 (5)}. Pick **P4**: 12-17.
- t=17: **P3**: 17-26.

```mermaid
gantt
    title SJF non-preemptive
    dateFormat X
    axisFormat %s
    section CPU
    P1 :s1, 0, 8
    P2 :s2, 8, 12
    P4 :s3, 12, 17
    P3 :s4, 17, 26
```

| Process | AT | BT | Start | CT | TAT | WT | RT |
|---------|----|----|-------|----|-----|----|----|
| P1 | 0 | 8 | 0 | 8 | 8 | 0 | 0 |
| P2 | 1 | 4 | 8 | 12 | 11 | 7 | 7 |
| P3 | 2 | 9 | 17 | 26 | 24 | 15 | 15 |
| P4 | 3 | 5 | 12 | 17 | 14 | 9 | 9 |
| **Avg** | | | | | **14.25** | **7.75** | **7.75** |

**The catch: you don't know burst lengths in advance.** Real OSes **predict** the next CPU burst with an **exponential moving average**:

`tau(n+1) = alpha x t(n) + (1 - alpha) x tau(n)` where `t(n)` = actual last burst, `tau(n)` = previous prediction, `alpha` in [0,1] (commonly 0.5).

*Dry run:* `alpha = 0.5`, `tau(0) = 10`; actual bursts 6, 4, 6, 4. Predictions: `tau(1) = 0.5x6 + 0.5x10 = 8`; `tau(2) = 0.5x4 + 0.5x8 = 6`; `tau(3) = 0.5x6 + 0.5x6 = 6`; `tau(4) = 0.5x4 + 0.5x6 = 5`. Recent history weighs more; old history decays geometrically.

> [!warning] Common Trap
> SJF is **optimal but not implementable exactly** for CPU scheduling (future unknown), and it **starves long jobs** if short jobs keep arriving. It is practical for **batch/known-length** workloads and as the *idea* behind MLFQ (which approximates SJF by observing behavior).

### 3.4.3 SRTF (Shortest Remaining Time First): Preemptive SJF

**Rule:** whenever a process **arrives** (or finishes), run the one with the **smallest remaining time**; a newly arrived shorter job **preempts** the current one.

**Dry run (master dataset):**
- t=0: P1 runs (rem 8).
- t=1: P2 arrives (BT 4) < P1's remaining 7 → **preempt**; P2 runs 1-5. (At t=2 P3 (9) and t=3 P4 (5) arrive but P2's remaining (3, then 2) is smaller, so no further preemption.)
- t=5: P2 done. Ready: P1 (rem 7), P3 (9), P4 (5). Pick **P4** 5-10.
- t=10: P1 (rem 7) vs P3 (9) → **P1** 10-17.
- t=17: **P3** 17-26.

```mermaid
gantt
    title SRTF preemptive
    dateFormat X
    axisFormat %s
    section CPU
    P1 :r1, 0, 1
    P2 :r2, 1, 5
    P4 :r3, 5, 10
    P1 (resumes) :r4, 10, 17
    P3 :r5, 17, 26
```

| Process | AT | BT | First start | CT | TAT | WT | RT |
|---------|----|----|-------------|----|-----|----|----|
| P1 | 0 | 8 | 0 | 17 | 17 | 9 | 0 |
| P2 | 1 | 4 | 1 | 5 | 4 | 0 | 0 |
| P3 | 2 | 9 | 17 | 26 | 24 | 15 | 15 |
| P4 | 3 | 5 | 5 | 10 | 7 | 2 | 2 |
| **Avg** | | | | | **13.0** | **6.5** | **4.25** |

SRTF gives the best average WT here (**6.5 versus 7.75 for SJF and 8.75 for FCFS**) and is **optimal** overall for average waiting time. Costs: extra context switches, prediction required, **starvation** of long jobs (P3 waited until 17).

### 3.4.4 Priority Scheduling (Preemptive and Non-Preemptive)

**Rule:** each process has a priority number; the scheduler runs the **highest-priority** ready process. Convention here: **smaller number = higher priority** (Linux `nice`: -20 is highest, 19 lowest; *always state the convention*). SJF is just priority scheduling where priority = 1/predicted burst.

**Non-preemptive dry run** (all AT=0):

| Process | BT | Priority |
|---------|----|----------|
| P1 | 10 | 3 |
| P2 | 1 | 1 |
| P3 | 2 | 4 |
| P4 | 1 | 5 |
| P5 | 5 | 2 |

Order by priority: P2, P5, P1, P3, P4.

```mermaid
gantt
    title Priority non-preemptive (lower number = higher priority)
    dateFormat X
    axisFormat %s
    section CPU
    P2 :p2, 0, 1
    P5 :p5, 1, 6
    P1 :p1, 6, 16
    P3 :p3, 16, 18
    P4 :p4, 18, 19
```

WT: P2=0, P5=1, P1=6, P3=16, P4=18, so average = 41/5 = **8.2**. (TAT = 1, 6, 16, 18, 19, average 12.)

**Preemptive dry run:** P1 (AT0, BT4, prio 2), P2 (AT1, BT3, prio 1, highest), P3 (AT2, BT2, prio 3).
- t=0 P1 runs; t=1 P2 arrives with higher priority → **preempt**; P2 runs 1-4; t=4: P1 (rem 3, prio 2) beats P3 → P1 4-7; P3 7-9.

```mermaid
gantt
    title Priority preemptive
    dateFormat X
    axisFormat %s
    section CPU
    P1 :q1, 0, 1
    P2 :q2, 1, 4
    P1 (resumes) :q3, 4, 7
    P3 :q4, 7, 9
```

CT: P1=7, P2=4, P3=9; TAT = 7, 3, 7; WT = 3, 0, 5 (average **2.67**).

#### [[Starvation]] and [[Aging]]

**Starvation (indefinite blocking):** low-priority processes may **never** run if higher-priority work keeps arriving. (Legend: when the IBM 7094 at MIT was shut down in 1973, a low-priority job submitted in 1967 was reportedly still waiting.)

**Aging:** gradually **increase the priority of processes the longer they wait**, e.g., +1 level every 10 ms in the ready queue, so any process eventually reaches top priority. Implementations: Windows' **balance set manager** boosts threads starved ~4 seconds; Linux CFS achieves it inherently via `vruntime` (a waiting task's vruntime lags, so it becomes the leftmost); MLFQ uses a **periodic priority boost** (see below). HRRN's ratio `(WT+BT)/BT` also grows with waiting time.

> [!tip] Real-World Scenario: Priority inversion and the Mars Pathfinder bug (1997)
> A **low-priority** task holds a mutex; a **high-priority** task blocks waiting for it; a **medium-priority** task (not needing the lock) keeps preempting the low-priority holder, so the high-priority task is effectively delayed by the medium one: **priority inversion**. On Mars Pathfinder it triggered watchdog resets of the spacecraft. **Fix:** **priority inheritance** (the lock holder temporarily inherits the waiter's priority; enabled for the VxWorks mutex via a remote patch). Linux: `PTHREAD_PRIO_INHERIT` (`futex` PI), `PREEMPT_RT`. We revisit in Chapter 4.

### 3.4.5 Round Robin (RR)

**Rule:** a FIFO ready queue plus a fixed **[[Time Quantum]] (time slice)** `q`. The head process runs for up to `q`; if it doesn't finish it is **preempted** and sent to the **tail**. Designed for **time-sharing**: guarantees each of `n` processes gets the CPU within `(n-1) x q`.

**Dry run, master dataset, q = 4** (convention: a newly arriving process enters the queue *before* a preempted process re-enters at the same instant):

| Time | Event | Ready queue after event |
|------|-------|-------------------------|
| 0 | P1 starts (rem 8) | arrivals: P2 at 1, P3 at 2, P4 at 3 queue up: [P2, P3, P4] |
| 4 | P1 preempted (rem 4) → tail | [P2, P3, P4, P1] |
| 4-8 | P2 runs 4, **finishes at 8** | [P3, P4, P1] |
| 8-12 | P3 runs 4 (rem 5) → tail | [P4, P1, P3] |
| 12-16 | P4 runs 4 (rem 1) → tail | [P1, P3, P4] |
| 16-20 | P1 runs 4, **finishes at 20** | [P3, P4] |
| 20-24 | P3 runs 4 (rem 1) → tail | [P4, P3] |
| 24-25 | P4 runs 1, **finishes at 25** | [P3] |
| 25-26 | P3 runs 1, **finishes at 26** | [] |

```mermaid
gantt
    title Round Robin q=4
    dateFormat X
    axisFormat %s
    section CPU
    P1 :a1, 0, 4
    P2 :a2, 4, 8
    P3 :a3, 8, 12
    P4 :a4, 12, 16
    P1 :a5, 16, 20
    P3 :a6, 20, 24
    P4 :a7, 24, 25
    P3 :a8, 25, 26
```

| Process | AT | BT | First start | CT | TAT | WT | RT |
|---------|----|----|-------------|----|-----|----|----|
| P1 | 0 | 8 | 0 | 20 | 20 | 12 | 0 |
| P2 | 1 | 4 | 4 | 8 | 7 | 3 | 3 |
| P3 | 2 | 9 | 8 | 26 | 24 | 15 | 6 |
| P4 | 3 | 5 | 12 | 25 | 22 | 17 | 9 |
| **Avg** | | | | | **18.25** | **11.75** | **4.5** |

RR has the **worst average TAT/WT** here but the **best response times** (4.5 average versus 8.75 for FCFS); that is the trade it makes: **responsiveness over completion time**.

#### Choosing the Time Quantum

```mermaid
flowchart LR
    A["Quantum TOO SMALL<br/>e.g. 1 ms with 1 ms switch cost"] --> A1["Most CPU time wasted on context switches,<br/>cache cold, throughput collapses"]
    B["Quantum TOO LARGE<br/>> longest burst"] --> B1["Degenerates to FCFS:<br/>convoy effect, poor response"]
    C["Quantum JUST RIGHT<br/>about 80% of bursts finish within it"] --> C1["Good response, small overhead"]
```

Efficiency formula: `useful fraction = q / (q + s)` where `s` = context-switch cost.

| Quantum q | Switch cost s | Efficiency |
|-----------|---------------|-----------|
| 1 ms | 1 ms | 50% |
| 4 ms | 1 ms | 80% |
| 10 ms | 1 ms | 91% |
| 100 ms | 1 ms | 99% (but sluggish interactivity with many tasks) |

Rule of thumb: pick `q` so that **~80% of CPU bursts are shorter than `q`**; typical OS slices are **a few ms to ~100 ms**. (Remember from Chapter 2 that the *indirect* cache cost makes the real `s` larger than the textbook figure.)

### 3.4.6 Multilevel Queue (MLQ)

Partition the ready queue into **separate queues by process class**, each with its **own algorithm**; scheduling **between** queues is fixed-priority (a lower queue runs only if all higher queues are empty) or **time-sliced** (e.g., 80% CPU to foreground, 20% to background). A process **stays permanently** in its assigned queue.

```mermaid
flowchart TB
    Q1["Queue 1: System / real-time processes<br/>Priority, highest"] --> Q2["Queue 2: Interactive (foreground)<br/>Round Robin q=8"]
    Q2 --> Q3["Queue 3: Interactive editing / services<br/>RR q=16"]
    Q3 --> Q4["Queue 4: Batch / background<br/>FCFS, lowest"]
    Q1 --> CPU(("CPU"))
    Q2 --> CPU
    Q3 --> CPU
    Q4 --> CPU
```

| Pros | Cons |
|------|------|
| Tailors policy to workload class; low overhead | **Inflexible** (process can't move); lower queues can **starve** under strict priority |

### 3.4.7 Multilevel Feedback Queue (MLFQ)

MLFQ fixes MLQ's rigidity by **letting processes move between queues based on observed behavior**, approximating SJF *without knowing burst lengths*. It is the basis of schedulers in Solaris (TS), BSD, Windows and macOS. The classic rules (Arpaci-Dusseau, OSTEP):

1. **Rule 1:** if Priority(A) > Priority(B), run A.
2. **Rule 2:** if equal, run them in **Round Robin** (quantum of that level).
3. **Rule 3:** a new job enters the **highest** queue.
4. **Rule 4:** if a job uses up its **total allotment** at a level (regardless of how many times it gave up the CPU), it is **demoted**.
5. **Rule 5:** every period `S`, **boost all jobs to the top queue** (prevents starvation, adapts to behavior changes).

```mermaid
flowchart TB
    NEW["New job"] --> A
    A["Queue 0: highest priority<br/>RR, q = 8 ms"]
    B["Queue 1: RR, q = 16 ms"]
    C["Queue 2: lowest, FCFS or large quantum"]
    A -- "uses full quantum (CPU-bound)<br/>demote" --> B
    B -- "uses full quantum<br/>demote" --> C
    A -- "blocks for I/O before quantum ends<br/>stays high" --> A
    C -. "Periodic priority boost every S seconds" .-> A
```

**Why it works:** an interactive task (short bursts, frequent blocking) stays in the high queue and gets fast response; a CPU hog sinks to lower queues, where it runs with long quanta and less urgency, so it behaves like a long job in SJF.

> [!warning] Common Trap
> **Gaming the scheduler:** if demotion only counted "used the full quantum", a malicious job could issue an I/O just before the quantum ends and stay at high priority forever. **Rule 4's total-allotment accounting** closes this loophole. Also tune: the **number of queues, quanta per level, boost interval**; too long a boost interval means starvation, too short penalizes interactive tasks.

### 3.4.8 Comparison on the Master Dataset

| Algorithm | Avg TAT | Avg WT | Avg Response | Context switches | Notes |
|-----------|---------|--------|--------------|------------------|-------|
| FCFS | 15.25 | 8.75 | 8.75 | Lowest | Convoy |
| SJF (non-preemptive) | 14.25 | 7.75 | 7.75 | Low | Optimal for non-preemptive |
| **SRTF** | **13.00** | **6.50** | 4.25 | Medium | **Optimal WT** |
| RR (q=4) | 18.25 | 11.75 | **4.50** | Highest | Best fairness/response, worst TAT |
| Priority | depends on priorities | | | | Starvation risk |

### 3.4.9 Quick "Which Algorithm?" Decision Table

| Scenario | Best-fit policy | Why |
|----------|----------------|-----|
| **Batch / offline jobs** (nightly ETL, render farm) | FCFS or SJF/SRTF-like with known runtimes (backfill in HPC: **Slurm**, **YARN**/**Kubernetes** batch queues) | Throughput and TAT; no interactivity needed |
| **Interactive desktop / server** | **MLFQ-like** or **CFS/EEVDF** | Short bursts get fast response; hogs don't starve others |
| **Time-sharing multi-user** | Round Robin / fair-share | Bounded waiting, fairness |
| **Hard real-time** (airbags, flight control) | **Fixed-priority (Rate Monotonic)** or **EDF**, with `SCHED_FIFO/DEADLINE` | Deadlines are correctness |
| **Soft real-time** (audio/video) | Priority + RR (`SCHED_RR`) | Mostly meet deadlines |
| **Mixed workload with classes** | MLQ with per-queue policy | Separate system vs user vs batch |
| **Cloud multi-tenant** | Weighted fair share (**CFS `cpu.weight`** + quotas) | Proportional sharing among containers |

---

## 3.5 Real-World Mapping: Linux, Real-Time and Containers

### 3.5.1 Linux Scheduling Classes

Linux has several **scheduling classes** checked in strict order of precedence:

| Class | Policies | Used for |
|-------|----------|----------|
| **Stop / Deadline** | `SCHED_DEADLINE` (EDF + Constant Bandwidth Server) | Hard-ish real-time with declared runtime/deadline/period |
| **Real-time** | `SCHED_FIFO` (run until block/yield, no time slice), `SCHED_RR` (RR within a priority), priorities 1-99 | Audio, robotics, telecom. **A busy-looping RT task can freeze the machine** unless RT throttling is on |
| **Fair (CFS/EEVDF)** | `SCHED_OTHER` (normal), `SCHED_BATCH`, `SCHED_IDLE` | Virtually all normal processes |
| **Idle** | | Runs when nothing else can |

### 3.5.2 The Completely Fair Scheduler (CFS)

**Idea:** model an *ideal multitasking CPU* that runs every task at **exactly 1/n speed simultaneously**. Since real CPUs run one task at a time, CFS tracks how far each task has deviated from its fair share and always runs the task that is **most behind**.

**Core mechanics:**
- Each task has **`vruntime`** (virtual runtime): CPU time it has consumed, **scaled by its weight**.
- Weight comes from the `nice` value: **nice 0 = weight 1024**; each nice step changes weight by about **1.25x** (nice -5 is about 3121, nice +5 is about 335).
- When a task runs for `delta` ms: `vruntime += delta x (1024 / weight)`. High-weight (low-nice) tasks accumulate vruntime **slowly**, so they run more; low-weight tasks accumulate it quickly.
- Runnable tasks sit in a **red-black tree keyed by `vruntime`** (a self-balancing BST, O(log n) insert/remove). The scheduler always picks the **leftmost node** (smallest vruntime), cached for O(1) pick.
- **Time slice** = `period x weight / total_weight`, where `period` = `sched_latency` (default ~6 ms x CPU-scaling) stretched to `n x min_granularity` (~0.75 ms) if too many tasks. So everyone runs once per `period`.
- **Sleepers:** a task that sleeps (I/O-bound) doesn't consume vruntime; when it wakes, its vruntime is far behind, so it becomes leftmost and **preempts quickly**: *interactivity falls out of fairness* without explicit heuristics (but its vruntime is clamped to `min_vruntime - bonus` so a long sleeper can't monopolize the CPU on waking).
- **Per-CPU run queues** with periodic **load balancing** (aware of cache and NUMA domains) to keep cores evenly loaded and tasks cache-warm.

```mermaid
flowchart TD
    T["Timer tick or task wakes"] --> U["Update running task:<br/>vruntime += delta x 1024 / weight"]
    U --> C{"Is there a task with<br/>sufficiently smaller vruntime<br/>in the tree?"}
    C -- "No" --> K["Keep running"]
    C -- "Yes" --> P["Preempt: put current back in red-black tree,<br/>pick leftmost (smallest vruntime)"]
    P --> S["Context switch"]
```

**Dry run:** task **A (nice 0, weight 1024)** and **B (nice 5, weight 335)**, slice granularity 3 ms. Per ms, A's vruntime grows by `1024/1024 = 1.0`; B's by `1024/335 = 3.06`.

| Step | Pick (smallest vruntime) | Ran | A vruntime | B vruntime |
|------|--------------------------|-----|-----------|-----------|
| start | tie, pick A | | 0 | 0 |
| 1 | A | 3 ms | 3.0 | 0 |
| 2 | B (0 is smallest) | 3 ms | 3.0 | 9.17 |
| 3 | A (3.0) | 3 ms | 6.0 | 9.17 |
| 4 | A (6.0) | 3 ms | 9.0 | 9.17 |
| 5 | A (9.0 < 9.17) | 3 ms | 12.0 | 9.17 |
| 6 | B (9.17) | 3 ms | 12.0 | 18.3 |

Over time A gets about **three times** B's CPU (`1024 : 335 = 3.06`), automatically.

> [!info] Under the Hood: CFS has been replaced by EEVDF
> Since **Linux 6.6 (late 2023)** the default fair scheduler uses **EEVDF** (Earliest Eligible Virtual Deadline First). It keeps the vruntime/weight concept but picks the **eligible task with the earliest virtual deadline**, tracks per-task **lag**, and enables **latency-sensitive tasks** to get shorter slices without heuristics. Conceptually it is a cleaner version of CFS. Interviews still say "CFS"; mention EEVDF as a sign of up-to-date knowledge.

```bash
# Lab: scheduling in practice
nice -n 10 ./cpu_hog &                       # start with lower priority
renice -n -5 -p <PID>                        # raise priority (needs root)
chrt -p <PID>                                # show the scheduling policy and RT priority
taskset -cp 0,1 <PID>                        # CPU affinity: pin to cores 0 and 1
cat /proc/<PID>/sched | head -30             # vruntime, nr_switches, wait times
perf sched record -- sleep 5 && perf sched latency   # per-task scheduling latency
cat /proc/pressure/cpu                       # PSI: how much runnable tasks are stalled
```

### 3.5.3 Containers, cgroups and CPU Throttling (A Top Production Topic)

Linux limits container CPU in two different ways, and they behave **very** differently:

| Control | cgroup v2 file | Kubernetes | Behavior |
|---------|----------------|-----------|----------|
| **Shares / weight** (relative) | `cpu.weight` | `requests.cpu` | Only matters **under contention**: proportional share. Idle CPU can be used freely |
| **Quota** (hard cap) | `cpu.max` (`quota period`, e.g. `200000 100000`) | `limits.cpu` | **Hard ceiling per period** (100 ms default). Once the quota is spent, **all threads in the cgroup are frozen until the next period** |

**Example of throttling:** limit = 2 CPUs means quota = 200 ms of CPU time per 100 ms window. A service with 8 busy threads burns 200 ms of CPU in **25 ms of wall time**, then is **throttled for ~75 ms**. Average CPU shows "2 cores", but **requests arriving during the freeze see +75 ms latency**: p99 explodes while CPU graphs look fine.

```mermaid
gantt
    title One 100 ms CFS period with quota = 200 ms and 8 busy threads
    dateFormat X
    axisFormat %s
    section Container threads
    Running on 8 cores (burns 200 ms of CPU) :a, 0, 25
    THROTTLED (all threads frozen) :crit, b, 25, 100
```

> [!tip] Real-World Scenario: "Latency spikes after moving to Kubernetes"
> **Detect:** `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total` (Prometheus), or `cat /sys/fs/cgroup/cpu.stat` (`nr_throttled`, `throttled_usec`). **Mitigate:** raise or remove CPU **limits** (keep **requests** for fair shares; many latency-critical teams set requests only), reduce thread counts, or size limits to *peak parallelism*. **JVM link:** the JVM reads the cgroup limit to set `availableProcessors()` (rounded up), which sizes the GC threads, `ForkJoinPool.commonPool` and parallel streams; mismatched limits cause too many threads and heavy throttling. Set `-XX:ActiveProcessorCount` deliberately when needed.

### 3.5.4 Other Systems (Awareness Table)

| System | Approach |
|--------|----------|
| **Windows** | Preemptive, 32 priority levels, MLFQ-like with dynamic boosts (foreground window, I/O completion, starvation prevention); quantum varies by client/server edition |
| **macOS/XNU** | Mach scheduler: priority bands with decay-based dynamic priority |
| **Go runtime (user-level)** | Work-stealing M:N scheduler (GMP); cooperative + async preemption (signal-based since Go 1.14) |
| **JVM / virtual threads** | `ForkJoinPool` work-stealing scheduler for carriers; no time slicing of virtual threads (they yield only on blocking) |
| **Hadoop/YARN, Kubernetes, Slurm** | **Cluster schedulers**: the same ideas (FIFO, fair share, priority, preemption, backfill, bin-packing) at cluster scale, which is the bridge to your HLD vault |
| **Real-time (Rate Monotonic, EDF)** | RM: shorter period = higher priority; schedulable if CPU utilization <= `n(2^(1/n) - 1)` (about 69% for large n). EDF: earliest absolute deadline first; schedulable up to 100% utilization on one core |

---

## 3.6 Industry Problem Lab

### Case 1: "Batch job and API on the same node: API p99 triples"
**Diagnosis:** both are `SCHED_OTHER`; the batch job's many threads dominate runnable tasks. `perf sched latency` shows high wakeup latency for the API threads. **Fixes:** place the batch job under a separate cgroup with low `cpu.weight` or `nice 19`/`SCHED_IDLE`, use `taskset`/cpusets to isolate cores, or separate nodes (Kubernetes taints, QoS classes: Guaranteed/Burstable/BestEffort).

### Case 2: "Throttling, not saturation" (Section 3.5.3)
Look at `nr_throttled`, not average CPU. Fix limits or thread counts.

### Case 3: "A SCHED_FIFO thread froze the box"
An RT thread with a bug (infinite loop) at priority 99 never yields; lower classes (including `sshd`) starve. Linux's **RT throttling** (`sched_rt_runtime_us` = 950000 of 1000000 us, so 95%) leaves 5% so you can recover. Lesson: real-time priority is a loaded weapon.

### Case 4: "Priority inversion in a service with a shared lock"
A background compaction thread (low priority) holds a lock the request thread needs. **Fix:** don't use priorities for application-level work, shorten critical sections, use priority-inheritance mutexes where available, or restructure to avoid shared locks (Chapter 4).

### Case 5: "Run-queue length is 3x the core count"
`vmstat 1` column `r` consistently >> cores means **CPU saturation** (queueing). Capacity-plan or reduce concurrency. If `r` is low but latency is high, look instead at I/O wait, locks (`b` column blocked, `D` state) or throttling.

---

## 3.7 FAANG Interview POV

### Q1. "Compare FCFS, SJF, SRTF and Round Robin. Which is optimal for average waiting time, and why isn't it used in practice?"
**Ideal answer.** FCFS is simplest but suffers the **convoy effect**. **SJF** minimizes average waiting time among non-preemptive algorithms; **SRTF**, its preemptive form, is **optimal overall** (swapping a longer job ahead of a shorter one only increases total waiting). But both need **future burst lengths**, which are unknown, so real OSes predict them with **exponential averaging** or *learn* them via **MLFQ**, and long jobs can **starve**. **Round Robin** sacrifices average turnaround for **bounded response time and fairness**, with a quantum that must balance context-switch overhead against responsiveness. (Quote the dry-run numbers: avg WT 8.75, 7.75, 6.5, 11.75 on a sample dataset.)

### Q2. "How do you choose the time quantum in Round Robin?" (Trade-off)
**Ideal answer.** Too small: overhead `s/(q+s)` dominates and caches go cold, so throughput collapses. Too large: RR degrades to FCFS with a convoy effect and poor interactivity. Aim so that **~80% of CPU bursts finish within one quantum**, large relative to the context-switch cost (microseconds), typically a few ms to ~100 ms. Real kernels adapt: CFS/EEVDF compute slices from the number of runnable tasks and weights, and there is a lower bound (`min_granularity`).

### Q3. "What is starvation? How does aging fix it? What's priority inversion?" (Concept + scenario)
**Ideal answer.** **Starvation** = a ready process is indefinitely denied the CPU because higher-priority work keeps arriving. **Aging** raises a process's priority the longer it waits, so it eventually runs (CFS gets this implicitly via vruntime; MLFQ via periodic boost; Windows via starvation boost). **Priority inversion** = a high-priority task waits on a lock held by a low-priority task that is preempted by a medium-priority one (Mars Pathfinder). Fix with **priority inheritance** or by avoiding locks across priority levels.

### Q4. "How does Linux's CFS work?" (Under the hood)
**Ideal answer.** Per-CPU run queue implemented as a **red-black tree ordered by vruntime**, where vruntime is CPU time scaled inversely by weight (derived from `nice`, ~1.25x per step). The scheduler always runs the **leftmost** (most-behind) task, so over time each task's CPU share is proportional to its weight. Time slices come from a target latency divided by runnable tasks, bounded by a minimum granularity. Sleepers have low vruntime and so preempt quickly, which gives good interactivity without heuristics. **Per-core queues + load balancing** handle multi-core; **cgroups** add hierarchical fair sharing (`cpu.weight`) and quotas (`cpu.max`). Since 6.6 the selection logic is **EEVDF**.

### Q5. "Our service in Kubernetes has CPU at 50% but p99 latency is awful. Why, and what do you check?" (Scenario)
**Ideal answer.** Suspect **CFS bandwidth throttling**: a CPU *limit* gives a quota per 100 ms period, and a multi-threaded app can exhaust it in a fraction of the window, freezing all threads for the remainder. Verify via `cpu.stat` (`nr_throttled`) or `container_cpu_cfs_throttled_periods_total`. Fixes: raise/remove limits (keep requests), reduce parallelism (thread pools, JVM `ActiveProcessorCount`), or use cpusets for guaranteed cores. Also check run-queue length, noisy neighbors (`%steal`), and GC pauses.

### Q6. "Which scheduler would you use for (a) batch analytics, (b) a chat server, (c) an airbag controller?"
**Ideal answer.** (a) Throughput-oriented: FCFS/SJF with backfilling or fair-share batch queues; a long quantum or none. (b) Interactive/latency-sensitive: **MLFQ/CFS-style** with preemption so I/O-bound handlers get quick wake-ups. (c) **Hard real-time**: fixed-priority preemptive (**Rate Monotonic**) or **EDF** with a verified worst-case execution time and bounded interrupt latency on an RTOS or `PREEMPT_RT`; fairness is irrelevant, **determinism** is everything.

### Bonus Rapid-Fire

| Question | One-line answer |
|----------|-----------------|
| Which algorithms are always non-preemptive? | FCFS, SJF (non-preemptive form), HRRN. |
| Always preemptive? | Round Robin, SRTF, MLFQ, CFS/EEVDF. |
| Can be both? | Priority scheduling; MLQ as a framework. |
| Optimal average WT? | SRTF (preemptive), SJF among non-preemptive. |
| Does SJF cause starvation? | Yes, for long jobs. Fix: aging/HRRN. |
| Convoy effect arises in? | FCFS (and any non-preemptive policy with a long job first). |
| Response time vs waiting time? | Response = first CPU grant minus arrival; waiting = total ready-queue time. |
| What does `nice` do? | Adjusts weight in CFS (lower nice = higher weight); does not guarantee anything absolute. |
| cpu.weight vs cpu.max? | Relative share under contention vs hard quota per period. |
| What is a dispatcher? | Performs the context switch to the chosen process; its delay = dispatch latency. |

---

## 3.8 Chapter 3 Cheat Sheet

> [!summary] Key Takeaways
> 1. **TAT = CT - AT; WT = TAT - BT; RT = first start - AT.** Memorize them, compute them fast on a whiteboard.
> 2. **FCFS:** simple, convoy effect. **SJF:** optimal non-preemptive, needs prediction (exponential average). **SRTF:** optimal overall, preemptive. **Priority:** both modes, starvation fixed by **aging**. **RR:** preemptive, fair, best response, quantum is the knob. **MLQ:** fixed classes. **MLFQ:** adaptive, approximates SJF without foreknowledge.
> 3. **Quantum:** too small = switch overhead; too large = FCFS; target ~80% of bursts within one quantum.
> 4. **Linux:** CFS (now **EEVDF**) uses weighted **vruntime** and a **red-black tree**; cgroups add **weights and quotas**; RT classes (`SCHED_FIFO/RR/DEADLINE`) sit above.
> 5. **Production:** throttling (`cpu.max`) explains many p99 incidents; run-queue length and involuntary switches show saturation; priority inversion needs inheritance.

```mermaid
flowchart TD
    Q{"What do you optimize?"} -->|"Avg waiting time, bursts known"| S["SJF / SRTF"]
    Q -->|"Response time, fairness"| R["Round Robin / MLFQ / CFS"]
    Q -->|"Importance classes"| P["Priority (+ aging) / MLQ"]
    Q -->|"Deadlines"| D["Rate Monotonic / EDF"]
    Q -->|"Simplicity / batch"| F["FCFS"]
```

### Flashcards

Formula for turnaround and waiting time?::TAT = CT - AT; WT = TAT - BT.
Which scheduling algorithm is optimal for average waiting time?::SRTF (preemptive SJF); SJF is optimal among non-preemptive.
What is the convoy effect?::Short jobs stuck behind a long job in FCFS, hurting average waiting time and device utilization.
How does aging prevent starvation?::It gradually raises priority of waiting processes so they eventually run.
Round Robin with huge quantum behaves like?::FCFS.
Round Robin with tiny quantum causes?::Excess context-switch overhead and cache thrash.
What does MLFQ rule 5 do?::Periodically boosts all jobs to the top queue to prevent starvation and adapt to behavior changes.
Data structure CFS uses?::Red-black tree keyed by vruntime; picks the leftmost node.
nice 0 weight in CFS?::1024; each nice step changes weight by about 1.25x.
cpu.max in cgroup v2?::Hard CPU quota per period (quota and period in microseconds); causes throttling.
Priority inversion fix?::Priority inheritance (or avoiding lock sharing across priorities).
Which Linux policy is real-time round robin?::SCHED_RR (and SCHED_FIFO for run-until-block).

### Self-Check
- [ ] I can compute TAT/WT/RT for FCFS, SJF, SRTF, Priority and RR by hand.
- [ ] I can classify each algorithm (preemptive / non-preemptive / both) and justify it.
- [ ] I can explain convoy effect, starvation, aging and quantum trade-offs.
- [ ] I can describe CFS (vruntime, weights, red-black tree) and name EEVDF.
- [ ] I can diagnose CPU throttling in containers.

### Forward Links
- Scheduling decisions interact with locks: **priority inversion** and lock convoys return in Chapter 4 ([[Mutex]], [[Semaphores]]).
- Context-switch cost and cache/TLB effects deepen in Chapter 6 ([[TLB (Translation Lookaside Buffer)]]).
- cgroups (`cpu.weight`, `cpu.max`) are fully explained in Chapter 9 ([[cgroups]]).


---
---

# Chapter 4 - Concurrency, Synchronization and Classic Problems
### The Java-heavy chapter: races, atomics, locks, semaphores, monitors and the classic problems

**Chapter goals.** Explain precisely why `count++` is broken; state the three requirements of a correct critical-section solution; describe how Test-and-Set and Compare-and-Swap work in hardware and build locks from them; contrast spinlocks, mutexes, semaphores and monitors and know how Java's `synchronized` implements a monitor; and implement (and defend in an interview) the Producer-Consumer, Readers-Writers and Dining Philosophers solutions, plus a **thread pool**, in clean Java.

```mermaid
flowchart LR
    A["4.1 Race conditions<br/>Atomicity, visibility, ordering"] --> B["4.2 Critical section<br/>3 requirements"]
    B --> C["4.3 Hardware support<br/>TAS, CAS, atomics"]
    C --> D["4.4 Primitives<br/>Spinlock, Mutex, Semaphore, Monitor"]
    D --> E["4.5 Classic problems<br/>Producer-Consumer, Readers-Writers,<br/>Dining Philosophers, Thread pools"]
    E --> F["4.6 Industry lab"]
    F --> G["4.7 Interview POV"]
```

---

## 4.1 Race Conditions

### 4.1.1 Core Concept

A **race condition** exists when the **correctness of a program depends on the relative timing/interleaving of threads** accessing shared mutable data. The root cause (from Chapter 2): threads **share the heap**, and the OS can **preempt a thread between any two machine instructions** (or run threads truly in parallel on different cores).

The innocent-looking `count++` is **three** machine-level steps:

| Step | Instruction (conceptual) | Effect |
|------|--------------------------|--------|
| 1 | `LOAD  R1, [count]` | Read value from memory into a register |
| 2 | `ADD   R1, 1` | Increment in the register |
| 3 | `STORE [count], R1` | Write back |

If two threads interleave these steps, an update is **lost**:

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant M as Memory: count = 5
    participant T2 as Thread 2
    T1->>M: LOAD count (reads 5)
    T2->>M: LOAD count (reads 5)
    T1->>T1: ADD 1 (register = 6)
    T2->>T2: ADD 1 (register = 6)
    T1->>M: STORE 6
    T2->>M: STORE 6
    Note over M: Expected 7, got 6: one increment LOST
```

### 4.1.2 Three Distinct Problems (Interviewers Probe All Three)

| Problem | Meaning | Example | Fix tools |
|---------|---------|---------|-----------|
| **Atomicity** | A compound operation is interleaved by others | `count++`, check-then-act (`if (!map.containsKey(k)) map.put(k, v)`) | `synchronized`, locks, `Atomic*`, `ConcurrentHashMap.putIfAbsent` |
| **Visibility** | One thread's write is not seen by another (values sit in **CPU store buffers/caches or registers**; the JIT may **hoist** a read out of a loop) | A `boolean stop` flag that is never observed | `volatile`, `synchronized`, locks, `Atomic*` (establish *happens-before*) |
| **Ordering** | The compiler/CPU **reorders** instructions (legal if single-threaded semantics are preserved) so other threads see writes in a surprising order | Publishing an object whose fields are not yet visible (broken double-checked locking) | `volatile`, `final` fields, locks, memory barriers |

> [!info] Under the Hood: why visibility and ordering bugs exist
> Each core has private caches and a **store buffer**; writes are queued and become visible to other cores later. Compilers and out-of-order CPUs reorder independent instructions. The **Java Memory Model (JMM)** defines **happens-before** rules (unlock then lock of the same monitor; `volatile` write then read of the same variable; `Thread.start()`/`join()`; `final` field freeze) that **constrain** reordering and force visibility. A `volatile` write compiles on x86 to a store followed by a **full fence** (`lock addl $0,(%rsp)`), which drains the store buffer.

### 4.1.3 Java Demo: Reproducing and Fixing a Race

```java
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.LongAdder;

public class RaceDemo {
    static int unsafeCount = 0;                       // plain shared variable
    static int syncCount = 0;                         // protected by a lock
    static final AtomicInteger atomicCount = new AtomicInteger();
    static final LongAdder adder = new LongAdder();
    static final Object lock = new Object();

    public static void main(String[] args) throws InterruptedException {
        final int threads = 4, perThread = 1_000_000;
        Thread[] workers = new Thread[threads];

        for (int i = 0; i < threads; i++) {
            workers[i] = new Thread(() -> {
                for (int j = 0; j < perThread; j++) {
                    unsafeCount++;                                  // (1) RACE
                    synchronized (lock) { syncCount++; }            // (2) mutual exclusion
                    atomicCount.incrementAndGet();                  // (3) hardware atomic
                    adder.increment();                              // (4) striped counter
                }
            });
            workers[i].start();
        }
        for (Thread t : workers) t.join();                          // wait for all

        System.out.println("Expected : " + (threads * perThread));
        System.out.println("unsafe   : " + unsafeCount);             // typically LESS
        System.out.println("sync     : " + syncCount);
        System.out.println("atomic   : " + atomicCount.get());
        System.out.println("adder    : " + adder.sum());
    }
}
```

**Line-by-line walkthrough**
1. Four threads each perform one million increments on four different counters.
2. **(1) `unsafeCount++`** is load/add/store, so interleaving **loses updates**; the printed value is almost always less than 4,000,000 and **varies between runs** (the hallmark of a race).
3. **(2) `synchronized (lock)`** makes the three steps a **critical section**: only one thread inside at a time (mutual exclusion), and the unlock/lock pair guarantees **visibility** (happens-before). Correct, but threads **block** under contention.
4. **(3) `AtomicInteger.incrementAndGet()`** is a single hardware atomic (`LOCK XADD` on x86): no lock, no blocking, but all cores fight over **one cache line**.
5. **(4) `LongAdder`** keeps a **set of striped cells**; each thread tends to update its own cell, and `sum()` adds them up. Under heavy contention it is **several times faster** than `AtomicLong`, trading a slightly slower/non-atomic `sum()` snapshot.
6. `join()` guarantees that all workers finished *and* that their writes are visible to `main` (happens-before).

> [!warning] Common Trap
> "`volatile int count; count++` is thread-safe." **No.** `volatile` gives **visibility and ordering, not atomicity**; `count++` is still read-modify-write. Use `AtomicInteger`. Likewise a `synchronized` getter with an unsynchronized setter is *not* safe: **all** accesses to the shared state must use the **same lock**.

---

## 4.2 The Critical Section Problem

A **critical section (CS)** is a code region that accesses shared resources and must not be executed by more than one thread at a time. Every protocol has four parts:

```mermaid
flowchart LR
    R["Remainder section<br/>(no shared access)"] --> E["ENTRY section<br/>request permission"] --> C["CRITICAL SECTION<br/>touch shared data"] --> X["EXIT section<br/>release"] --> R
```

### 4.2.1 The Three Requirements

| Requirement | Definition | What a violation looks like |
|-------------|------------|-----------------------------|
| **1. Mutual Exclusion** | If one thread is in its CS, **no other** may be in theirs | Corrupted data (lost updates) |
| **2. Progress** | If **no one is in the CS** and some threads want in, **only threads trying to enter** take part in choosing who goes next, and that choice **cannot be postponed indefinitely** | A thread outside the CS (in its remainder section) blocks others; or everyone waits forever though the CS is free (**deadlock-like**) |
| **3. Bounded Waiting** | After a thread requests entry, there is a **bound** on the number of times others may enter before it gets in | **Starvation**: unlucky thread loses every race |

> [!quote] Interview Gold
> Most candidates remember only mutual exclusion. Naming **Progress** and **Bounded Waiting** and noting what violates each shows depth. A plain **spinlock gives ME and progress but *not* bounded waiting**; `synchronized` is unfair (no bounded-waiting guarantee), whereas `new ReentrantLock(true)` is **fair** (FIFO hand-off), at a throughput cost.

### 4.2.2 Software Solution: Peterson's Algorithm (2 Threads)

A classic that satisfies **all three** requirements using two shared variables, `flag[2]` (interest) and `turn` (whose turn to defer):

```text
// Thread i (the other thread is j = 1 - i)
flag[i] = true;          // I want in
turn = j;                // but you go first if you also want in
while (flag[j] && turn == j) { /* spin */ }
    // ---- critical section ----
flag[i] = false;         // I'm done
```

- **Mutual exclusion:** both can only be in if `turn` is both `i` and `j`: impossible.
- **Progress / bounded waiting:** if `j` doesn't want in (`flag[j] == false`), `i` enters; if both want in, `turn` alternates, so each waits for **at most one** turn of the other.

> [!warning] Common Trap
> Peterson's algorithm is **broken on modern CPUs without memory barriers**: store buffers and reordering can let both threads read stale `flag` values. It illustrates ideas but real systems use **atomic instructions** (next section). (In Java you would need `volatile`/`VarHandle` fences on every access.)

### 4.2.3 Why Not Just Disable Interrupts?

On a **single-core** CPU, disabling interrupts before the CS stops preemption, and the kernel does this for tiny critical sections. But it **doesn't work on multi-core** (other cores keep running), is **dangerous** in user code (a bug hangs the machine; it's a privileged instruction anyway: Chapter 1), and hurts interrupt latency. Multi-core needs **atomic hardware instructions**.

---

## 4.3 Hardware Synchronization: Test-and-Set, Compare-and-Swap, Atomics

### 4.3.1 The Idea

If the hardware provides an instruction that performs a **read-modify-write as one indivisible step** (no other core can intervene), we can build locks and lock-free structures.

**How the hardware does it:** x86 uses the **`LOCK` prefix** (implied for `XCHG` with memory), which makes the core **hold the cache line in exclusive/modified state** (via the **cache-coherence protocol, e.g. MESI**) for the duration of the operation so that no other core can read or write it in between. ARM uses **LL/SC** (`LDXR`/`STXR`: store succeeds only if nobody touched the line since the load) or single-instruction **LSE atomics** (`CAS`, `LDADD`).

### 4.3.2 Test-and-Set (TAS)

Atomically: **read the old value, write 1, return the old value.**

```text
boolean TestAndSet(boolean *target) {   // executed ATOMICALLY by hardware
    boolean old = *target;
    *target = true;
    return old;
}
// Lock:    while (TestAndSet(&lock)) { /* spin */ }
// Unlock:  lock = false;
```

If it returns `false`, the caller got the lock; `true` means someone else holds it. (x86: `XCHG`; Java: `AtomicBoolean.getAndSet(true)`.)

### 4.3.3 Compare-and-Swap (CAS)

Atomically: **if `*addr == expected` then `*addr = new` and return success; else fail (and nothing changes).**

```text
boolean CAS(int *addr, int expected, int newVal) {   // atomic
    if (*addr == expected) { *addr = newVal; return true; }
    return false;
}
```

x86 `LOCK CMPXCHG`. CAS is the foundation of **optimistic, lock-free** algorithms: *read, compute, try to commit; if someone interfered, retry.*

```java
import java.util.concurrent.atomic.AtomicInteger;

public class CasCounter {
    private final AtomicInteger value = new AtomicInteger(0);

    public int increment() {
        int prev, next;
        do {
            prev = value.get();               // 1) snapshot
            next = prev + 1;                  // 2) compute privately
        } while (!value.compareAndSet(prev, next));   // 3) commit only if unchanged
        return next;
    }
}
```

**Walkthrough:** read `prev`; compute `next`; `compareAndSet` succeeds **only if** `value` still equals `prev`. If another thread incremented in between, CAS fails and we **loop and retry** with the fresh value. No thread ever blocks, so a stalled thread cannot hold others up (**lock-free** progress), though under heavy contention many retries waste work.

> [!warning] Common Trap: the **ABA problem**
> CAS only checks that the value *looks the same*. If it changed `A -> B -> A` in between, CAS succeeds even though the state **did** change. Classic victim: a lock-free **stack pop** where the node `A` was popped, freed, and the same address was reused (`A` pushed back with a different `next`). **Fix:** attach a **version stamp** (`AtomicStampedReference`, `AtomicMarkableReference`), use **hazard pointers** (C/C++), or rely on garbage collection (in Java, nodes are not reused while referenced, which reduces but doesn't eliminate ABA).

### 4.3.4 Building a Spinlock in Java

```java
import java.util.concurrent.atomic.AtomicBoolean;

public class SpinLock {
    private final AtomicBoolean locked = new AtomicBoolean(false);

    // Test-and-Set lock: simple but hammers the cache line
    public void lockTAS() {
        while (locked.getAndSet(true)) {   // atomic exchange: returns old value
            Thread.onSpinWait();           // PAUSE hint to the CPU
        }
    }

    // Test-and-Test-and-Set: spin on a cheap READ first
    public void lock() {
        while (true) {
            while (locked.get()) {         // read-only spin: stays in local cache (Shared state)
                Thread.onSpinWait();
            }
            if (!locked.getAndSet(true)) { // looks free: try the atomic write once
                return;                    // acquired
            }
        }
    }

    public void unlock() {
        locked.set(false);                 // volatile write releases and publishes prior writes
    }
}
```

**Walkthrough**
1. `locked` false means free. `getAndSet(true)` atomically sets it and returns the previous value; if the previous value was `false`, **we own the lock**.
2. **TAS version:** every spin iteration is an atomic write, which forces the cache line into exclusive state on this core and **invalidates all other cores' copies**: with N spinners the line ping-pongs constantly (**cache-coherence traffic storm**).
3. **TTAS version:** spin on a plain `get()` first; all waiters keep the line in **Shared** state in their own caches (no bus traffic) until the holder releases it, then they attempt the atomic. Far less contention.
4. `Thread.onSpinWait()` emits the x86 `PAUSE` instruction: saves power, avoids pipeline flush penalties, and helps the sibling hyper-thread.
5. `unlock()` is a `volatile` write: it gives **release semantics**, so all writes made inside the critical section are visible to the next owner.
6. **Limitations:** not reentrant, **no fairness** (violates *bounded waiting*), wastes CPU while spinning, and is **dangerous if the holder is preempted** (waiters burn their whole time slice spinning on a lock whose owner isn't even running).

> [!tip] Real-World Scenario: when spinlocks are actually right
> Spinlocks are used **inside the kernel** for very short critical sections (interrupt handlers can't sleep) and in user space only when the **hold time is shorter than a context switch** (about a microsecond) and the owner is guaranteed to be running on another core. **Linux `futex`-based mutexes and the JVM's monitors do a short adaptive spin first** (gamble the owner releases soon), then **park** the thread in the kernel. That hybrid gives the best of both.

---

## 4.4 Synchronization Primitives

### 4.4.1 Spinlock vs. Mutex

| | **Spinlock** | **[[Mutex]]** (sleeping lock) |
|---|--------------|----------------------|
| Waiting behavior | **Busy-wait** (burns CPU) | **Sleeps**: thread moves to Waiting state; CPU runs others |
| Cost when contended | Wastes CPU cycles; fine if wait is shorter than a context switch | Two context switches (sleep + wake): ~microseconds |
| Good for | Very short CS, multi-core, kernel/interrupt context | Longer CS, user-space code, most application locks |
| Single-core | **Useless/harmful** (spinner prevents the holder from running) | Fine |
| Ownership | Usually none | **Owner-only unlock** (the thread that locked must unlock) |

**How a modern mutex works (Linux `futex`):** the **fast path is entirely in user space**: an atomic CAS on an integer (0 = free, 1 = locked). Only on **contention** does the thread make a `futex(FUTEX_WAIT)` syscall to sleep, and the unlocker calls `futex(FUTEX_WAKE)` if there are waiters.

```mermaid
sequenceDiagram
    participant A as Thread A
    participant L as lock word (user memory)
    participant B as Thread B
    participant K as Kernel futex queue
    A->>L: CAS 0 to 1 (succeeds, NO syscall)
    Note over A: A is in the critical section
    B->>L: CAS 0 to 1 (fails, locked)
    B->>L: Set state = locked-with-waiters
    B->>K: futex_wait(lock word) syscall, B sleeps (Waiting state)
    A->>L: Unlock: sees waiters flag
    A->>K: futex_wake(lock word) syscall
    K-->>B: B becomes Ready, scheduled later
    B->>L: Retry CAS, acquires
```

> [!info] Under the Hood
> This is why **uncontended locking is nearly free** (a single atomic, ~20 cycles) while **contended locking is expensive** (syscalls + context switches). It's also why a `futex`-heavy `strace`/`perf` profile signals lock contention (Chapter 1 case 3).

### 4.4.2 [[Semaphores]] (Dijkstra, 1965)

A semaphore is an **integer counter** with two **atomic** operations:

- **`wait()` / `P()` / `acquire()`**: if `S > 0` then `S--`, else **block** until `S > 0`.
- **`signal()` / `V()` / `release()`**: `S++` and wake one waiter.

| Type | Initial value | Use |
|------|---------------|-----|
| **Binary semaphore** | 0 or 1 | Mutual exclusion; **signaling** between threads |
| **Counting semaphore** | N | Limit access to **N identical resources**: connection pool, rate/concurrency limiter, bounded buffer slots |

```mermaid
stateDiagram-v2
    [*] --> Available: S = N (N permits)
    Available --> Available: acquire() while S > 0 : S = S - 1
    Available --> Exhausted: acquire() makes S = 0
    Exhausted --> Exhausted: acquire() BLOCKS caller (queued)
    Exhausted --> Available: release() : wakes one waiter or S = S + 1
```

**Mutex vs. binary semaphore (a favorite trap):**

| | Mutex | Binary semaphore |
|---|-------|------------------|
| **Ownership** | **Yes**: only the locker may unlock | **No**: any thread may `release()` |
| Purpose | **Locking** a resource | **Signaling** between threads (one thread releases, another acquires) |
| Priority inheritance | Often supported | Generally not (no owner to boost) |
| Recursive locking | Possible (reentrant mutex) | No |

```java
import java.util.concurrent.Semaphore;

// A bounded resource pool: at most 3 concurrent DB connections
public class ConnectionLimiter {
    private final Semaphore permits = new Semaphore(3, true);   // 3 permits, fair (FIFO)

    public void useConnection(int id) throws InterruptedException {
        permits.acquire();                       // P(): blocks if all 3 are in use
        try {
            System.out.println("Task " + id + " using a connection");
            Thread.sleep(200);                   // simulate work
        } finally {
            permits.release();                   // V(): ALWAYS release in finally
        }
    }
}
```

**Walkthrough:** `new Semaphore(3, true)` creates 3 permits; the `true` makes waiting FIFO (fair). `acquire()` decrements or blocks; `try/finally` guarantees the permit returns even on exceptions (a **leaked permit** slowly starves the system). Same pattern as `Semaphore` guards in rate limiters and bulkheads (Resilience4j).

> [!warning] Common Trap
> Semaphore bugs are **order-sensitive**: swapping two `acquire()` calls can **deadlock** (see Producer-Consumer below), and forgetting `release()` leaks permits. Also, a semaphore does not track *who* holds a permit, so you cannot detect "release by non-holder" errors.

### 4.4.3 [[Monitors]]

Semaphores are low-level and error-prone (any misplaced `P`/`V` breaks everything). A **monitor** is a **language-level construct** (Hoare/Brinch Hansen, 1970s) that bundles: **(1) shared data, (2) the procedures that access it, (3) an implicit mutual-exclusion lock** (only one thread active inside the monitor), and **(4) condition variables** for waiting until a state holds.

Condition-variable operations: **`wait()`** (atomically release the monitor lock and sleep), **`signal()/notify()`** (wake a waiter, which must re-acquire the lock before continuing).

> [!info] Under the Hood: Mesa vs. Hoare semantics, and why you must loop
> - **Hoare:** signal transfers the monitor to the waiter immediately (the condition is *guaranteed* true).
> - **Mesa** (used by Java, pthreads, nearly everything): signal is merely a **hint**; the woken thread goes back to compete for the lock, and meanwhile another thread may have changed the state. Also **spurious wakeups** can occur.
> - **Therefore the condition must be re-checked in a `while` loop, never an `if`.** This is one of the most common concurrency interview checks.

**How Java implements monitors:** *every Java object* can act as a monitor.

```mermaid
stateDiagram-v2
    [*] --> NEW
    NEW --> RUNNABLE: start()
    RUNNABLE --> BLOCKED: wants a monitor held by another thread (entry set)
    BLOCKED --> RUNNABLE: acquires the monitor
    RUNNABLE --> WAITING: Object.wait(), join(), LockSupport.park()
    WAITING --> BLOCKED: notify()/notifyAll(): must re-acquire monitor first
    WAITING --> RUNNABLE: join done or unpark()
    RUNNABLE --> TIMED_WAITING: sleep(ms), wait(ms), parkNanos
    TIMED_WAITING --> RUNNABLE: timeout or notify
    RUNNABLE --> TERMINATED: run() ends
    TERMINATED --> [*]
```

- `synchronized` method/block: JVM bytecode `monitorenter`/`monitorexit` on the object; the **object header (mark word)** stores the lock state.
- **Escalation:** uncontended: a cheap **thin/lightweight lock** using a **CAS on the object header** (no syscall). On contention: **inflated** to a full **`ObjectMonitor`** (owner, recursion count, **entry set** for blocked threads, **wait set** for `wait()`ers); threads **spin briefly (adaptive spinning)**, then **park** (futex). (Biased locking was deprecated in JDK 15 and removed in later releases.) Locks are **reentrant**: the same thread can re-enter.
- `wait()` releases the monitor and moves the thread to the wait set (`WAITING`); `notify()` moves one waiter to the entry set; it runs only after the notifier exits the synchronized block and the waiter re-acquires the lock.
- A **Java thread in `BLOCKED`/`WAITING`** maps to an **OS thread asleep in `futex_wait`**: consuming memory but no CPU (Chapter 2).

**`synchronized` vs `ReentrantLock`:**

| | `synchronized` | `ReentrantLock` |
|---|----------------|-----------------|
| Release | Automatic (block exit, even on exception) | **Manual**: `unlock()` in `finally` |
| Try without blocking / timeout | No | `tryLock()`, `tryLock(timeout)` |
| Interruptible wait | No | `lockInterruptibly()` |
| Fairness option | No | `new ReentrantLock(true)` |
| Multiple condition queues | One wait set per object | **Multiple `Condition`s** per lock |
| Diagnostics | Shown in thread dumps | Shown too (owner info via `ReentrantLock` internals/JMX) |
| Virtual-thread friendliness | **Pinned** before JDK 24 | OK |
| Default choice | Simple cases | When you need timeouts, interruptibility, fairness, multiple conditions |

```java
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class BoundedCounter {
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notZero = lock.newCondition();
    private int value;

    public void increment() {
        lock.lock();
        try {
            value++;
            notZero.signal();               // wake one thread waiting for value > 0
        } finally {
            lock.unlock();                  // ALWAYS in finally
        }
    }

    public void decrementBlocking() throws InterruptedException {
        lock.lock();
        try {
            while (value == 0) {            // WHILE, not if (Mesa semantics + spurious wakeups)
                notZero.await();            // releases the lock and sleeps atomically
            }
            value--;
        } finally {
            lock.unlock();
        }
    }
}
```

### 4.4.4 Memory Model Cheat Sheet

| Tool | Mutual exclusion | Atomicity of compound ops | Visibility | Ordering | Blocking? |
|------|------------------|---------------------------|-----------|----------|-----------|
| `volatile` | No | No (single read/write only) | **Yes** | **Yes** | No |
| `synchronized` / `ReentrantLock` | **Yes** | Yes (inside the block) | **Yes** | **Yes** | Yes |
| `Atomic*` / CAS | No (lock-free) | Yes (single variable) | **Yes** | **Yes** | No |
| `LongAdder` | No | Yes (sum is eventually consistent) | Yes | n/a | No |
| `final` fields | n/a | n/a | Safe publication after construction | Yes | No |

---

## 4.5 Classic Synchronization Problems

### 4.5.1 The Producer-Consumer Problem (Bounded Buffer)

**Problem.** Producers add items to a **fixed-size buffer**; consumers remove them. Requirements: (1) a producer must **wait when the buffer is full**; (2) a consumer must **wait when it's empty**; (3) buffer access is **mutually exclusive**. This pattern is *everywhere*: thread-pool task queues, Kafka producer buffers, logging pipelines, TCP socket buffers, `BlockingQueue`.

```mermaid
flowchart LR
    P1["Producer 1"] --> B
    P2["Producer 2"] --> B
    subgraph B["Bounded buffer, capacity N"]
        direction LR
        S1["slot"] --- S2["slot"] --- S3["slot"] --- S4["slot"]
    end
    B --> C1["Consumer 1"]
    B --> C2["Consumer 2"]
    B -. "FULL: producers wait" .-> P1
    B -. "EMPTY: consumers wait" .-> C1
```

#### Solution A: Monitor with `wait()` / `notifyAll()`

```java
public class BoundedBuffer<T> {
    private final Object[] items;
    private int head = 0, tail = 0, count = 0;

    public BoundedBuffer(int capacity) {
        this.items = new Object[capacity];
    }

    public synchronized void put(T item) throws InterruptedException {
        while (count == items.length) {          // full: wait (while, not if!)
            wait();                              // releases monitor, sleeps
        }
        items[tail] = item;
        tail = (tail + 1) % items.length;        // circular buffer
        count++;
        notifyAll();                             // wake consumers (and other producers)
    }

    @SuppressWarnings("unchecked")
    public synchronized T take() throws InterruptedException {
        while (count == 0) {                     // empty: wait
            wait();
        }
        T item = (T) items[head];
        items[head] = null;                      // help GC
        head = (head + 1) % items.length;
        count--;
        notifyAll();                             // wake producers waiting for space
        return item;
    }
}
```

**Driver:**

```java
public class ProducerConsumerDemo {
    private static final int POISON = -1;        // sentinel telling the consumer to stop

    public static void main(String[] args) throws Exception {
        BoundedBuffer<Integer> buffer = new BoundedBuffer<>(5);

        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 10; i++) {
                    buffer.put(i);
                    System.out.println("Produced " + i);
                }
                buffer.put(POISON);              // shut down signal
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });

        Thread consumer = new Thread(() -> {
            try {
                while (true) {
                    int v = buffer.take();
                    if (v == POISON) break;
                    System.out.println("   Consumed " + v);
                }
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });

        producer.start(); consumer.start();
        producer.join();  consumer.join();
    }
}
```

**Walkthrough**
1. `synchronized` on `put`/`take` makes each method a **critical section on the buffer object's monitor**: mutual exclusion on `items/head/tail/count`.
2. `while (count == items.length) wait();`: if full, the producer **atomically releases the monitor and sleeps** in the wait set. The `while` re-checks after waking (Mesa semantics, spurious wakeups, and another producer may have refilled the slot first).
3. After inserting, `notifyAll()` wakes **all** waiters. We use `notifyAll`, not `notify`, because producers and consumers share **one wait set**: `notify()` might wake another *producer* when the buffer is full, and the wake-up is "consumed" without progress, leaving everyone asleep (a **lost-wakeup deadlock**).
4. The circular indices `% length` implement a ring buffer in O(1).
5. The **poison pill** (`POISON`) is a clean shutdown protocol: with *k* consumers, send *k* pills.
6. If you want separate wait queues (only wake consumers when data arrives, only producers when space frees), use `ReentrantLock` with **two `Condition`s** (`notFull`, `notEmpty`), which is exactly what `ArrayBlockingQueue` does internally.

> [!warning] Common Trap
> The three classic bugs: **(1) `if` instead of `while`** around `wait()`, **(2) `notify()` instead of `notifyAll()`** with multiple wait conditions on one monitor, **(3) calling `wait()`/`notify()` without holding the monitor** (`IllegalMonitorStateException`). Also **`sleep()` keeps holding locks; `wait()` releases the monitor.**

#### Solution B: Three Semaphores (the textbook solution)

```java
import java.util.concurrent.Semaphore;

public class SemaphoreBuffer<T> {
    private final Object[] items;
    private int head = 0, tail = 0;
    private final Semaphore empty;                    // counts FREE slots
    private final Semaphore full = new Semaphore(0);  // counts FILLED slots
    private final Semaphore mutex = new Semaphore(1); // protects indices

    public SemaphoreBuffer(int n) { items = new Object[n]; empty = new Semaphore(n); }

    public void put(T item) throws InterruptedException {
        empty.acquire();             // 1) wait for a free slot (FIRST!)
        mutex.acquire();             // 2) then lock the buffer
        items[tail] = item; tail = (tail + 1) % items.length;
        mutex.release();             // 3) unlock
        full.release();              // 4) announce a filled slot
    }

    @SuppressWarnings("unchecked")
    public T take() throws InterruptedException {
        full.acquire();              // wait for data
        mutex.acquire();
        T item = (T) items[head]; items[head] = null; head = (head + 1) % items.length;
        mutex.release();
        empty.release();             // announce a free slot
        return item;
    }
}
```

**Why the order matters:** `empty`/`full` are **counting semaphores for resources (signaling)**; `mutex` is a **binary semaphore for mutual exclusion**. If a producer did `mutex.acquire()` **before** `empty.acquire()` and the buffer were full, it would **sleep holding the mutex**, so no consumer could ever enter to free a slot: **deadlock** (Chapter 5). *Acquire the resource-count semaphore first, the mutex last, release in reverse.*

#### Solution C: `BlockingQueue` (what you'd write in production)

```java
import java.util.concurrent.*;

public class BlockingQueueDemo {
    public static void main(String[] args) throws Exception {
        BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(5);   // bounded: back-pressure

        ExecutorService pool = Executors.newFixedThreadPool(2);
        pool.submit(() -> {
            for (int i = 1; i <= 10; i++) { queue.put(i); }           // blocks if full
            queue.put(-1);                                            // poison pill
            return null;
        });
        pool.submit(() -> {
            int v;
            while ((v = queue.take()) != -1) {                        // blocks if empty
                System.out.println("Consumed " + v);
            }
            return null;
        });
        pool.shutdown();
        pool.awaitTermination(5, TimeUnit.SECONDS);
    }
}
```

**Walkthrough:** `ArrayBlockingQueue` internally uses one `ReentrantLock` and two `Condition`s (`notFull`, `notEmpty`), the same algorithm as Solution A but production-hardened. **Bounded** capacity gives **back-pressure** (producers slow down instead of exhausting memory); an *unbounded* `LinkedBlockingQueue` is a classic cause of **OOM under load** (the same reason thread-pool queues should be bounded). Other options: `LinkedBlockingQueue` (separate head/tail locks, higher throughput), `SynchronousQueue` (hand-off, zero capacity, used by `CachedThreadPool`), `PriorityBlockingQueue`, and **LMAX Disruptor** (lock-free ring buffer) for ultra-low latency.

> [!tip] Real-World Scenario: Producer-Consumer is the heart of system design
> *Kafka*: producers append to a bounded partition log; consumers pull at their own pace (the offset acts as decoupling). *Thread pools*: the `ThreadPoolExecutor` work queue **is** a bounded buffer. *Logging*: async appenders buffer log events. *Netty*: event loops consume from task queues. When you design a pipeline, ask: **what happens when the producer outpaces the consumer?** (block, drop, spill to disk, or reject: the back-pressure policy.)

### 4.5.2 The Readers-Writers Problem

**Problem.** A shared data structure is read by many and modified by few. **Multiple readers may read concurrently** (reading doesn't change anything), but a **writer needs exclusive access** (no readers, no other writer). Forcing readers to exclude each other (a plain mutex) wastes parallelism in read-heavy workloads (caches, config stores, routing tables).

| Variant | Policy | Problem |
|---------|--------|---------|
| **First** (reader preference) | A reader never waits unless a writer is *actively writing* | **Writers can starve** if readers keep arriving |
| **Second** (writer preference) | Once a writer is waiting, **no new readers** start | **Readers can starve** |
| **Third** (fair) | Arrival order (FIFO-ish) | Lower throughput, no starvation |

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Reading: first reader arrives (readLock)
    Reading --> Reading: more readers join (concurrent)
    Reading --> Idle: last reader leaves
    Idle --> Writing: writer arrives (writeLock, exclusive)
    Writing --> Idle: writer leaves
    Reading --> Reading: writer WAITS until all readers leave
```

```java
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class ReadWriteCache<K, V> {
    private final Map<K, V> map = new HashMap<>();
    private final ReentrantReadWriteLock rwLock = new ReentrantReadWriteLock(); // non-fair default
    private final Lock readLock  = rwLock.readLock();
    private final Lock writeLock = rwLock.writeLock();

    public V get(K key) {
        readLock.lock();                 // SHARED: many readers at once
        try {
            return map.get(key);
        } finally {
            readLock.unlock();
        }
    }

    public void put(K key, V value) {
        writeLock.lock();                // EXCLUSIVE: blocks readers and writers
        try {
            map.put(key, value);
        } finally {
            writeLock.unlock();
        }
    }

    // Lock DOWNGRADING (allowed): write -> read without a gap
    public V putThenRead(K key, V value) {
        writeLock.lock();
        try {
            map.put(key, value);
            readLock.lock();             // acquire read BEFORE releasing write
        } finally {
            writeLock.unlock();          // now holding only the read lock
        }
        try {
            return map.get(key);
        } finally {
            readLock.unlock();
        }
    }
}
```

**Walkthrough**
1. `ReentrantReadWriteLock` manages a **shared (read) mode** and an **exclusive (write) mode** using one `int` of state (high 16 bits = readers, low 16 bits = write holds) updated by CAS.
2. `get` takes the read lock: any number of threads may hold it simultaneously, but **not while a writer holds the write lock**.
3. `put` takes the write lock: it waits until all readers leave and blocks new readers.
4. **Downgrading** (write to read) is supported so a writer can read its own update atomically. **Upgrading** (read to write) is **not**: two readers both trying to upgrade would **deadlock** waiting for each other to release the read lock.
5. `new ReentrantReadWriteLock(true)` gives a **fair** policy (prevents writer starvation at some throughput cost). Non-fair mode only avoids *indefinite* writer starvation heuristically (a writer at the head of the queue blocks new readers).
6. For extreme read-mostly paths, **`StampedLock.tryOptimisticRead()`** reads without locking and then *validates* (retrying under a read lock if a writer intervened). It is **non-reentrant**.

> [!warning] Common Trap
> A read-write lock is **not always faster**: with short critical sections, lock bookkeeping dwarfs the benefit, and a writer-heavy workload degenerates to a mutex. Prefer **`ConcurrentHashMap`**, **copy-on-write** (`CopyOnWriteArrayList`, immutable snapshots swapped via `AtomicReference`) or **sharding** where possible. Benchmark before choosing.

### 4.5.3 The Dining Philosophers Problem

**Problem (Dijkstra).** Five philosophers sit around a table; there is **one fork between each pair** (5 forks). A philosopher alternates between **thinking** and **eating**, and needs **both adjacent forks** to eat. Design a protocol so that no philosopher **deadlocks** (everyone holds one fork forever) or **starves**. It models any system where threads need **multiple resources** (two locks, two rows, two accounts).

```mermaid
flowchart TB
    P0(("P0")) --- F0["Fork 0"]
    F0 --- P1(("P1"))
    P1 --- F1["Fork 1"]
    F1 --- P2(("P2"))
    P2 --- F2["Fork 2"]
    F2 --- P3(("P3"))
    P3 --- F3["Fork 3"]
    F3 --- P4(("P4"))
    P4 --- F4["Fork 4"]
    F4 --- P0
```

**The naive (broken) solution:** each philosopher grabs the **left fork, then the right fork**. If **all five pick up their left fork simultaneously**, each waits forever for the right fork held by the neighbor: **circular wait, so deadlock** (all four [[Deadlock]] conditions hold; Chapter 5).

| Solution | How it breaks a deadlock condition | Trade-off |
|----------|-----------------------------------|-----------|
| **Resource hierarchy (lock ordering)** | Number the forks; always pick up the **lower-numbered first** → breaks **circular wait** | Simple, no deadlock; the last philosopher acts differently; no fairness guarantee |
| **Limit to N-1 diners** (semaphore of 4 "seats") | At most 4 compete for 5 forks, so at least one can always get two | Simple; reduces concurrency slightly |
| **`tryLock` with back-off** | Release the first fork if the second isn't available → breaks **hold-and-wait** | Risk of **livelock** (everyone retries in lock-step); add random back-off |
| **Arbitrator / waiter** | A single mutex guards "pick up both forks" (**atomic acquisition**) | Serializes fork pickup; bottleneck |
| **Chandy-Misra** | Forks are "clean/dirty" and passed by request (distributed, fair) | More complex, but works with no central coordinator |

```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

public class DiningPhilosophers {

    static class Philosopher implements Runnable {
        private final int id;
        private final Lock first, second;     // acquisition order (resource hierarchy)

        Philosopher(int id, int leftIdx, int rightIdx, Lock[] forks) {
            this.id = id;
            // Always lock the LOWER-numbered fork first => no circular wait possible
            if (leftIdx < rightIdx) { first = forks[leftIdx];  second = forks[rightIdx]; }
            else                    { first = forks[rightIdx]; second = forks[leftIdx];  }
        }

        @Override public void run() {
            try {
                for (int meal = 1; meal <= 3; meal++) {
                    think();
                    first.lock();
                    try {
                        second.lock();
                        try {
                            eat(meal);
                        } finally { second.unlock(); }
                    } finally { first.unlock(); }
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }

        private void think() throws InterruptedException {
            Thread.sleep((long) (Math.random() * 50));
        }
        private void eat(int meal) throws InterruptedException {
            System.out.println("Philosopher " + id + " eating meal " + meal);
            Thread.sleep((long) (Math.random() * 50));
        }
    }

    public static void main(String[] args) throws InterruptedException {
        final int N = 5;
        Lock[] forks = new Lock[N];
        for (int i = 0; i < N; i++) forks[i] = new ReentrantLock();

        Thread[] threads = new Thread[N];
        for (int i = 0; i < N; i++) {
            // Philosopher i sits between fork i (left) and fork (i+1) % N (right)
            threads[i] = new Thread(new Philosopher(i, i, (i + 1) % N, forks), "P" + i);
            threads[i].start();
        }
        for (Thread t : threads) t.join();
        System.out.println("All philosophers finished: no deadlock.");
    }
}
```

**Walkthrough**
1. Each fork is a `ReentrantLock`. Philosopher `i` uses forks `i` and `(i+1) % N`.
2. The constructor **sorts the two forks by index**. Philosophers 0 to 3 pick `left` then `right`; **philosopher 4** (forks 4 and 0) picks **fork 0 first**, then 4. That single reversal **breaks the cycle**: it is impossible for every philosopher to hold one fork while waiting for the next, because the philosopher holding the highest-numbered fork must have already held a lower one.
3. Nested `try/finally` guarantees unlocking in reverse order even on exceptions.
4. `join()` proves termination; with the naive left-then-right order this program would **hang** with some probability.

**Variant 1: avoid hold-and-wait with `tryLock` and back-off**

```java
// inside Philosopher.run(), replacing the nested lock() calls
boolean ate = false;
while (!ate) {
    if (first.tryLock()) {
        try {
            if (second.tryLock()) {
                try { eat(meal); ate = true; } finally { second.unlock(); }
            }
        } finally { first.unlock(); }          // gives up the first fork if second is busy
    }
    if (!ate) Thread.sleep((long) (Math.random() * 10));   // randomized back-off: avoids LIVELOCK
}
```

**Variant 2: limit concurrency to N-1**

```java
static final Semaphore seats = new Semaphore(4);   // N-1 for N = 5
// ... seats.acquire(); lock left; lock right; eat; unlock both; seats.release();
```

> [!tip] Real-World Scenario: the same bug in a bank transfer
> `transfer(from, to)` locks `from` then `to`. Threads running `transfer(A,B)` and `transfer(B,A)` concurrently can each lock one account and wait for the other: **dining philosophers with two forks**. The fix is the resource hierarchy: **always lock accounts in a global order (e.g., by account ID)**. Databases face this with row locks (deadlock detection and victim rollback, Chapter 5). We expand this in the next chapter.

---

### 4.5.4 Thread Pools: Producer-Consumer in Production

**Problem.** Creating a thread per task is expensive: a platform thread costs a **kernel task, a ~1 MB stack reservation and a `clone` syscall** (tens to hundreds of microseconds; Chapter 2), and **unbounded threads** cause memory exhaustion (`unable to create native thread`) and **context-switch thrash** (Chapter 2). A **[[Thread Pool|thread pool]]** keeps a **fixed set of long-lived worker threads** that **pull tasks from a queue**: it is exactly the **bounded-buffer Producer-Consumer** pattern of 4.5.1, with *application code as producers* and *workers as consumers*. It gives **thread reuse, bounded resource use, and back-pressure**.

```mermaid
flowchart LR
    P1["Producer threads<br/>(request handlers, schedulers)"] -- "execute(task)" --> Q["BOUNDED task queue<br/>(BlockingQueue)"]
    Q --> W1["Worker 1 (OS thread)"]
    Q --> W2["Worker 2 (OS thread)"]
    Q --> W3["Worker N (OS thread)"]
    W1 --> R["Run task, then loop to take the next"]
    Q -. "queue full and max threads reached" .-> REJ["REJECTION POLICY<br/>(throw, caller runs, discard)"]
```

#### How `ThreadPoolExecutor` Decides (the Order Surprises People)

```mermaid
flowchart TD
    S["execute(task)"] --> A{"running workers < corePoolSize?"}
    A -- "Yes" --> N1["Start a NEW worker thread that runs this task immediately"]
    A -- "No" --> B{"queue.offer(task) succeeds?"}
    B -- "Yes" --> Q["Task waits in the queue"]
    B -- "No: queue is full" --> C{"running workers < maximumPoolSize?"}
    C -- "Yes" --> N2["Start a NEW worker (above core size)"]
    C -- "No" --> R["REJECT: RejectedExecutionHandler<br/>Abort, CallerRuns, Discard, DiscardOldest"]
```

**Dry run.** `core = 2`, `max = 4`, queue capacity `2`, and every task runs for a long time. Submit tasks 1 to 7:

| Task | Decision | Workers | Queue |
|------|----------|---------|-------|
| 1 | workers < core, so start a new worker | 1 | empty |
| 2 | workers < core, so start a new worker | 2 | empty |
| 3 | workers = core, so enqueue | 2 | [3] |
| 4 | enqueue | 2 | [3, 4] |
| 5 | **queue full**, workers < max, so start a new worker | 3 | [3, 4] |
| 6 | queue full, workers < max, so start a new worker | 4 | [3, 4] |
| 7 | queue full **and** workers = max, so **reject** | 4 | [3, 4] |

Note the **out-of-order effect**: tasks 5 and 6 **start before** the older queued tasks 3 and 4, because threads beyond the core size are only created when the queue is *full*. And with an **unbounded queue**, the queue never fills, so **`maximumPoolSize` is never used**.

#### A Simple Thread Pool in Java (What Interviewers Ask You to Write)

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.RejectedExecutionException;

public class SimpleThreadPool {
    private static final Runnable POISON = () -> { };         // shutdown sentinel

    private final BlockingQueue<Runnable> queue;
    private final Thread[] workers;
    private boolean shutdown = false;                         // guarded by 'this'

    public SimpleThreadPool(int nThreads, int queueCapacity) {
        this.queue = new ArrayBlockingQueue<>(queueCapacity); // BOUNDED: back-pressure
        this.workers = new Thread[nThreads];
        for (int i = 0; i < nThreads; i++) {
            workers[i] = new Thread(this::workerLoop, "pool-worker-" + i);
            workers[i].start();                               // each worker = 1 OS thread (1:1)
        }
    }

    /** Producer side: never blocks; rejects when saturated. */
    public synchronized void execute(Runnable task) {
        if (shutdown) throw new RejectedExecutionException("pool is shut down");
        if (!queue.offer(task)) throw new RejectedExecutionException("queue full");
    }

    /** Consumer side: each worker loops forever taking tasks. */
    private void workerLoop() {
        try {
            while (true) {
                Runnable task = queue.take();                 // blocks (futex wait) while empty
                if (task == POISON) return;                   // graceful exit
                try {
                    task.run();
                } catch (Throwable t) {                       // a bad task must NOT kill the worker
                    System.err.println(Thread.currentThread().getName() + " task failed: " + t);
                }
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();               // shutdownNow(): exit promptly
        }
    }

    /** Graceful: stop accepting, finish everything already queued, then stop. */
    public synchronized void shutdown() throws InterruptedException {
        if (shutdown) return;
        shutdown = true;
        for (int i = 0; i < workers.length; i++) {
            queue.put(POISON);                                // one pill per worker, behind pending tasks
        }
    }

    /** Abrupt: drop queued tasks and interrupt workers. */
    public void shutdownNow() {
        synchronized (this) { shutdown = true; }
        queue.clear();
        for (Thread w : workers) w.interrupt();
    }

    public void awaitTermination() throws InterruptedException {
        for (Thread w : workers) w.join();
    }

    public static void main(String[] args) throws Exception {
        SimpleThreadPool pool = new SimpleThreadPool(3, 10);
        for (int i = 1; i <= 8; i++) {
            final int id = i;
            pool.execute(() ->
                System.out.println(Thread.currentThread().getName() + " ran task " + id));
        }
        pool.shutdown();                                      // queued tasks finish first
        pool.awaitTermination();
    }
}
```

**Walkthrough**
1. **Fixed workers started once**: the constructor creates `nThreads` OS threads that live for the pool's lifetime, so per-task thread creation cost disappears.
2. **`queue` is an `ArrayBlockingQueue` (bounded)**: it is the shared buffer. `execute` uses the **non-blocking `offer`**, so when the queue is full the caller gets an immediate `RejectedExecutionException`: an explicit **back-pressure policy** (alternatives: block the caller with `put`, or run the task in the caller thread).
3. **Workers `take()`** from the queue, blocking when it is empty: a blocked worker is parked in the kernel (**futex wait**) and uses no CPU (Chapter 4.4.1).
4. **`try/catch Throwable` around `task.run()`**: without it, one task's exception would terminate the worker thread and the pool would silently **shrink**.
5. **Graceful shutdown with poison pills**: `shutdown()` flips the flag and enqueues **one `POISON` per worker behind all pending tasks** (FIFO order), so every queued task runs before workers exit. Making `execute` and `shutdown` **`synchronized`** closes a race: no task can be enqueued *behind* a poison pill and then never run.
6. **`shutdownNow()`** clears the queue and **interrupts** workers; a worker blocked in `take()` throws `InterruptedException` and exits. Tasks must cooperate with interruption for this to work on long-running work.
7. **Complexity:** `execute` is O(1); the design is a direct application of the bounded buffer from 4.5.1.

#### The Production Version: `ThreadPoolExecutor`

```java
import java.util.concurrent.*;

ThreadPoolExecutor pool = new ThreadPoolExecutor(
        4, 8,                                              // core and max threads
        60, TimeUnit.SECONDS,                              // idle timeout for threads above core
        new ArrayBlockingQueue<>(200),                     // BOUNDED queue (never unbounded)
        Thread.ofPlatform().name("order-worker-", 0).factory(),   // named threads help debugging
        new ThreadPoolExecutor.CallerRunsPolicy());        // back-pressure: caller runs the task

// Graceful shutdown: the same SIGTERM, grace period, SIGKILL pattern as an OS shutdown (Chapter 1)
pool.shutdown();                                           // stop accepting, drain the queue
try {
    if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {    // grace period
        pool.shutdownNow();                                // interrupt (the 'kill' step)
        if (!pool.awaitTermination(10, TimeUnit.SECONDS)) {
            System.err.println("pool did not terminate");
        }
    }
} catch (InterruptedException e) {
    pool.shutdownNow();
    Thread.currentThread().interrupt();
}
```

| Rejection policy | Behavior | Use when |
|------------------|----------|----------|
| `AbortPolicy` (default) | Throws `RejectedExecutionException` | You want failures to be loud; the caller can retry or return `503` |
| **`CallerRunsPolicy`** | The **submitting thread runs the task itself** | You want natural **back-pressure**: producers slow down automatically |
| `DiscardPolicy` | Silently drops the task | Best-effort work (metrics) where loss is acceptable |
| `DiscardOldestPolicy` | Drops the oldest queued task, then retries | Only the latest data matters |

**Sizing.**

| Workload | Rule of thumb | Why |
|----------|---------------|-----|
| **CPU-bound** | about `cores` (or `cores + 1`) | More threads only add context switches and cache misses (Chapter 2) |
| **I/O-bound (blocking)** | `cores x (1 + wait time / compute time)` | While threads wait, others can use the CPU. Example: 8 cores, 90 ms wait, 10 ms compute gives `8 x (1 + 9) = 80` threads |
| **From load** | **Little's Law**: `threads = throughput x latency` | 500 req/s at 200 ms each means about 100 requests in flight |
| **Very high concurrency, mostly waiting** | **Virtual threads** (`Executors.newVirtualThreadPerTaskExecutor()`) | Cheap blocking: don't pool them; limit concurrency with a `Semaphore` instead (Chapter 2) |

> [!warning] Common Trap: the `Executors` factory methods
> - **`newFixedThreadPool(n)`** uses an **unbounded** `LinkedBlockingQueue`: under overload tasks pile up until **`OutOfMemoryError`**.
> - **`newCachedThreadPool()`** has an **unbounded number of threads** (`SynchronousQueue` hand-off): a traffic spike creates thousands of threads (**thread explosion**).
> - **`submit()` swallows exceptions** inside the returned `Future`: a failing task looks like it "did nothing" unless you call `get()` or wrap it. Use `execute()` or handle the future.
> - **Pool starvation deadlock** (Case 6 below): tasks that block waiting for other tasks *in the same pool*.
> - **`ThreadLocal` leaks** when long-lived workers keep per-request data. Always `remove()`.
> - Use **separate pools per dependency (bulkheads)** so a slow downstream service can't consume every thread.
> - Monitor **queue size, active threads, completed and rejected counts** (`ThreadPoolExecutor` getters, Micrometer).

> [!info] Under the Hood: `ForkJoinPool` and work stealing
> `ForkJoinPool` (used by parallel streams and virtual-thread carriers) gives each worker its **own deque**; a worker pushes and pops its own tasks from one end (cache-friendly, no contention) and **idle workers steal from the opposite end** of busy workers' deques. This **reduces contention** versus one shared queue and lets a worker that waits for a subtask **help execute other tasks** instead of blocking: which is why it avoids the nested-task starvation deadlock of fixed pools.


---

## 4.6 Industry Problem Lab

### Case 1: "Inventory oversold during a flash sale" (check-then-act)
```java
if (stock > 0) {        // thread A and B both see stock = 1
    stock--;            // both decrement, so stock = -1: oversold
}
```
- **In-process fix:** `synchronized`/`AtomicInteger` with CAS loop. **But** this fails the moment you have **more than one server**: an OS/JVM lock doesn't span machines.
- **Database fix:** make the check and update **one atomic statement**: `UPDATE inventory SET qty = qty - 1 WHERE sku = ? AND qty > 0` (check `rows affected`); or **optimistic locking** (`version` column; retry on conflict, i.e., application-level CAS); or `SELECT ... FOR UPDATE` (pessimistic row lock).
- **Distributed fix:** Redis atomic `DECR` / Lua script, or a **distributed lock** with a **fencing token** (a lock with a lease can expire while the holder is paused by GC, so the storage must reject stale tokens). *Concurrency at one level (threads) becomes consistency at the next (distributed systems): this links directly to your HLD vault.*

### Case 2: Broken double-checked locking (singleton)
```java
public class Config {
    private static volatile Config instance;          // volatile is ESSENTIAL
    private Config() { /* expensive init */ }

    public static Config get() {
        if (instance == null) {                       // 1st check: no lock (fast path)
            synchronized (Config.class) {
                if (instance == null) {               // 2nd check: under lock
                    instance = new Config();
                }
            }
        }
        return instance;
    }
}
```
`instance = new Config()` is **allocate memory, run constructor, assign reference**. Without `volatile`, the CPU/JIT may **reorder the assignment before the constructor finishes**, so another thread sees a non-null but **half-constructed** object. `volatile` forbids that reordering. Simpler alternatives: the **initialization-on-demand holder idiom** (static nested class, JVM guarantees lazy thread-safe init) or an **`enum` singleton**.

### Case 3: "The loop never ends": a visibility bug
```java
static boolean stop = false;                 // BUG: not volatile
// Thread A:  while (!stop) { doWork(); }    // JIT hoists the read of 'stop' out of the loop
// Thread B:  stop = true;                   // A may never see it
```
Fix: `volatile boolean stop` (or use `Thread.interrupt()`, which is the idiomatic cancellation mechanism).

### Case 4: Concurrent `HashMap` corruption
Java 7's `HashMap` could form a **cycle in a bucket chain during concurrent resize**, producing a thread stuck at **100% CPU** in `get()`; Java 8+ loses or overwrites entries instead. **Fix:** `ConcurrentHashMap` (CAS on empty bins, **fine-grained `synchronized` per bin** in Java 8+, lock-free reads), and use its **atomic** methods: `computeIfAbsent`, `merge`, `putIfAbsent`. Never do `if (!map.containsKey(k)) map.put(k, v)` even on a concurrent map.

### Case 5: Diagnosing lock contention in production
| Symptom | Tool | What you see |
|---------|------|--------------|
| Throughput stops scaling with threads, CPU low | `jstack`/`jcmd Thread.print` (take 3 dumps 5 s apart) | Many threads `BLOCKED` on the same monitor (`waiting to lock <0x...>`) |
| High `sy` CPU, `cs` high | `perf top`, `strace -c -f -e futex` | **futex storm** |
| Which lock? | **async-profiler** (`-e lock`), JFR "Java Monitor Blocked" events | Lock owner and contended call sites |
| Which core/cache line? | `perf c2c` | False sharing / hot cache lines |

**Fix menu (in order):** shrink critical sections (never do I/O under a lock), **reduce sharing** (thread confinement, per-thread state, immutability), **stripe** (`ConcurrentHashMap`, `LongAdder`), use **read-write locks/StampedLock** for read-mostly state, **copy-on-write** snapshots, then lock-free structures. *Measure first.*

### Case 6: "Thread pool deadlock"
A fixed pool of 4 threads runs tasks that **submit subtasks to the same pool and wait for them**. If 4 parent tasks occupy all threads, the subtasks sit in the queue forever. This is **resource deadlock without a lock**. Fix: separate pools, use `CompletableFuture` async composition, or `ForkJoinPool` (which lets waiting threads execute other tasks: work-stealing/helping).

---

## 4.7 FAANG Interview POV

### Q1. "What is a race condition? Why is `count++` not thread-safe, and how many ways can you fix it?" (Conceptual + code)
**Ideal answer.** A race condition is when correctness depends on thread interleaving over shared mutable state. `count++` compiles to **load, add, store**, so two threads can both read the same value and one increment is lost. Fixes: **(1)** mutual exclusion with `synchronized`/`ReentrantLock`; **(2)** lock-free **`AtomicInteger`** (hardware CAS/`LOCK XADD`); **(3)** **`LongAdder`** for high contention; **(4)** avoid sharing entirely: **thread confinement**, per-thread counters merged later, or immutability. And note `volatile` alone is **not** enough (visibility without atomicity).

### Q2. "Mutex vs semaphore vs spinlock vs monitor: when do you use each?" (Comparison)
**Ideal answer.** **Spinlock**: busy-waits; only for tiny critical sections on multi-core or inside the kernel (hold time shorter than a context switch). **Mutex**: sleeping lock with **ownership**: the default for protecting shared data; on Linux a `futex` with a user-space fast path. **Semaphore**: a counter: a **counting semaphore** limits access to N resources (connection pool, rate limit), a **binary semaphore** can *signal* between threads (no ownership). **Monitor**: language-level encapsulation of data + mutual exclusion + **condition variables** (Java's `synchronized` + `wait/notify`); safer than raw semaphores because acquire/release is structured.

### Q3. "How does `synchronized` work under the hood? How is it different from `ReentrantLock`?" (Under the hood)
**Ideal answer.** Every object has a header (mark word) that encodes lock state. **Uncontended**: acquired with a **CAS on the header** (thin lock), no syscall. **Contended**: it **inflates** to an `ObjectMonitor` with an owner, recursion count, **entry set** and **wait set**; the JVM spins briefly, then **parks** the thread via the OS (futex), moving it to Java's `BLOCKED` state. It's **reentrant**, gives mutual exclusion plus a **happens-before** edge (visibility). `ReentrantLock` is a library lock built on **AQS** (AbstractQueuedSynchronizer: a CAS-managed state int plus a CLH wait queue and `LockSupport.park/unpark`); it adds **`tryLock`, timeouts, interruptible acquisition, fairness, and multiple `Condition`s**, at the cost of manual `unlock()` in `finally`.

### Q4. "`wait()` vs `sleep()`? Why `while` around `wait()`? `notify` vs `notifyAll`?" (Trap)
**Ideal answer.** `sleep(ms)` pauses the thread **but keeps any monitors it holds**; `wait()` **must hold the monitor**, **releases it** while waiting, and requires `notify` to wake. Use `while` because of **Mesa semantics**: a notified thread must re-acquire the lock, the condition may already be false again (another thread consumed the item), and **spurious wakeups** are allowed. `notify()` wakes one arbitrary waiter, which is only safe when all waiters wait for the **same condition** and any one can proceed; otherwise (producers and consumers sharing a wait set) use `notifyAll()` or separate `Condition`s.

### Q5. "Implement a thread-safe bounded blocking queue / solve Producer-Consumer." (Coding)
**Ideal answer.** Write the **monitor version** (Section 4.5.1-A): a circular array, `synchronized` `put/take`, `while` guards with `wait()`, `notifyAll()` after each state change. Mention the **`ReentrantLock` + two `Condition`s** upgrade (avoid waking the wrong side), **`BlockingQueue`** in production, **back-pressure** by bounded capacity, **poison-pill shutdown**, and the **semaphore version** with the `empty -> mutex` acquisition-order rule. Discuss fairness and interruption handling (propagate `InterruptedException`, restore the interrupt flag).

### Q6. "Explain Dining Philosophers and how you'd prevent deadlock." and "What is CAS and the ABA problem?" (Classic + hardware)
**Ideal answer (Dining).** Five philosophers, five forks, each needs two: if all pick up the left fork, **circular wait** deadlocks. Solutions: **global lock ordering** (break circular wait), **at most N-1 diners** (semaphore), **`tryLock` with randomized back-off** (break hold-and-wait; watch for livelock), or an **arbitrator**; the same principle prevents bank-transfer deadlocks.
**Ideal answer (CAS).** CAS atomically compares memory with an expected value and swaps if equal (`LOCK CMPXCHG` / LL-SC), enabling **optimistic lock-free retry loops** (`AtomicInteger`, `ConcurrentHashMap`, `ConcurrentLinkedQueue`). **ABA:** the value changes A to B to A, so CAS can't detect the intermediate change; fix with **version stamps** (`AtomicStampedReference`). Lock-free ≠ wait-free: under contention CAS loops can retry repeatedly.

### Q7. "How would you design a read-heavy cache with occasional updates?" (Scenario)
**Ideal answer.** Start with **`ConcurrentHashMap`** (lock-striped/CAS). If compound invariants require a lock, use **`ReentrantReadWriteLock`** (reader-preference starvation risk: consider fair mode) or **`StampedLock` optimistic reads**. For rarely changing data, **copy-on-write**: build a new immutable snapshot and publish it via a `volatile`/`AtomicReference` swap; readers take no locks. Mention cache stampede protection (`computeIfAbsent`, single-flight) and that in a multi-node deployment the real problem becomes **distributed invalidation and consistency**.

### Q8. "How does a thread pool work? How does `ThreadPoolExecutor` decide between queueing and creating threads, and how would you size and shut one down?" (Coding and design)
**Ideal answer.** A thread pool is a **bounded Producer-Consumer**: producers `execute` tasks into a **blocking queue**, a fixed set of **long-lived worker threads** `take()` and run them, so we **reuse expensive OS threads** and **bound resource use**. `ThreadPoolExecutor` order: **(1)** if workers < `corePoolSize` start a new worker; **(2)** else try to **enqueue**; **(3)** if the queue is full and workers < `maximumPoolSize` start another worker; **(4)** else **reject** (Abort, CallerRuns for back-pressure, Discard). So threads beyond core appear **only when the queue is full**, and an **unbounded queue means `max` is never reached** (the `newFixedThreadPool` OOM trap; `newCachedThreadPool` has the opposite trap of unbounded threads). **Sizing:** CPU-bound is about `cores`; I/O-bound is `cores x (1 + wait/compute)`; cross-check with **Little's Law**; for massive blocking concurrency prefer **virtual threads**. **Shutdown:** `shutdown()` (drain), `awaitTermination(grace)`, then `shutdownNow()` (interrupt), the same pattern as an OS `SIGTERM` then `SIGKILL`. Mention **separate pools per dependency**, **named threads**, **metrics**, catching exceptions in tasks, and that **nested tasks in the same fixed pool can deadlock**. *(Then write the `SimpleThreadPool` from 4.5.4: bounded queue, worker loop, poison-pill shutdown.)*


### Bonus Rapid-Fire

| Question | One-line answer |
|----------|-----------------|
| Three requirements for the critical-section problem? | Mutual exclusion, progress, bounded waiting. |
| Does `volatile` make `i++` atomic? | No: visibility and ordering only. |
| What does `Thread.onSpinWait()` do? | Emits a CPU `PAUSE` hint inside spin loops. |
| Fair vs non-fair lock? | Fair = FIFO hand-off, no starvation, lower throughput; non-fair allows barging for speed. |
| What is a deadlock-free way to take two locks? | Always acquire in a consistent global order, or `tryLock` with back-off. |
| Is `synchronized` reentrant? | Yes (the owner can re-enter; recursion counted). |
| Why does `wait()` need a loop? | Mesa semantics, spurious wakeups, state can change before you run. |
| What is lock-free vs wait-free? | Lock-free: *some* thread always progresses; wait-free: *every* thread progresses in bounded steps. |
| When is `LongAdder` better than `AtomicLong`? | Write-heavy contention on one counter; reads of the exact value are rare. |
| What happens to a thread blocked on `synchronized` at the OS level? | It's parked in the kernel (futex wait), uses no CPU, and the Java state is BLOCKED. |
| Can you upgrade a read lock to a write lock in `ReentrantReadWriteLock`? | No (deadlock); you can downgrade write to read. |
| How does `ConcurrentHashMap` stay fast? | CAS for empty bins, per-bin `synchronized`, lock-free reads via volatile, cooperative resizing. |

---

## 4.8 Chapter 4 Cheat Sheet

> [!summary] Key Takeaways
> 1. **Races** come from **non-atomic read-modify-write** on shared data; also watch **visibility** and **ordering** (the JMM, `volatile`, happens-before).
> 2. A correct critical-section protocol needs **mutual exclusion + progress + bounded waiting**.
> 3. **Hardware atomics** (TAS, CAS, `LOCK XADD`, LL/SC) are the foundation of every lock and lock-free structure. Beware **ABA** and cache-line contention.
> 4. **Spinlock** = busy-wait (short CS). **Mutex** = sleeping lock with ownership (futex: user-space fast path). **Semaphore** = counter (resources/signaling). **Monitor** = lock + condition variables (Java `synchronized`/`wait`/`notify`).
> 5. **Always** `while` around `wait`, **always** unlock in `finally`, **never** hold a lock while doing I/O, **prefer** higher-level utilities (`BlockingQueue`, `ConcurrentHashMap`, `ExecutorService`).
> 6. **Producer-Consumer:** bounded buffer, `empty/full/mutex` semaphores (resource semaphore first) or monitor or `BlockingQueue`. **Readers-Writers:** shared read / exclusive write (`ReentrantReadWriteLock`), mind starvation. **Dining Philosophers:** break circular wait via **lock ordering**, limit to N-1, or `tryLock` + back-off.
> 7. **Thread pools** = bounded Producer-Consumer with reusable worker threads. `ThreadPoolExecutor`: below core start a thread, else queue, else grow to max, else reject. Bound the queue, name threads, catch task exceptions, size by workload (CPU-bound about cores; I/O-bound `cores x (1 + wait/compute)`), shut down with `shutdown`, `awaitTermination`, `shutdownNow`.

```mermaid
flowchart TD
    Q{"Shared mutable state?"} -->|"Avoid it"| A["Immutability, thread confinement,<br/>message passing"]
    Q -->|"Single counter"| B["AtomicInteger / LongAdder"]
    Q -->|"Compound invariant"| C["synchronized / ReentrantLock"]
    Q -->|"Read-mostly"| D["ReadWriteLock / StampedLock / copy-on-write"]
    Q -->|"Hand-off between threads"| E["BlockingQueue / Semaphore / Condition"]
    Q -->|"Limit concurrency to N"| F["Semaphore(N)"]
```

### Flashcards

What makes count++ unsafe?::It is load, add, store; interleaving threads can overwrite each other's update.
Three requirements of the critical-section problem?::Mutual exclusion, progress, bounded waiting.
Does volatile give atomicity?::No, it gives visibility and ordering only.
What does CAS do?::Atomically sets a location to a new value only if it still holds the expected value; returns success.
What is the ABA problem?::Value changes A to B to A so CAS wrongly succeeds; fix with version stamps (AtomicStampedReference).
Why is TTAS better than TAS?::It spins on a read (cache-local) and only attempts the atomic write when the lock looks free, reducing cache-coherence traffic.
Mutex vs binary semaphore?::Mutex has ownership (only the locker unlocks); semaphores have no owner and suit signaling.
Why while instead of if around wait()?::Mesa semantics and spurious wakeups: the condition must be re-checked after waking.
How does Java synchronized escalate?::Thin lock via CAS on the object header, inflated to ObjectMonitor under contention, with spinning then parking.
Producer-consumer semaphores?::empty (free slots), full (filled slots), mutex (buffer access); acquire the counting semaphore before the mutex.
Readers-writers starvation?::Reader preference can starve writers; writer preference can starve readers; fair locks prevent both.
Dining philosophers deadlock fix?::Global lock ordering (break circular wait), N-1 seats semaphore, tryLock with back-off, or an arbitrator.
Lock-free vs wait-free?::Lock-free guarantees system-wide progress; wait-free guarantees per-thread bounded progress.
How does ThreadPoolExecutor handle a new task?::Start a worker if below core size, else enqueue, else start a worker up to max size if the queue is full, else reject.
Why is newFixedThreadPool risky?::It uses an unbounded queue, so overload piles up tasks until OutOfMemoryError (and max threads is never used).
Why is newCachedThreadPool risky?::It can create an unbounded number of threads during a traffic spike.
I/O-bound thread pool size formula?::cores x (1 + wait time / compute time); cross-check with Little's Law.
Why wrap task.run() in try/catch in a pool worker?::An uncaught exception would kill the worker thread and silently shrink the pool.
Graceful executor shutdown sequence?::shutdown(), awaitTermination(grace), then shutdownNow() and a second awaitTermination.

### Self-Check
- [ ] I can show the `count++` interleaving and name atomicity/visibility/ordering.
- [ ] I can state the 3 critical-section requirements and which primitive violates which.
- [ ] I can write a CAS retry loop and a TTAS spinlock and explain ABA.
- [ ] I can write the wait/notifyAll bounded buffer without bugs from memory.
- [ ] I can explain futex, thin vs inflated Java locks, and `synchronized` vs `ReentrantLock`.
- [ ] I can write the Dining Philosophers fix and the Readers-Writers lock.
- [ ] I can implement a simple thread pool and configure `ThreadPoolExecutor` safely (bounded queue, rejection policy, graceful shutdown).

### Forward Links
- Taking multiple locks creates **circular wait**: [[Deadlock]], Banker's algorithm and detection in Chapter 5.
- Lock contention shows up as context switches and run-queue pressure: Chapter 2-3 tools apply.
- `futex`, `epoll` and blocking I/O reappear in Chapter 8 for scalable servers.
- Distributed locks, fencing tokens and idempotency continue in your HLD vault.


---
---

# Chapter 5 - Deadlocks
### How systems freeze, how to prove it, and how to design so it can't happen

**Chapter goals.** Define deadlock precisely and separate it from livelock and starvation; state and apply the four Coffman conditions; read Resource Allocation Graphs (including the "cycle but no deadlock" case); explain prevention, avoidance (Banker's algorithm with a full dry run), detection and recovery; justify why Linux/Windows mostly ignore deadlocks (the Ostrich algorithm); and reproduce, detect and fix real deadlocks in Java.

```mermaid
flowchart LR
    A["5.1 Deadlock vs<br/>Livelock vs Starvation"] --> B["5.2 Coffman<br/>conditions"]
    B --> C["5.3 Resource<br/>Allocation Graphs"]
    C --> D["5.4 Handling:<br/>Prevent, Avoid, Detect,<br/>Recover, Ignore"]
    D --> E["5.5 Java: reproduce,<br/>detect, fix"]
    E --> F["5.6 Industry lab"]
    F --> G["5.7 Interview POV"]
```

---

## 5.1 What Is a Deadlock?

### 5.1.1 Definition and Intuition

A **[[Deadlock]]** is a state in which **a set of processes/threads is permanently blocked**, each waiting for a resource that is **held by another member of the same set**. Nobody can proceed, nobody will release, and *nothing outside the set will change that*.

> **Traffic analogy:** four cars arrive at a four-way intersection simultaneously, each blocking the path of the car to its right. Each waits for the next to move. Without outside intervention (a police officer = the OS) nobody ever moves.

**Resource usage protocol** (what the OS/thread does with any resource): **request** (block if unavailable) then **use** then **release**. Deadlock lives in the gap between *request* and *use*. Resources can be **physical** (printers, disks), **logical** (locks, semaphores, file records, DB rows, connection-pool slots, thread-pool threads), **reusable** (locks, memory, CPUs) or **consumable** (messages, signals, interrupts). Deadlocks involving **consumable** resources (e.g., two processes each waiting to *receive* a message from the other) are equally real.

### 5.1.2 Deadlock vs. Livelock vs. Starvation

| | **[[Deadlock]]** | **[[Livelock]]** | **[[Starvation]]** |
|---|------------------|------------------|--------------------|
| Threads' state | **Blocked** (waiting), consuming no CPU | **Running**, but making **no useful progress** | One or more are **ready** but never get the resource/CPU |
| CPU usage | ~0% for those threads | **High** (busy, retrying) | Normal; others progress |
| Cause | Circular wait on held resources | Threads keep **reacting to each other** and backing off in lock-step | Unfair scheduling/priority or lock policy |
| Everyone stuck? | **Yes**, the whole group | Yes, the group (but spinning) | **No**, only the unlucky one |
| Analogy | Two people frozen at a door, each insisting the other goes first | Two people in a corridor both step aside the same way, repeatedly | A person never called at a busy counter because VIPs keep cutting in |
| Resolution | Break the cycle (kill, rollback, preempt) | Add **randomized back-off** or a tie-breaker | **Aging**, fair locks, bounded waiting |
| How it shows in Java | `BLOCKED`/`WAITING` threads in a thread dump; `findDeadlockedThreads()` reports it | `RUNNABLE` threads at high CPU, logs full of retries | `ReentrantLock` non-fair barging; low-priority task never runs |

> [!warning] Common Trap
> **A thread dump with all threads `WAITING` is not proof of a deadlock**: they may simply be idle pool workers waiting for tasks. A real deadlock needs a **cycle**: A waits for something B holds, and B (directly or transitively) waits for something A holds. Also, *starvation does not require a cycle*, so it is a fairness problem, not a deadlock.

---

## 5.2 The Four Necessary Conditions (Coffman Conditions)

A deadlock can occur **only if all four hold simultaneously** (Coffman, 1971). Break **any one** and deadlock becomes impossible.

| # | Condition | Meaning | Example |
|---|-----------|---------|---------|
| 1 | **Mutual Exclusion** | At least one resource is **non-sharable**: only one thread can hold it at a time | A `synchronized` monitor, a write lock, a printer |
| 2 | **Hold and Wait** | A thread **holds** at least one resource **while waiting** to acquire more | Thread holds lock A and requests lock B |
| 3 | **No Preemption** | A resource can be released **only voluntarily** by its holder; it cannot be forcibly taken | A lock can't be revoked mid-critical-section |
| 4 | **Circular Wait** | There is a cycle `P0 -> P1 -> ... -> Pn -> P0` where each waits for a resource held by the next | T1 waits for T2's lock, T2 waits for T1's lock |

```mermaid
flowchart TD
    C1["1. Mutual Exclusion<br/>resource can't be shared"] --> D
    C2["2. Hold and Wait<br/>hold some, request more"] --> D
    C3["3. No Preemption<br/>can't be taken away"] --> D
    C4["4. Circular Wait<br/>cycle of waiting"] --> D
    D{"ALL FOUR at the same time?"}
    D -- "Yes" --> DL["DEADLOCK possible / present"]
    D -- "Break any ONE" --> OK["Deadlock impossible"]
```

> [!warning] Common Trap
> The conditions are **necessary, not sufficient** in general: all four holding means deadlock is *possible*, not certain (multi-instance resources, see 5.3). **Circular wait** is the one that is *sufficient* when every resource type has a **single instance**. And circular wait *implies* hold-and-wait (each member holds something while requesting), so the conditions are not fully independent, but they are the standard framework for designing prevention.

---

## 5.3 Resource Allocation Graphs (RAG)

### 5.3.1 Notation

A **Resource Allocation Graph** is a directed graph with:
- **Process nodes** (circles) and **Resource nodes** (rectangles; dots inside = number of **instances**).
- **Request edge** `P -> R` (dashed here): P is waiting for an instance of R.
- **Assignment edge** `R -> P` (solid): an instance of R is allocated to P.

**Reading rule:**
- **No cycle** means **no deadlock**.
- **Cycle + every resource has a single instance** means **deadlock** (definitely).
- **Cycle + some resources have multiple instances** means deadlock is **possible** (check further).

### 5.3.2 Example A: A Real Deadlock (single instances)

T1 holds R1 and requests R2; T2 holds R2 and requests R1.

```mermaid
flowchart LR
    R1["R1<br/>(1 instance)"] -->|"assigned to"| P1(("P1"))
    P1 -.->|"requests"| R2["R2<br/>(1 instance)"]
    R2 -->|"assigned to"| P2(("P2"))
    P2 -.->|"requests"| R1
```

The cycle `P1 -> R2 -> P2 -> R1 -> P1` with single-instance resources is a **deadlock**.

### 5.3.3 Example B: Cycle but NO Deadlock (multi-instance)

R1 has **2 instances** (held by P2 and P3). R2 has 1 instance (held by P1). P1 requests R1; P2 requests R2. P3 is *not waiting for anything*.

```mermaid
flowchart LR
    R1["R1 (2 instances)<br/>one held by P2, one by P3"]
    R2["R2 (1 instance)"]
    R1 -->|"instance 1"| P2(("P2"))
    R1 -->|"instance 2"| P3(("P3"))
    R2 -->|"assigned"| P1(("P1"))
    P1 -.->|"requests"| R1
    P2 -.->|"requests"| R2
```

There *is* a cycle (`P1 -> R1 -> P2 -> R2 -> P1`), **but** P3 isn't blocked: when P3 finishes it releases its instance of R1, which can be granted to P1; P1 then finishes and releases R2 to P2. **No deadlock.** (This is why multi-instance systems need the matrix algorithms in 5.4.)

### 5.3.4 Wait-For Graph (Detection for Single-Instance Resources)

Collapse resource nodes: edge `Pi -> Pj` means "Pi waits for a resource held by Pj". **A cycle in the wait-for graph = deadlock.** Detection is a **cycle search (DFS) in O(V + E)**.

```mermaid
flowchart LR
    T1(("T1")) -->|"waits for"| T2(("T2"))
    T2 -->|"waits for"| T3(("T3"))
    T3 -->|"waits for"| T1
    T4(("T4")) -->|"waits for"| T1
```

T1, T2, T3 are **deadlocked**; T4 is blocked behind them (**victim of the deadlock**, but not part of the cycle).

> [!tip] Real-World Scenario: this is literally how MySQL/Postgres find deadlocks
> InnoDB maintains a **wait-for graph of transactions waiting on row locks**; when it finds a cycle it picks a **victim** (typically the transaction that has done the *least work*, i.e., the smallest undo log) and **rolls it back**, returning error 1213 (`Deadlock found when trying to get lock; try restarting transaction`). PostgreSQL waits `deadlock_timeout` (default 1 s) before running cycle detection, since most waits are not deadlocks and the check is costly. Applications must **catch the error and retry the transaction**.

---

## 5.4 Handling Deadlocks

```mermaid
flowchart TD
    DL{"How do we deal with deadlock?"}
    DL --> P["1. PREVENTION<br/>Design so at least one<br/>Coffman condition can never hold"]
    DL --> A["2. AVOIDANCE<br/>Grant a request only if the<br/>system stays in a SAFE state<br/>(Banker's algorithm)"]
    DL --> D["3. DETECTION + RECOVERY<br/>Allow deadlock, find it,<br/>then break it"]
    DL --> O["4. IGNORE (Ostrich)<br/>Assume it is rare; reboot or<br/>kill if it happens"]
```

| Strategy | Overhead | Resource utilization | Needs advance knowledge? | Used in |
|----------|----------|----------------------|--------------------------|---------|
| Prevention | Low (design-time) | May reduce | No | **Lock ordering in application code and kernels** |
| Avoidance | **High** (runs on every request) | Reduced (conservative) | **Yes** (max needs declared up front) | Mostly textbook; some embedded/real-time systems |
| Detection and Recovery | Periodic cost | Highest | No | **Databases**, some distributed systems, JVM tooling |
| Ostrich | None | Highest | No | **Linux, Windows, most general-purpose OSes** |

### 5.4.1 Prevention: Break Each Condition

| Condition to break | Technique | Practical example | Drawbacks |
|--------------------|-----------|-------------------|-----------|
| **Mutual exclusion** | Make resources **sharable** or avoid locking | Read-only data; **immutable objects**; lock-free structures (CAS); **spooling** (printer daemon is the only owner of the printer) | Inherently exclusive resources (a mutable record, a write lock) can't be made sharable |
| **Hold and wait** | Require a thread to acquire **all resources at once** (all-or-nothing), or **release everything before requesting more** | Take one coarse lock instead of two; **atomic multi-lock acquisition** (`tryLock` all, else release all and retry) | Low utilization (resources held long before use); **starvation** if the full set is rarely available; may not know needs upfront |
| **No preemption** | Allow resources to be **taken away** | `tryLock` with timeout then **release held locks and retry**; OS preempts CPU and memory pages; DB **rolls back** a transaction (kills it, releasing locks) | Can't preempt state-sensitive resources (a mid-update critical section, a printer mid-job) without rollback support |
| **Circular wait** | Impose a **total order** on resources; require acquisition in increasing order | **Lock hierarchy**: always lock account with smaller ID first; Linux kernel documents lock ordering and **`lockdep`** validates it at runtime | Needs discipline and a well-defined order; hard across module boundaries/callbacks |

> [!quote] Interview Gold
> **Circular-wait prevention via global lock ordering is the technique actually used in practice** (kernels, application code review rules, bank transfers). Say it first, then mention the other three and why they're less practical (low utilization, starvation, inability to preempt).

**Why lock ordering works (one-line proof):** if every thread acquires locks in strictly increasing order, a cycle `T1 waits for lock held by T2 ... waits for lock held by T1` would require some thread to hold a *higher* lock while requesting a *lower* one, contradicting the rule.

### 5.4.2 Avoidance: Safe States and the Banker's Algorithm

**Idea.** The OS knows each process's **maximum** resource need in advance. Before granting a request it checks whether the system would remain in a **safe state**.

- **Safe state:** there exists an order (**safe sequence**) in which every process can run to completion using the currently available resources plus those released by earlier processes.
- **Unsafe state:** no such order exists. Unsafe does **not** mean deadlocked; it means **deadlock is possible** (if processes request their maximum).

```mermaid
flowchart LR
    subgraph ALL["All states"]
        direction LR
        subgraph UNS["Unsafe states"]
            direction TB
            DLK["Deadlocked states<br/>(subset of unsafe)"]
        end
        SAFE["SAFE states<br/>(no deadlock possible if we stay here)"]
    end
```

> **Banker analogy:** a bank (OS) with a limited cash pool (resources) gives each customer (process) a credit line (maximum claim). The banker approves a withdrawal **only if** the bank could still satisfy every customer's remaining need in *some* order, so everyone eventually finishes and repays.

#### [[Banker's Algorithm]] data structures (n processes, m resource types)

| Structure | Meaning |
|-----------|---------|
| `Available[m]` | Currently free instances of each resource |
| `Max[n][m]` | Maximum demand of each process |
| `Allocation[n][m]` | Currently allocated to each process |
| `Need[n][m]` | **`Max - Allocation`**: what each process may still request |

**Safety algorithm:**
1. `Work = Available`; `Finish[i] = false` for all `i`.
2. Find `i` with `Finish[i] == false` **and** `Need[i] <= Work`. If none, go to step 4.
3. `Work = Work + Allocation[i]`; `Finish[i] = true`; go to step 2.
4. If all `Finish[i]` are true then the state is **SAFE** (the order found is a safe sequence); otherwise **UNSAFE**.

**Resource-Request algorithm** (process `Pi` requests vector `Request[i]`):
1. If `Request[i] > Need[i]` then **error** (exceeded its declared maximum).
2. If `Request[i] > Available` then **Pi must wait** (resources not available).
3. **Pretend** to allocate: `Available -= Request`, `Allocation[i] += Request`, `Need[i] -= Request`. Run the **safety algorithm**.
4. If **safe**, grant for real. If **unsafe**, **roll back** and make Pi wait.

#### Full Dry Run (the classic 5 processes, 3 resource types A, B, C)

Total instances: **A = 10, B = 5, C = 7**.

| Process | Allocation (A B C) | Max (A B C) | **Need = Max - Alloc** |
|---------|--------------------|-------------|------------------------|
| P0 | 0 1 0 | 7 5 3 | **7 4 3** |
| P1 | 2 0 0 | 3 2 2 | **1 2 2** |
| P2 | 3 0 2 | 9 0 2 | **6 0 0** |
| P3 | 2 1 1 | 2 2 2 | **0 1 1** |
| P4 | 0 0 2 | 4 3 3 | **4 3 1** |

Allocated totals: A = 7, B = 2, C = 5, so **Available = (10-7, 5-2, 7-5) = (3, 3, 2)**.

**Step 1: Is the initial state safe?** `Work = (3,3,2)`.

| Round | Check | Decision | New Work |
|-------|-------|----------|----------|
| 1 | P0 need (7,4,3) <= (3,3,2)? No (7 > 3). **P1** need (1,2,2) <= (3,3,2)? **Yes** | Run P1, it finishes and releases (2,0,0) | (5,3,2) |
| 2 | P0 (7,4,3) <= (5,3,2)? No. P2 (6,0,0)? No (6 > 5). **P3** (0,1,1) <= (5,3,2)? **Yes** | Run P3, releases (2,1,1) | (7,4,3) |
| 3 | Scan from P0: **P0** need (7,4,3) <= (7,4,3)? **Yes** | Run P0 (any valid choice works; this follows index order), releases (0,1,0) | (7,5,3) |
| 4 | P2 (6,0,0) <= (7,5,3)? **Yes** | Run P2, releases (3,0,2) | (10,5,5) |
| 5 | P4 (4,3,1) <= (10,5,5)? **Yes** | Run P4, releases (0,0,2) | (10,5,7) |

Result: **SAFE**, with safe sequence **<P1, P3, P0, P2, P4>** (Several safe sequences exist, e.g. <P1, P3, P4, P0, P2>. Any one proves safety. Final Work equals the total resources (10,5,7), which is a nice sanity check.)

**Step 2: P1 requests (1, 0, 2).**
- `Request (1,0,2) <= Need (1,2,2)`? Yes. `Request (1,0,2) <= Available (3,3,2)`? Yes.
- **Pretend:** Available = (2,3,0); P1 Allocation = (3,0,2); P1 Need = (0,2,0).
- **Safety check** with `Work = (2,3,0)`: P1 need (0,2,0) <= work, runs, releases (3,0,2) so Work = (5,3,2); P3 (0,1,1) runs, Work = (7,4,3); P4 (4,3,1) runs, Work = (7,4,5); P0 (7,4,3) runs, Work = (7,5,5); P2 (6,0,0) runs, Work = (10,5,7).
- Safe sequence <P1, P3, P4, P0, P2> exists, so the request is **GRANTED**.

**Step 3: Now P4 requests (3, 3, 0).**
- `<= Need (4,3,1)`: yes. `<= Available (2,3,0)`? **No** (3 > 2). **P4 must wait** (not enough resources right now).

**Step 4: P0 requests (0, 2, 0)** (on the state after Step 2).
- `<= Need (7,4,3)`: yes. `<= Available (2,3,0)`: yes.
- **Pretend:** Available = (2,1,0); P0 Allocation = (0,3,0); P0 Need = (7,2,3).
- **Safety check** with `Work = (2,1,0)`: P0 (7,2,3)? No. P1 (0,2,0)? B: 2 > 1, **No**. P2 (6,0,0)? No. P3 (0,1,1)? C: 1 > 0, **No**. P4 (4,3,1)? No.
- **No process can proceed, so the state is UNSAFE: the request is DENIED** even though resources are physically available. P0 waits; the state rolls back.

> [!info] Under the Hood: complexity and why it's rarely used
> The safety check is **O(m x n²)** and runs on **every** request. Worse, it requires every process to **declare its maximum needs in advance**, which general-purpose programs can't know, and assumes a **fixed** process/resource set. That is why Banker's is a teaching tool and a tool for closed systems (embedded, some real-time), not for Linux or the JVM. Its *idea* (don't enter states you can't get out of) lives on in **admission control**, **database lock ordering rules**, and **cluster schedulers (gang scheduling, resource reservation)**.

### 5.4.3 Detection and Recovery

**Single instance per resource:** build the **wait-for graph** and search for a cycle (DFS, O(V+E)).

**Multiple instances:** a Banker's-like detection algorithm that uses the **current `Request` matrix** (what each process is *actually waiting for now*) instead of `Need`:
1. `Work = Available`; `Finish[i] = (Allocation[i] == 0)` (processes holding nothing can't be part of a deadlock).
2. Find `i` with `Finish[i] == false` and `Request[i] <= Work`.
3. `Work += Allocation[i]`; `Finish[i] = true`; repeat.
4. Any `Finish[i] == false` at the end is **deadlocked**.

**Dry run.** Resource totals A = 7, B = 2, C = 6; `Available = (0,0,0)`.

| Process | Allocation | Request |
|---------|------------|---------|
| P0 | 0 1 0 | 0 0 0 |
| P1 | 2 0 0 | 2 0 2 |
| P2 | 3 0 3 | 0 0 0 |
| P3 | 2 1 1 | 1 0 0 |
| P4 | 0 0 2 | 0 0 2 |

`Work = (0,0,0)`: P0's request (0,0,0) fits, so P0 finishes, Work = (0,1,0). P2 (0,0,0) fits: Work = (3,1,3). P1 (2,0,2) fits: Work = (5,1,3). P3 (1,0,0) fits: Work = (7,2,4). P4 (0,0,2) fits: Work = (7,2,6). **All finished: no deadlock**, sequence <P0, P2, P1, P3, P4>.

Now suppose **P2 requests one more C: Request = (0,0,1)**. With `Work = (0,0,0)`: P0 finishes (Work = (0,1,0)); then P1 (2,0,2), P2 (0,0,1), P3 (1,0,0), P4 (0,0,2) **all need more than (0,1,0)**: stuck. **P1, P2, P3, P4 are deadlocked.**

**When to run detection?** Every request is too expensive; run it **periodically**, or when **CPU utilization drops** or a request waits longer than a timeout (Postgres `deadlock_timeout`). Trade-off: frequent checks add overhead, rare checks mean a larger deadlocked group.

**Recovery options:**

| Approach | How | Considerations |
|----------|-----|----------------|
| **Abort all deadlocked processes** | Simple, certain | Huge lost work |
| **Abort one at a time** until the cycle breaks (rerun detection after each) | Less waste | Detection overhead per kill |
| **Choose the victim** by: priority, work done so far (cheapest to redo), resources held, resources still needed, how many processes must be killed, interactive vs batch, **number of times previously victimized** | Heuristic | **Starvation**: the same process may be picked repeatedly, so include rollback count in the cost |
| **Resource preemption** | Take a resource from a victim and give it to another | Needs **rollback** to a safe checkpoint (transactions, savepoints); must avoid starving the victim |
| **Rollback/restart** | Restore a checkpoint | Requires checkpointing (databases have logs; most apps don't) |

### 5.4.4 The Ostrich Algorithm: Why Linux and Windows (Mostly) Ignore Deadlocks

"Stick your head in the sand and pretend the problem doesn't exist." The **cost-benefit** argument (Tanenbaum):

- Deadlocks in OS-level resources are **rare** in practice.
- Prevention restricts how everyone programs; avoidance needs unknowable advance information; detection costs CPU and complexity.
- If a deadlock *does* happen it is usually **one stuck app**, fixed by the user or an operator (**kill/restart, `kill -9`, watchdog, supervisor, Kubernetes liveness probe**).
- The kernel itself is protected differently: **strict lock ordering rules** plus **`lockdep`** (a runtime validator that records lock acquisition order and warns about *potential* cycles before they ever hit). Windows has **Driver Verifier** and watchdog timers.
- **Applications are told to fend for themselves**: the OS gives you tools (`tryLock`, timeouts, `jstack`, `pstack`, `/proc/<pid>/stack`), not guarantees.

> [!warning] Common Trap
> "The OS prevents deadlocks." Not for your locks. General-purpose OSes **do not** detect application-level deadlocks. They detect specific cases (some file-lock deadlocks: `fcntl(F_SETLKW)` returns `EDEADLK`), and **databases** do detect and resolve their own. Everything else is on the developer: and a system without a watchdog turns a deadlock into a silent outage.

---

## 5.5 Java: Reproduce, Detect and Fix a Deadlock

### 5.5.1 Reproducing a Real Deadlock

```java
public class DeadlockDemo {
    private static final Object LOCK_A = new Object();
    private static final Object LOCK_B = new Object();

    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            synchronized (LOCK_A) {
                System.out.println("T1: holds A, wants B");
                pause(100);                                   // widen the race window
                synchronized (LOCK_B) {
                    System.out.println("T1: got A and B");
                }
            }
        }, "T1");

        Thread t2 = new Thread(() -> {
            synchronized (LOCK_B) {
                System.out.println("T2: holds B, wants A");
                pause(100);
                synchronized (LOCK_A) {                       // OPPOSITE order = the bug
                    System.out.println("T2: got B and A");
                }
            }
        }, "T2");

        t1.start();
        t2.start();                                           // program never exits
    }

    private static void pause(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

**Walkthrough**
1. T1 takes **A then B**; T2 takes **B then A**: **opposite acquisition orders** (circular wait).
2. The `pause(100)` guarantees that both threads hold their first lock before either asks for the second. Without it the deadlock is *intermittent*, which is exactly why these bugs survive testing and strike in production under load.
3. All four Coffman conditions hold: `synchronized` locks are **mutually exclusive**, each thread **holds one while waiting** for the other, monitors **can't be preempted**, and the waits form a **cycle**.
4. Both threads end up `BLOCKED`; the JVM never exits because they are non-daemon threads.

**What `jstack <pid>` (or `kill -3 <pid>`, or `jcmd <pid> Thread.print`) tells you:**

```text
Found one Java-level deadlock:
=============================
"T2":
  waiting to lock monitor 0x00007f... (object 0x000000076ab..., a java.lang.Object),
  which is held by "T1"
"T1":
  waiting to lock monitor 0x00007f... (object 0x000000076ab..., a java.lang.Object),
  which is held by "T2"

Java stack information for the threads listed above:
"T2":
        at DeadlockDemo.lambda$main$1(DeadlockDemo.java:...)
        - waiting to lock <0x...> (a java.lang.Object)
        - locked <0x...> (a java.lang.Object)
"T1":
        ...
Found 1 deadlock.
```

The JVM's thread-dump analyzer **runs a cycle search over the wait-for graph** (the exact algorithm of 5.3.4) and prints it. Note the dump shows *which locks and which source lines*: read the "waiting to lock / locked" pairs.

### 5.5.2 Detecting Deadlocks Programmatically (a Watchdog)

```java
import java.lang.management.ManagementFactory;
import java.lang.management.ThreadInfo;
import java.lang.management.ThreadMXBean;

public final class DeadlockWatchdog {
    public static void start() {
        ThreadMXBean mx = ManagementFactory.getThreadMXBean();

        Thread watchdog = new Thread(() -> {
            while (!Thread.currentThread().isInterrupted()) {
                long[] ids = mx.findDeadlockedThreads();      // monitors AND ReentrantLock owners
                if (ids != null) {
                    for (ThreadInfo info : mx.getThreadInfo(ids, true, true)) {
                        System.err.println("DEADLOCKED: " + info);   // alert, metric, thread dump
                    }
                    // production: emit a metric/page, dump all threads, maybe fail the health check
                }
                try { Thread.sleep(5_000); } catch (InterruptedException e) { return; }
            }
        }, "deadlock-watchdog");

        watchdog.setDaemon(true);      // must not keep the JVM alive
        watchdog.start();
    }
}
```

**Walkthrough:** `findDeadlockedThreads()` returns the IDs of threads in a **deadlock cycle** over **both intrinsic monitors and `java.util.concurrent` ownable synchronizers** (the older `findMonitorDeadlockedThreads()` covers monitors only). `getThreadInfo(ids, true, true)` fetches stack traces plus the locks each thread holds. Run it on a daemon thread every few seconds: it's **detection** (5.4.3). Recovery is a *policy* decision: usually **fail the Kubernetes liveness probe so the pod restarts** (you cannot safely kill a single Java thread: `Thread.stop` is removed/unsupported).

### 5.5.3 Fix 1: Lock Ordering (Prevent Circular Wait)

Realistic scenario: a bank transfer between two accounts.

```java
public class Bank {

    static class Account {
        private final long id;                    // unique, immutable: defines the global order
        private long balance;

        Account(long id, long balance) { this.id = id; this.balance = balance; }
        long id() { return id; }
        long balance() { return balance; }
        void withdraw(long amt) { balance -= amt; }
        void deposit(long amt)  { balance += amt; }
    }

    // BROKEN: transfer(a,b) and transfer(b,a) running concurrently can deadlock
    static void transferBroken(Account from, Account to, long amt) {
        synchronized (from) {
            synchronized (to) {
                if (from.balance() < amt) throw new IllegalStateException("insufficient funds");
                from.withdraw(amt);
                to.deposit(amt);
            }
        }
    }

    // FIXED: always lock the account with the SMALLER id first (global lock ordering)
    static void transfer(Account from, Account to, long amt) {
        if (from == to) return;                                    // avoid self-lock edge cases
        Account first  = from.id() < to.id() ? from : to;
        Account second = (first == from) ? to : from;

        synchronized (first) {
            synchronized (second) {
                if (from.balance() < amt) throw new IllegalStateException("insufficient funds");
                from.withdraw(amt);
                to.deposit(amt);
            }
        }
    }
}
```

**Walkthrough**
1. Every account has a **unique immutable `id`**, giving a **total order** on the resources.
2. Whatever the *direction* of the transfer, both threads now lock **the smaller id first**. Thread X (`A->B`) and thread Y (`B->A`) both lock `min(A,B)` first, so one simply waits for the other: **no cycle is possible**.
3. The `from == to` guard avoids a pointless self-transfer.
4. If objects have **no natural unique key**, order by `System.identityHashCode(obj)`, and on the (rare) **hash collision** acquire a global **tie-breaker lock** first. (Don't use `hashCode()`; it can be overridden or mutable.)
5. The deadlock-free proof is the one-liner from 5.4.1.

### 5.5.4 Fix 2: `tryLock()` with Timeout and Back-off (Break Hold-and-Wait / No-Preemption)

```java
import java.util.concurrent.ThreadLocalRandom;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;

public class SafeBank {

    static class Account {
        final Lock lock = new ReentrantLock();
        private long balance;
        Account(long balance) { this.balance = balance; }
        long balance() { return balance; }
    }

    /** Returns true if the transfer happened, false if it could not get both locks in time. */
    static boolean transfer(Account from, Account to, long amt, long timeoutMs)
            throws InterruptedException {

        final long deadline = System.nanoTime() + TimeUnit.MILLISECONDS.toNanos(timeoutMs);

        while (true) {
            if (from.lock.tryLock()) {                         // 1) try the first lock (non-blocking)
                try {
                    if (to.lock.tryLock()) {                   // 2) try the second (non-blocking)
                        try {
                            if (from.balance < amt) return false;   // business rule
                            from.balance -= amt;
                            to.balance   += amt;
                            return true;                        // both held: done
                        } finally { to.lock.unlock(); }
                    }
                } finally { from.lock.unlock(); }               // 3) couldn't get #2: RELEASE #1
            }
            if (System.nanoTime() >= deadline) return false;    // 4) give up (caller can retry or fail)
            // 5) randomized back-off: prevents LIVELOCK (threads retrying in lock-step)
            Thread.sleep(ThreadLocalRandom.current().nextInt(1, 10));
        }
    }
}
```

**Walkthrough**
1. `tryLock()` never blocks; if the lock is busy it returns `false` immediately, so we **never wait while holding a lock** (breaks **hold-and-wait**).
2. If we hold `from` but can't get `to`, the `finally` **releases `from`** (we *voluntarily preempt ourselves*, breaking **no-preemption**), then retry.
3. **Random back-off** (1-9 ms) is essential: without it, two threads can keep grabbing and releasing in sync, producing a **livelock** (busy, going nowhere).
4. The **deadline** bounds the effort and turns an infinite hang into a **handled failure** (the caller decides: retry, queue, return `503`).
5. Trade-offs: more code, possible repeated retries under contention, and no fairness guarantee. Combine with ordering where possible: **ordering for correctness, timeouts as a safety net.**

> [!tip] Real-World Scenario: the best defense is layered
> 1. **Design:** consistent lock order, minimal lock scope, never call unknown/callback code while holding a lock (the "alien method" problem), avoid nested locks where you can.
> 2. **Safety net:** `tryLock` with timeouts on lock acquisitions that cross module boundaries, DB **lock timeouts** (`innodb_lock_wait_timeout`, `lock_timeout`).
> 3. **Detection:** deadlock watchdog / health checks / alerts on thread-dump patterns.
> 4. **Recovery:** supervised restarts (Kubernetes liveness probes), transaction retry-on-deadlock logic.

---

## 5.6 Industry Problem Lab

### Case 1: Database deadlock from opposite row-lock order
Two transactions update the same two rows in **opposite order**:

| Time | Transaction 1 | Transaction 2 |
|------|---------------|---------------|
| t1 | `UPDATE accounts SET bal = bal - 10 WHERE id = 1;` (locks row 1) | |
| t2 | | `UPDATE accounts SET bal = bal - 20 WHERE id = 2;` (locks row 2) |
| t3 | `UPDATE accounts SET bal = bal + 10 WHERE id = 2;` (waits for row 2) | |
| t4 | | `UPDATE accounts SET bal = bal + 20 WHERE id = 1;` (waits for row 1) **cycle** |

The DB detects the cycle and **kills one transaction** (error 1213 in MySQL, `40P01` in Postgres). **Fixes:** (1) **update rows in a consistent order** (`ORDER BY id` / sort keys before locking), (2) **keep transactions short** and don't mix user think-time inside them, (3) **catch the deadlock error and retry** the whole transaction with back-off (idempotently), (4) use proper **indexes** (missing indexes lock far more rows via gap/range locks and *create* deadlocks), (5) lower the isolation level only if safe.

### Case 2: Distributed deadlock between microservices
Service A (pool of 10 threads) calls B synchronously; B (pool of 10) calls A back. Under load all 10 of A's threads wait on B, all 10 of B's wait on A: **thread-pool resource deadlock** across the network. No lock is involved and no cycle detector exists. **Fixes:** timeouts everywhere, **separate pools/bulkheads** per dependency, avoid synchronous call cycles (async/event-driven), **circuit breakers**, load shedding, and design the call graph as a **DAG**. *This is the HLD version of "break circular wait".*

### Case 3: Subprocess pipe deadlock (links to Chapter 2 IPC)
`Process p = new ProcessBuilder("big-output-cmd").start(); p.waitFor();` : the child writes more than the **64 KB pipe buffer** to stdout; the pipe fills, the child **blocks on `write`**; the parent is **blocked in `waitFor()`** waiting for the child to exit. Each waits on the other: **deadlock**. **Fix:** drain stdout/stderr concurrently (separate threads or `redirectOutput`), or `inheritIO()`.

### Case 4: Class-initialization deadlock in Java
Class `A`'s static initializer touches class `B`, while thread 2 initializes `B`, whose static initializer touches `A`. The JVM holds an **initialization lock per class**, so two threads that initialize `A` and `B` in opposite orders can deadlock (and `jstack` shows threads stuck in `<clinit>`). **Fix:** avoid cyclic static dependencies; keep static initializers trivial.

### Case 5: Go: `fatal error: all goroutines are asleep - deadlock!`
Go's runtime performs a **global detection**: if every goroutine is blocked (for example sending on an unbuffered channel with no receiver), it crashes with that message. This catches *total* deadlock only; a partial deadlock (some goroutines still running) goes unnoticed and leaks goroutines. Same Coffman framework, applied to channels.

### Case 6: Linux `D` state storms vs. true deadlock
Processes stuck in `D` (Chapter 2) waiting on a hung NFS server are **not** a lock cycle: they wait on a **remote resource that never answers**. Resolve with mount options (`soft`/`timeo`, `intr` semantics), health checks and timeouts. Distinguish *blocked-forever on a dead dependency* from *circular wait*.

---

## 5.7 FAANG Interview POV

### Q1. "What is a deadlock? What are the four conditions? Is it enough that they hold?" (Conceptual)
**Ideal answer.** A deadlock is a permanent blocking of a set of threads, each waiting for a resource held by another in the set. It requires **all four Coffman conditions**: **mutual exclusion, hold and wait, no preemption, circular wait**. They're **necessary** but, in general, **not sufficient**: with **single-instance** resources a cycle in the RAG *is* sufficient; with **multi-instance** resources a cycle only means deadlock is *possible*. Breaking **any one** condition prevents deadlock.

### Q2. "Deadlock vs livelock vs starvation?" (Comparison)
**Ideal answer.** **Deadlock:** threads are **blocked**, using no CPU, in a circular wait. **Livelock:** threads are **running** and reacting to each other but make no progress (two people sidestepping in a corridor); fix with randomized back-off. **Starvation:** one thread is **perpetually denied** a resource while others progress (priority or unfair locks); fix with aging or fair queues. Only deadlock/livelock affect the *whole group*; starvation affects the unlucky one and has no cycle.

### Q3. "How would you prevent deadlocks in application code? What do you do in practice?" (Design)
**Ideal answer.** The practical technique is **breaking circular wait with a global lock order** (e.g., lock accounts by ascending ID; order by `identityHashCode` + tie-breaker). Additional layers: **minimize lock scope** and avoid nested locks; **never call external/callback code while holding a lock**; use **`tryLock` with timeouts and back-off** (breaks hold-and-wait and no-preemption); prefer **higher-level concurrency** (immutable data, message passing, `ConcurrentHashMap`, single-writer designs); add **monitoring**: a `ThreadMXBean` watchdog and DB lock timeouts; and have **recovery** (transaction retry, liveness probes).

### Q4. "Explain the Banker's algorithm with an example. Why isn't it used in real OSes?" (Algorithmic)
**Ideal answer.** It's **deadlock avoidance**: each process declares its **maximum** need; the OS keeps `Available`, `Max`, `Allocation`, `Need = Max - Allocation`. On a request, it checks `request <= need` and `request <= available`, **tentatively grants it**, then runs the **safety algorithm** (repeatedly find a process whose `Need <= Work`, assume it finishes and releases its allocation) to see whether a **safe sequence** exists. If yes, grant; otherwise roll back and block the requester. *(Give the dry-run example: with available (3,3,2) P1's request (1,0,2) is granted, but P0's later request (0,2,0) is denied because the resulting state is unsafe even though resources exist.)* It's **not practical** because it needs **advance knowledge of maximum demands**, assumes fixed process and resource counts, and costs **O(m x n²) per request**, and an unsafe state isn't necessarily a deadlock, so it is conservative and hurts utilization.

### Q5. "How do databases handle deadlocks? How should an application react?" (Production)
**Ideal answer.** Databases use **detection and recovery**: maintain a **wait-for graph** of transactions on locks, detect cycles (continuously in InnoDB, after `deadlock_timeout` in Postgres), choose a **victim** (usually the cheapest to roll back), abort it, and return an error. The application must **catch that error and retry the entire transaction** (with back-off and idempotency). To reduce occurrences: **access rows/tables in a consistent order**, keep transactions short, index properly to narrow locks, and avoid user interaction inside transactions.

### Q6. "Your Java service has hung with zero CPU and requests time out. How do you debug it?" (Scenario)
**Ideal answer.** Take **thread dumps** (`jstack <pid>` or `kill -3`, 3 dumps a few seconds apart). Look at the **"Found one Java-level deadlock"** section (the JVM runs cycle detection and shows who holds/waits on which locks and the source lines). If there's no monitor deadlock, check for **`ReentrantLock` cycles** (`jcmd Thread.print -l`), **thread-pool starvation** (all pool threads blocked waiting for tasks queued in the same pool), **stuck I/O** (threads in `socketRead`, DB driver waiting on a dead connection: need timeouts), and **external resource exhaustion** (connection pool at max). Confirm with `top -H` that CPU is ~0 (blocked, not spinning, versus livelock/GC). Fix the root cause (lock order, timeouts, bulkheads) and add the watchdog and alerting.

### Bonus Rapid-Fire

| Question | One-line answer |
|----------|-----------------|
| Is an unsafe state a deadlock? | No: unsafe means deadlock is *possible*; deadlock is a subset of unsafe states. |
| Which Coffman condition is easiest to break in practice? | Circular wait, via a global resource/lock ordering. |
| Does a cycle in a RAG always mean deadlock? | Only for single-instance resources; multi-instance needs further analysis. |
| How does lock ordering prevent deadlock? | A cycle would require someone to take a lower lock while holding a higher one, which the rule forbids. |
| What is a wait-for graph? | RAG with resource nodes collapsed: `Pi -> Pj` if Pi waits for a resource held by Pj; cycle = deadlock (single-instance). |
| Why do Linux/Windows ignore deadlocks? | Rare, costly to prevent/detect, usually app-local; kernel uses lock ordering + lockdep, apps get tools not guarantees. |
| Can `tryLock` cause a problem? | Livelock if no randomized back-off; also possible starvation. |
| Is `Thread.stop()` a recovery option? | No: unsafe (leaves invariants broken, releases monitors mid-update); removed in recent JDKs. Restart the process instead. |
| What does `findDeadlockedThreads()` detect that `findMonitorDeadlockedThreads()` doesn't? | Deadlocks involving `java.util.concurrent` locks (ownable synchronizers). |
| Deadlock in a distributed system? | Cyclic waits across services (thread pools, locks, 2PC); use timeouts, bulkheads, DAG call graphs. |

---

## 5.8 Chapter 5 Cheat Sheet

> [!summary] Key Takeaways
> 1. **Deadlock = permanent circular blocking.** Needs **mutual exclusion + hold and wait + no preemption + circular wait**: break any one and it's impossible.
> 2. **Livelock** = running but stuck (fix: random back-off). **Starvation** = unlucky thread never served (fix: aging, fair locks).
> 3. **RAG:** no cycle means no deadlock; cycle + single instances means deadlock; cycle + multi-instance means maybe. **Wait-for graph** cycle = deadlock.
> 4. **Prevention** (design): **global lock ordering** is the practical one. **Avoidance:** Banker's (needs max claims; safe-state check; O(mn²)). **Detection:** wait-for graph/matrix algorithm, then **recover** by killing or rolling back a victim (watch for victim starvation). **Ostrich:** what general-purpose OSes do.
> 5. **Java:** `jstack` shows "Found one Java-level deadlock"; `ThreadMXBean.findDeadlockedThreads()` for in-process detection; fix with **ordering** and **`tryLock` + timeout + random back-off**.
> 6. **Databases** detect and roll back; apps **retry**. **Microservices** deadlock via thread pools and call cycles: use timeouts, bulkheads, async.

```mermaid
flowchart TD
    S{"Suspect a hang?"} --> T["Thread dump x3"]
    T --> Q1{"Java-level deadlock<br/>section present?"}
    Q1 -- "Yes" --> F1["Fix lock order / use tryLock"]
    Q1 -- "No" --> Q2{"Threads blocked on I/O,<br/>pool, or external call?"}
    Q2 -- "Yes" --> F2["Timeouts, bulkheads,<br/>fix dependency"]
    Q2 -- "No" --> Q3{"High CPU?"}
    Q3 -- "Yes" --> F3["Livelock / spin / GC:<br/>profile it"]
    Q3 -- "No" --> F4["Check starvation, unfair locks,<br/>priority issues"]
```

### Flashcards

Four Coffman conditions?::Mutual exclusion, hold and wait, no preemption, circular wait.
Are Coffman conditions sufficient for deadlock?::No, necessary only; with single-instance resources a cycle (circular wait) is sufficient.
Deadlock vs livelock?::Deadlock threads are blocked; livelock threads are running but make no progress.
What is a safe state?::A state in which some ordering lets every process finish using available plus released resources.
Banker's Need formula?::Need = Max - Allocation.
Is an unsafe state a deadlock?::No; unsafe means deadlock is possible but not certain.
Which condition does lock ordering break?::Circular wait.
Which conditions does tryLock-with-release break?::Hold and wait, and no preemption (voluntary release).
Wait-for graph cycle meaning?::Deadlock when each resource has a single instance.
How does a database resolve a deadlock?::Detects a cycle, rolls back a victim transaction, and the app retries.
Why do general OSes use the Ostrich algorithm?::Deadlocks are rare and prevention/avoidance/detection are costly or impractical.
Java API to find deadlocks?::ThreadMXBean.findDeadlockedThreads() (and jstack's deadlock section).
Why add random back-off to tryLock loops?::To avoid livelock from threads retrying in lock-step.

### Self-Check
- [ ] I can list the four conditions and which prevention technique breaks each.
- [ ] I can draw a RAG, spot a real deadlock vs a cycle without deadlock, and build a wait-for graph.
- [ ] I can run the Banker's safety algorithm and a request check by hand.
- [ ] I can reproduce, detect (`jstack`, `ThreadMXBean`) and fix a Java deadlock two ways.
- [ ] I can explain database deadlock handling and a microservice (thread pool) deadlock.

### Forward Links
- Memory is also a contended resource: **thrashing** is a system-wide "soft deadlock" of paging: [[Thrashing]] in Chapter 6.
- Locks, `futex` and blocking I/O at scale: Chapter 8.
- Lock ordering and resource limits (`pids.max`, memory) in containers: Chapter 9.


---
---

# Chapter 6 - Memory Management and Virtual Memory
### How every process believes it owns all of RAM

**Chapter goals.** Explain logical vs physical addresses and exactly what the MMU does; compare contiguous allocation strategies with dry runs and quantify fragmentation; translate a virtual address through single-level and multi-level page tables with a TLB; contrast segmentation and paging; and describe demand paging, minor vs major page faults, copy-on-write, the OOM killer and thrashing, with production diagnosis for each.

```mermaid
flowchart LR
    A["6.1 Logical vs Physical<br/>MMU"] --> B["6.2 Contiguous allocation<br/>Fragmentation"]
    B --> C["6.3 Paging<br/>Page tables, TLB"]
    C --> D["6.4 Segmentation<br/>vs Paging"]
    D --> E["6.5 Virtual memory<br/>Demand paging, Faults,<br/>CoW, Thrashing"]
    E --> F["6.6 Industry lab"]
    F --> G["6.7 Interview POV"]
```

---

## 6.1 Logical (Virtual) vs. Physical Addresses and the MMU

### 6.1.1 The Problem Memory Management Solves

If programs used **physical RAM addresses** directly:
1. **No protection**: any program could read or overwrite another program's (or the kernel's) memory.
2. **No relocation**: a binary compiled to run at address `0x4000` could only run if that exact region were free.
3. **No abstraction**: a program could never use more memory than is physically installed, and memory would be wasted by gaps.

The solution is **indirection**: programs use **logical/virtual addresses**; hardware translates them to **physical addresses** on every access.

| Term | Meaning |
|------|---------|
| **Logical / Virtual address** | The address the CPU generates for an instruction or data access (what your pointer holds) |
| **Physical address** | The actual location on the RAM chips (what the memory bus sees) |
| **Virtual address space** | The range of virtual addresses a process can use (48 bits = 256 TB per process on x86-64) |
| **Physical address space** | The range of real RAM addresses |

### 6.1.2 The [[MMU (Memory Management Unit)]]

The **MMU** is a hardware unit **inside the CPU** (between the core and the caches/memory controller) that **translates every virtual address to a physical address**, using translation tables the **kernel** builds and the **hardware** walks. It also **checks permissions** (read/write/execute, user/supervisor) on every access.

```mermaid
flowchart LR
    CPU["CPU core<br/>generates VIRTUAL address"] --> MMU["MMU<br/>TLB lookup, page table walk,<br/>permission check"]
    MMU -- "valid and permitted" --> PA["PHYSICAL address"] --> RAM["RAM / caches"]
    MMU -- "not present or violation" --> PF["Page fault exception<br/>to the kernel (Ring 0)"]
    PF --> K["Kernel fixes it (load page, CoW)<br/>or sends SIGSEGV"]
    K --> CPU
```

> [!info] Under the Hood: the OS and hardware split the work
> The **kernel** *decides* mappings (which virtual page maps to which physical frame, with what permissions) and writes them into page tables in RAM. The **hardware MMU** *performs* translation on every single load/store/instruction fetch at full speed. The kernel only gets involved when translation **fails** (page fault) or when it changes mappings. Switching processes means pointing the MMU at a different page-table root (**`CR3` on x86**, `TTBR0/1` on ARM), which is why each process sees a private address space (Chapter 1-2).

### 6.1.3 Simplest MMU: Base and Limit Registers

An early scheme: two registers per process. **Base** (start of the process's physical region) and **Limit** (its size). Every access: `physical = base + virtual`, and trap if `virtual >= limit`.

```mermaid
flowchart LR
    V["Virtual address v"] --> C{"v < limit?"}
    C -- "No" --> T["Trap: addressing error"]
    C -- "Yes" --> A["physical = base + v"] --> M["Memory"]
```

It gives protection and relocation but forces **contiguous** allocation (6.2) and suffers from fragmentation, which led to paging.

### 6.1.4 Address Binding Times

| Binding time | When virtual to physical is fixed | Result |
|--------------|-----------------------------------|--------|
| **Compile time** | Compiler emits absolute addresses | Must load at a fixed place (old `.COM` files, tiny embedded) |
| **Load time** | Loader patches addresses | Relocatable code, fixed after load |
| **Execution time** | Translated on every access by the MMU | **Modern OSes**: process can move in physical memory, be paged out and back |

---

## 6.2 Contiguous Memory Allocation

Each process gets **one contiguous block** of physical memory.

### 6.2.1 Fixed vs. Dynamic Partitioning

| | **Fixed partitioning** | **Dynamic (variable) partitioning** |
|---|------------------------|-------------------------------------|
| Partition sizes | Predefined at boot (equal or unequal) | Created on demand to fit each process |
| Degree of multiprogramming | Limited by number of partitions | Limited by memory |
| Waste type | **Internal fragmentation** | **External fragmentation** |
| Problem | A 3 MB process in a 4 MB partition wastes 1 MB | Free memory splinters into many small non-adjacent **holes** |

> [!quote] Interview Gold: internal vs external fragmentation
> **Internal fragmentation:** wasted space **inside** an allocated block (allocated but unused). **External fragmentation:** enough **total** free memory exists, but it is **scattered in holes too small** to satisfy a request. Contiguous schemes suffer external fragmentation; **paging eliminates external** fragmentation but has (small, bounded) **internal** fragmentation in the *last page* of each allocation (average half a page per region); **segmentation** suffers external fragmentation again.

### 6.2.2 Placement Algorithms: First Fit, Best Fit, Worst Fit

For a request of size *s*, choose a hole:

| Algorithm | Rule | Speed | Typical outcome |
|-----------|------|-------|-----------------|
| **First Fit** | First hole with size >= s | Fast (stops early) | Good in practice; fragments the *front* of memory |
| **Next Fit** | First Fit but continue from the last allocation point | Fast | Spreads allocations; slightly worse utilization |
| **Best Fit** | Smallest hole with size >= s | Slow (scan all, unless sorted) | Leaves **tiny unusable slivers** |
| **Worst Fit** | Largest hole | Slow | Intended to leave big leftover holes, but breaks up large holes and performs worst |

**Dry run.** Free partitions (holes) in order: **100, 500, 200, 300, 600 KB** (total 1700 KB). Requests in order: **212, 417, 112, 426 KB**.

*First Fit*
- 212 goes to 500 (first hole >= 212) and leaves **288**.
- 417 goes to 600 (500's leftover is 288 < 417; 200, 300 too small) and leaves **183**.
- 112 goes to the 288 leftover (first hole >= 112 in order: 100 no, 288 yes) and leaves **176**.
- 426: holes are 100, 176, 200, 300, 183, and none fits, so **426 must wait**.

*Best Fit*
- 212 goes to 300 (smallest >= 212) and leaves **88**.
- 417 goes to 500 and leaves **83**.
- 112 goes to 200 and leaves **88**.
- 426 goes to 600 and leaves **174**. **All four placed.**

*Worst Fit*
- 212 goes to 600 and leaves **388**.
- 417 goes to 500 and leaves **83**.
- 112 goes to 388 (largest hole now) and leaves **276**.
- 426: holes are 100, 83, 200, 300, 276, and none fits, so **426 must wait**.

| Algorithm | Placed | Leftover holes | Observation |
|-----------|--------|----------------|-------------|
| First Fit | 3 of 4 | 100, 176, 200, 300, 183 | 426 blocked by **external fragmentation** (free total 959 KB, no hole >= 426) |
| **Best Fit** | **4 of 4** | 100, 88, 83, 88, 174 | Best here, but leaves small unusable holes |
| Worst Fit | 3 of 4 | 100, 83, 200, 300, 276 | Destroyed the big 600 hole early |

> [!warning] Common Trap
> "Best fit is always best." It wins on this dataset, but in general **First Fit is as good or better in practice** (and faster), and Best Fit creates many tiny holes (high fragmentation). The **50-percent rule**: with first fit, for *N* allocated blocks, about *0.5N* more blocks are lost to fragmentation (about **one-third of memory unusable**).

**Fighting external fragmentation:**
- **Compaction**: slide processes together to merge holes. Requires dynamic relocation (execution-time binding) and is **expensive** (copy lots of memory).
- **Paging** (6.3): allow **non-contiguous** allocation so there is no external fragmentation at all.

### 6.2.3 Where Contiguous Allocation Still Matters

Even with paging, some allocations need **physically contiguous** memory (DMA buffers for devices without scatter-gather, huge pages). Linux handles this with:
- **Buddy allocator**: manages physical page frames in power-of-two blocks (order 0 = 4 KB, up to order 10 = 4 MB). Splits larger blocks on demand, **merges "buddies"** on free. Fast, limits (but does not eliminate) external fragmentation. See `/proc/buddyinfo`.
- **Slab/SLUB allocator**: caches for **frequently allocated kernel objects** (`task_struct`, inodes, sockets) carved from buddy pages: avoids internal fragmentation and constructor costs. See `/proc/slabinfo`, `slabtop`.
- **User-space allocators**: `malloc` (glibc ptmalloc, **jemalloc**, **tcmalloc**) manage the heap using `brk`/`mmap` and per-thread arenas. **`malloc` is not (usually) a syscall**: it's a library that carves from memory it already obtained; large requests go straight to `mmap`.

```bash
cat /proc/buddyinfo          # free blocks per order, per zone: fragmentation view
sudo slabtop -o | head       # kernel object caches
cat /proc/meminfo | head -20 # MemTotal, MemFree, MemAvailable, Cached, Slab, AnonPages...
```

---

## 6.3 Paging

### 6.3.1 The Core Idea

Divide **virtual memory into fixed-size pages** and **physical memory into frames of the same size** (4 KB on most systems). Any page can go to **any frame**, so a process's memory is **non-contiguous in physical RAM** but contiguous in its *virtual* view. A per-process **page table** records the mapping `page number -> frame number`. [[Paging]] **eliminates external fragmentation**.

```mermaid
flowchart LR
    subgraph VAS["Process virtual address space (contiguous)"]
        direction TB
        VP0["Page 0"] --- VP1["Page 1"] --- VP2["Page 2"] --- VP3["Page 3"]
    end
    subgraph PT["Page table"]
        direction TB
        E0["0 to frame 5"] --- E1["1 to frame 2"] --- E2["2 to on disk (not present)"] --- E3["3 to frame 7"]
    end
    subgraph PM["Physical RAM (scattered frames)"]
        direction TB
        F2["Frame 2: page 1"] --- F5["Frame 5: page 0"] --- F7["Frame 7: page 3"]
    end
    VP0 --> E0
    VP1 --> E1
    VP2 --> E2
    VP3 --> E3
    E0 --> F5
    E1 --> F2
    E3 --> F7
```

### 6.3.2 Address Translation

A virtual address splits into **page number (p)** and **offset (d)**. With 4 KB pages, the offset is the low **12 bits** (2^12 = 4096).

`physical = (frame_number(p) x page_size) + d`

**Dry run (32-bit, 4 KB pages):** virtual address `0x00003ABC`.
- Page number = `0x00003ABC >> 12 = 0x3`; offset = `0xABC`.
- Page table says **page 3 maps to frame 7**.
- Physical address = `7 x 0x1000 + 0xABC = 0x7000 + 0xABC = `**`0x7ABC`**.

Another: `0x00403A10` has page number `0x00403` and offset `0xA10`. The offset **never changes** through translation; only the upper bits are replaced.

### 6.3.3 Page Table Entries (PTE)

Each entry holds the **frame number plus control bits** (x86-64 shown):

| Bit | Name | Purpose |
|-----|------|---------|
| **P** | Present | 1 = page is in RAM. 0 = **access causes a page fault** (not mapped, or swapped/paged out) |
| **R/W** | Read/Write | 0 = read-only (CoW pages, code) |
| **U/S** | User/Supervisor | 0 = kernel-only (the protection from Chapter 1) |
| **A** | Accessed | Set by hardware on any access: used by page replacement (Chapter 7) |
| **D** | Dirty | Set by hardware on a write: page must be written back before eviction |
| **NX** | No-Execute | Forbids instruction fetch (stack/heap non-executable) |
| **PS** | Page size | Entry maps a **huge page** (2 MB or 1 GB) |
| **G / PCID** | Global / tag | Keeps TLB entries across address space switches |

### 6.3.4 The Page Table Size Problem and Multi-Level Paging

A **flat** page table for a 48-bit address space would need `2^48 / 2^12 = 2^36` entries x 8 B = **512 GB per process**: absurd. Even 32-bit (2^20 entries x 4 B) costs **4 MB per process**, mostly mapping *unused* space.

**Solution: multi-level (hierarchical) page tables.** Break the page number into several indices; **lower-level tables exist only for regions actually in use**. x86-64 uses **4 levels** (5 with LA57):

```mermaid
flowchart TD
    VA["48-bit virtual address<br/>9 bits | 9 bits | 9 bits | 9 bits | 12 bits offset<br/>PML4 idx | PDPT idx | PD idx | PT idx | offset"]
    CR3["CR3 register<br/>physical address of PML4 table"]
    CR3 --> L4["Level 4: PML4 table<br/>512 entries x 8 B = 4 KB"]
    VA -. "bits 47-39" .-> L4
    L4 --> L3["Level 3: PDPT"]
    VA -. "bits 38-30" .-> L3
    L3 --> L2["Level 2: PD (entry may map a 2 MB huge page)"]
    VA -. "bits 29-21" .-> L2
    L2 --> L1["Level 1: PT"]
    VA -. "bits 20-12" .-> L1
    L1 --> FR["Physical frame base"]
    FR --> PA["Physical address = frame base + 12-bit offset"]
```

**Why it saves memory:** a process that only uses a few MB at the bottom (code/heap), a few at the top (stack) and some libraries needs only a **handful of table pages**: unused upper-level entries are marked *not present* and **no lower tables are allocated**. For example, mapping 1 GB contiguously with 4 KB pages needs 262,144 PTEs x 8 B = **2 MB** of last-level tables, not 512 GB.

**The cost:** a TLB miss now requires up to **4 sequential memory reads** (one per level) to translate. That's why the TLB matters so much.

### 6.3.5 The [[TLB (Translation Lookaside Buffer)]]

The TLB is a **small, very fast cache of recent virtual-to-physical translations** inside the MMU (typically 64 entries L1 plus ~1,000-2,000 entries L2 per core; sizes vary). It is checked **in parallel with** the L1 cache lookup on a hit path.

```mermaid
flowchart TD
    A["CPU issues virtual address"] --> B{"TLB hit?"}
    B -- "Hit (about 99%)" --> C["Physical address in ~1 cycle"]
    B -- "Miss" --> D["Hardware page walker reads page tables<br/>(up to 4 memory accesses, often cached)"]
    D --> E{"PTE present and permitted?"}
    E -- "Yes" --> F["Load translation into TLB, retry"]
    F --> C
    E -- "Not present" --> G["Page fault to kernel<br/>(load page or SIGSEGV)"]
    E -- "Permission violation" --> H["Protection fault: SIGSEGV or CoW handling"]
    C --> I["Access cache/RAM"]
```

**Effective Access Time (EAT) dry run** (4-level paging, memory access `t_mem` = 100 ns, TLB lookup 1 ns):
- **TLB hit:** `1 + 100 = 101 ns`.
- **TLB miss:** `1 + 4 x 100` (walk) `+ 100` (the data access) `= 501 ns` (ignoring page-walk caches).
- **Hit ratio 99%:** `0.99 x 101 + 0.01 x 501 = 99.99 + 5.01 =` **~105 ns** (only 5% worse than ideal).
- **Hit ratio 90%:** `0.90 x 101 + 0.10 x 501 = 90.9 + 50.1 =` **~141 ns** (40% worse).

Programs with **good locality** (arrays, sequential access) keep TLB hit rates above 99%; **random access over a huge working set** (large hash tables, graph traversal, pointer chasing) causes TLB misses on nearly every access.

**TLB reach** = `entries x page size`. 1,500 entries x 4 KB = ~6 MB; the same 1,500 entries covering **2 MB huge pages** = ~3 GB. That is why **huge pages** help big-memory workloads (JVM heaps, databases): `-XX:+UseTransparentHugePages` / `-XX:+UseLargePages`.

> [!info] Under the Hood: TLB and context switches
> Different processes use the same virtual addresses with different mappings, so on an address-space switch the TLB must either be **flushed** (expensive: Chapter 2's indirect cost) or its entries must be **tagged** with an address-space ID (**PCID** on x86, **ASID** on ARM) so stale entries don't match. Thread-to-thread switches in the same process keep the TLB intact. Also, when the kernel changes or removes a mapping that **other cores** may have cached (`munmap`, `mprotect`, page reclaim), it must send **inter-processor interrupts (IPIs): a "TLB shootdown"**: a real scalability limit for heavily multi-threaded programs that map/unmap memory frequently (and one reason allocators batch `munmap`).

> [!warning] Common Trap
> "Is the TLB the same as the CPU cache?" No. The **TLB caches address translations (page table entries)**; the **L1/L2/L3 caches hold data and instructions**. A single memory access can involve both: a TLB hit/miss *and* a cache hit/miss. Also, "page table lookups go to disk": no, page tables live in RAM (and in caches); only *page contents* may be on disk.

### 6.3.6 Other Page Table Structures (Awareness)

| Structure | Idea | Used in |
|-----------|------|---------|
| **Hashed page table** | Hash of virtual page number indexes a chain | Some 64-bit RISC designs |
| **Inverted page table** | **One entry per physical frame** (not per virtual page), searched by (pid, page) via hash | PowerPC, UltraSPARC: table size scales with RAM, not address space; sharing is harder |
| **Software-managed TLB** | TLB miss traps to the OS, which fills the TLB | MIPS, older SPARC |

### 6.3.7 Page Size Trade-offs

| Larger pages (2 MB, 1 GB) | Smaller pages (4 KB) |
|---------------------------|----------------------|
| Fewer page-table entries and TLB entries needed (**better TLB reach**) | Less **internal fragmentation** |
| More I/O per fault, more waste for sparse use | Finer-grained protection, sharing and swapping |
| **THP compaction stalls**, memory bloat, latency spikes | Larger page tables |

> [!tip] Real-World Scenario: Transparent Huge Pages (THP) and latency
> THP lets the kernel merge 4 KB pages into 2 MB pages transparently. It can speed up large-heap Java and analytics (fewer TLB misses), but the background **khugepaged/compaction** work and 2 MB copy-on-write (Chapter 2's Redis case) cause **unpredictable latency spikes**. That is why **Redis, MongoDB, Couchbase and many database vendors recommend setting THP to `madvise` or `never`**, and why JVM users enable large pages explicitly (`-XX:+UseLargePages` with pre-reserved `hugetlbfs`) for predictability. Check `/sys/kernel/mm/transparent_hugepage/enabled`.

---

## 6.4 Segmentation vs. Paging

**[[Segmentation]]** divides the address space by **logical units the programmer sees**: code, stack, heap, a library, each a **segment of variable length**. An address is `(segment number, offset)`; a **segment table** holds `(base, limit, permissions)` per segment. Hardware checks `offset < limit`.

| | **Paging** | **Segmentation** |
|---|------------|------------------|
| Unit | Fixed-size **page** (invisible to the programmer) | Variable-size **segment** (matches program structure) |
| Address | One linear address, split into (page, offset) by hardware | `(segment, offset)` pair |
| Fragmentation | **Internal** (last page) only; **no external** | **External** (variable-sized holes) |
| Sharing / protection | Per-page, awkward for logical units | **Natural**: share/protect a whole logical segment (e.g., read-only code) |
| Allocation | Easy: any free frame | Needs placement algorithms (first/best fit) |
| Table size | Large (hence multi-level) | Small (one entry per segment) |
| Visible to programmer? | No | Yes (traditionally) |

**Segmented paging** (used by **Intel x86 32-bit** and Multics): each segment is **itself paged**, giving logical protection/sharing from segmentation *and* no external fragmentation from paging. The address goes: logical `(seg, offset)` through the segment table to a **linear address** through paging to physical.

```mermaid
flowchart LR
    L["Logical address<br/>(segment selector, offset)"] --> S["Segmentation unit<br/>segment base + offset,<br/>limit and permission check"]
    S --> LIN["Linear (virtual) address"]
    LIN --> P["Paging unit<br/>multi-level page walk + TLB"]
    P --> PH["Physical address"]
```

> [!info] Under the Hood: what modern systems actually do
> **x86-64 and ARM64 effectively use a flat model**: code/data segment bases are forced to 0 with no limit checks, and **all protection and mapping is done by paging**. Segmentation remains only for the `FS`/`GS` base registers (used for **thread-local storage** and per-CPU kernel data) and for privilege-level bookkeeping. Linux "segments" (text, data, heap, stack, `vm_area_struct` VMAs) are a **software** concept layered on paging: contiguous virtual ranges with common permissions, visible in `/proc/<pid>/maps`.

---

## 6.5 [[Virtual Memory]]

### 6.5.1 Core Idea

**Virtual memory** separates a process's **view** of memory from physical RAM so that:
1. A process can be **larger than physical memory**; only the **currently needed pages** need to be in RAM.
2. Each process gets a **private, isolated** address space.
3. Memory can be **shared safely** (libraries, `mmap`) and **lazily allocated**.
4. **Many processes fit** (higher multiprogramming) because each needs only its **working set** in RAM.

It works because of **locality of reference**: programs use a small subset of their memory at any time (temporal and spatial locality), so RAM acts as a **cache for the disk-backed address space**.

### 6.5.2 Demand Paging

Pages are **not loaded until first touched** ("lazy loading"). The page table marks untouched pages **not present**. When the CPU touches one, the MMU raises a **[[Page Faults|page fault]]** and the kernel brings the page in.

> [!tip] What "allocating memory" really means
> `malloc(1 GB)` or `new byte[1_000_000_000]` usually just **reserves virtual address space** (an `mmap` region). **No physical RAM is used until you touch each page**. That's why a process's **VSZ (virtual size) can be far larger than its RSS (resident set)**, and why Linux can **overcommit** memory. The first write to each page triggers a **minor fault** that grabs a zeroed frame. Java's `-XX:+AlwaysPreTouch` deliberately touches the whole heap at startup to move those faults out of the request path.

### 6.5.3 Page Fault Handling (Step by Step)

```mermaid
sequenceDiagram
    autonumber
    participant CPU as CPU / MMU
    participant K as Kernel page-fault handler
    participant VMA as Process VMAs (valid regions)
    participant Frames as Free frame pool / reclaim
    participant Disk as Disk / swap / file

    CPU->>CPU: Access virtual address, TLB miss, walk finds P = 0 (or permission violation)
    CPU->>K: Exception (vector 14), CR2 = faulting address, error code pushed
    K->>VMA: Is this address inside a valid region with matching permission?
    alt Invalid address or illegal access
        K-->>CPU: Send SIGSEGV to the process (crash or handler)
    else Valid region
        K->>Frames: Get a free physical frame (may reclaim or evict another page)
        alt Anonymous first touch (heap, stack)
            K->>K: Zero-fill the frame (MINOR fault)
        else Page already in page cache or shared
            K->>K: Just map the existing frame (MINOR fault)
        else Copy-on-write fault (write to shared read-only page)
            K->>K: Copy the page to a new frame, map writable (MINOR fault)
        else Page is on disk (file-backed or swapped out)
            K->>Disk: Issue I/O, block the process (MAJOR fault)
            Disk-->>K: I/O complete interrupt, process becomes Ready
        end
        K->>K: Update PTE (present, frame number, permissions), invalidate stale TLB entry
        K-->>CPU: Return from exception, RE-EXECUTE the faulting instruction
    end
```

The instruction is **restarted** after the fault (that's why a page fault is a **fault**, not a **trap**: Chapter 1), so the program is oblivious.

### 6.5.4 Minor vs. Major Page Faults

| | **Minor (soft) fault** | **Major (hard) fault** |
|---|------------------------|------------------------|
| Disk I/O needed? | **No** | **Yes** (read from file/swap) |
| Typical cost | ~0.1 to a few microseconds | ~100 microseconds (NVMe) to ~10 ms (HDD), 3-4 orders of magnitude slower |
| Examples | First touch of anonymous memory (zero page), page already in the **page cache** (another process loaded it), **copy-on-write** copy, `mmap`'d page already cached | First touch of a **file-backed** page not cached; **swap-in** of an evicted page; executable pages loaded on first execution |
| Process state | Continues quickly (no block) | **Blocks** (Waiting) during I/O |
| Monitoring | `minflt` | `majflt` (**the alarming one**) |

```bash
# Lab: observe page faults
/usr/bin/time -v java -version 2>&1 | grep -E 'Major|Minor|Maximum resident'
ps -o pid,min_flt,maj_flt,rss,vsz,cmd -p <PID>
perf stat -e page-faults,minor-faults,major-faults -p <PID> -- sleep 5
vmstat 1                        # si/so columns = swap in/out per second
grep -E 'pgfault|pgmajfault|pswp' /proc/vmstat
```

**EAT with page faults.** `EAT = (1 - p) x memory_access + p x fault_service_time`, where `p` is the page-fault rate.
*Dry run:* memory access = 200 ns, major-fault service = 8 ms (= 8,000,000 ns). `EAT = 200 + p x 7,999,800 ns`. To keep slowdown **under 10%** (EAT <= 220 ns): `p <= 20 / 7,999,800 = 2.5 x 10^-6`, i.e., **fewer than about 1 major fault per 400,000 accesses**. Major faults must be *extraordinarily* rare, which is why swapping on latency-sensitive servers is dangerous.

### 6.5.5 Copy-on-Write (CoW)

Mark a page shared **read-only** in both address spaces; the first **write** triggers a protection fault; the kernel copies the page, maps the copy writable for the writer, and resumes. Used by:
- **`fork()`**: child shares all parent pages (Chapter 2; Redis `BGSAVE`).
- **Zero page**: untouched anonymous reads map one shared zero frame; first write allocates a real frame.
- **Shared libraries and executable files** (`MAP_PRIVATE` file mappings).
- **KSM** (kernel same-page merging in KVM/containers) and snapshots in filesystems (btrfs, ZFS).

### 6.5.6 Memory Accounting and the OOM Killer

| Metric | Meaning |
|--------|---------|
| **VSZ / VIRT** | Total virtual address space reserved (not real memory) |
| **RSS / RES** | Resident set: pages currently in RAM (includes shared library pages, **counted in every process that maps them**) |
| **PSS** | Proportional set size: shared pages divided among sharers (best for "real cost") |
| **USS** | Unique set size: pages only this process uses (what freeing it returns) |
| **Page cache (`Cached`)** | File data cached in RAM: reclaimable, so **not a leak** |
| **`MemAvailable`** | Estimate of memory available for new work **without swapping** (use this, not `MemFree`) |

Because Linux **overcommits** by default (`vm.overcommit_memory=0`), `malloc` can succeed and the machine may later run out of physical RAM during page faults. The kernel then invokes the **OOM killer**: it scores processes (`/proc/<pid>/oom_score`, adjustable via `oom_score_adj`, favoring large-RSS processes) and **`SIGKILL`s** the victim (`dmesg | grep -i 'killed process'`). Inside containers the same happens at the **cgroup limit** (`memory.max`): the container is OOM-killed (**Kubernetes `OOMKilled`, exit code 137 = 128 + SIGKILL**) even if the host has plenty of RAM.

### 6.5.7 [[Thrashing]] and the Working Set Model

**Thrashing:** the system spends **more time paging than executing**. When processes don't have enough frames for their **active pages**, they fault constantly; each fault blocks the process; CPU utilization **drops**; a naive scheduler sees an idle CPU and **admits more processes**, which steal more frames and cause more faults: a **vicious spiral**.

```mermaid
flowchart TD
    A["Too many processes<br/>(memory overcommitted)"] --> B["Each has fewer frames than its active pages"]
    B --> C["Constant page faults, processes block on disk I/O"]
    C --> D["CPU utilization falls"]
    D --> E["Scheduler/admission control sees idle CPU<br/>and ADMITS MORE processes"]
    E --> A
```

| Degree of multiprogramming | CPU utilization |
|----------------------------|-----------------|
| Rising from low | Rises (more overlap of I/O and compute) |
| Past the **knee** (total working sets exceed RAM) | **Collapses** (thrashing) |

**[[Thrashing|Working Set Model]] (Denning):** the **working set** `WS(t, Δ)` of a process is the set of pages it referenced in its last **Δ** memory references (or time units). `WSS` = its size. If the **sum of all working sets exceeds available frames**, thrashing is imminent, so the OS **suspends** (swaps out) a whole process, freeing its frames for others, and resumes it later. If the sum is below capacity, it can admit more.

**Page Fault Frequency (PFF)** is the practical alternative: monitor each process's fault rate; if it exceeds an **upper bound**, give it more frames; below a **lower bound**, take frames away; if no frames are available, suspend a process.

> [!tip] Real-World Scenario: how thrashing shows up on a Linux server
> **Symptoms:** `vmstat 1` shows large `si`/`so` (swap in/out), `wa` high, `r`/`b` growing, load average climbing while useful throughput collapses; **`/proc/pressure/memory`** (PSI) shows `some`/`full` stalls; SSH becomes unresponsive. **JVM twist:** the garbage collector walks the **entire heap**, so if parts of the heap are swapped out, a GC cycle triggers a storm of **major faults** and pauses balloon from milliseconds to **tens of seconds**. **Mitigations:** right-size heap vs RAM/cgroup limit (leave headroom for metaspace, stacks, direct buffers), **disable or minimize swap** for latency-critical services (`vm.swappiness=1`; Kubernetes historically requires swap off), set cgroup `memory.max`/`memory.high`, fix leaks, reduce concurrency, and alert on PSI and `pgmajfault` rates.

> [!warning] Common Trap
> "Thrashing is caused by too *little* RAM." More precisely it's caused by **memory demand (active working sets) exceeding RAM**, which you can fix by adding RAM **or** lowering concurrency/memory use. Also, thrashing isn't a bug in the page replacement algorithm: **no replacement algorithm can save you** if the working sets don't fit (Chapter 7).

---

## 6.6 Industry Problem Lab

### Case 1: "Container `OOMKilled`, but `-Xmx` is only 60% of the limit"
**RSS = Java heap + Metaspace + code cache + thread stacks + direct/off-heap buffers (Netty, NIO) + GC native structures + glibc malloc arenas.** With 500 threads x 1 MB stacks, plus 1 GB of direct buffers, the cgroup limit is crossed though the *heap* never fills. **Diagnose:** `-XX:NativeMemoryTracking=summary` + `jcmd <pid> VM.native_memory`, `kubectl top`, `cat /sys/fs/cgroup/memory.stat` (`anon`, `file`, `kernel`), `memory.events` (`oom_kill`). **Fix:** `-XX:MaxRAMPercentage` (e.g., 60-70%), cap `-XX:MaxDirectMemorySize`, shrink thread counts/stacks, tune glibc arenas (`MALLOC_ARENA_MAX=2`) or use jemalloc.

### Case 2: "Latency spikes at 3 AM": evicted page cache and major faults
A nightly batch job reads large files and **evicts the hot working set of the service from the page cache**; after the job, the service takes **major faults** re-reading its own files (or swapped anonymous pages). **Diagnose:** `pidstat -r` (majflt/s), `vmstat` (`bi`, `si`), `perf trace -F majfault`, cachestat/`fincore`. **Fix:** isolate workloads (cgroups with `memory.low`/`memory.min` protections), use `posix_fadvise(DONTNEED)`/direct I/O in the batch job, or `mlock` critical data.

### Case 3: "Random multi-hundred-ms stalls on a database": THP compaction
`khugepaged`/direct compaction pauses allocation while defragmenting physical memory into 2 MB blocks. **Diagnose:** `grep thp /proc/vmstat` (`thp_collapse_alloc`, `compact_stall`), `/sys/kernel/mm/transparent_hugepage/`. **Fix:** set THP to `madvise`/`never` (and `defrag` to `never`/`defer`) as the DB vendor recommends; use explicit hugetlbfs pages if wanted.

### Case 4: "Adding threads made it slower" (TLB shootdowns and mmap churn)
A service repeatedly `mmap`/`munmap`s buffers from many threads; each unmap forces **IPIs to every core running the process**. `perf top` shows time in `flush_tlb_*`/`smp_call_function`. **Fix:** reuse buffers/pools (Netty's pooled allocator, arena allocators), avoid returning memory to the OS eagerly (`MALLOC_TRIM_THRESHOLD_`), batch operations.

### Case 5: "`free` says only 200 MB free: is there a leak?"
No: read **`available`**, not `free`. Linux uses idle RAM as **page cache**; it is reclaimed instantly when needed. A true leak shows as **growing RSS/`anon`** (not `Cached`) and rising `MemAvailable` decline over days. Use PSS/USS (`smem`), heap dumps, and `pmap` deltas.

### Case 6: NUMA surprises
On multi-socket servers, memory is **local to a socket**; remote access costs ~1.5-2x more latency and consumes interconnect bandwidth. A thread migrating away from its data, or all memory allocated on node 0 (first-touch policy!), hurts performance. **Tools:** `numactl --hardware`, `numastat -p <pid>`, `numactl --interleave=all` for large heaps (JVM `-XX:+UseNUMA`). Containers pinned to cores should also stay on their memory node (cpuset.mems).

---

## 6.7 FAANG Interview POV

### Q1. "Explain virtual memory. What problems does it solve, and how does an address get translated?" (Core)
**Ideal answer.** Virtual memory gives each process a private, contiguous-looking address space decoupled from physical RAM: it provides **isolation/protection, relocation, the ability to exceed RAM, lazy allocation and sharing**. The CPU emits a **virtual address**; the **MMU** splits it into **page number + offset**, looks up the page number in the **TLB**; on a hit it gets the **frame** immediately; on a miss the **hardware page walker** traverses the **multi-level page table** (4 levels on x86-64, rooted at `CR3`), checks the **present and permission bits**, loads the entry into the TLB, and forms `frame x 4 KB + offset`. If the page isn't present the MMU raises a **page fault** and the **kernel** loads/allocates it (or sends `SIGSEGV`) and the instruction restarts.

### Q2. "Paging vs segmentation? Internal vs external fragmentation?" (Comparison)
**Ideal answer.** Paging uses **fixed-size** pages/frames, is invisible to the programmer, has **no external fragmentation** (only internal waste in the last page) and allows non-contiguous allocation. Segmentation uses **variable-size logical segments** (code, stack, heap), gives natural sharing/protection per segment, but suffers **external fragmentation**. Modern x86-64/ARM64 use a **flat paged model**; segmentation survives for `FS/GS` (TLS). **Internal** fragmentation = waste *inside* an allocated unit; **external** = enough total free memory but no single contiguous hole big enough.

### Q3. "Why multi-level page tables? What is the TLB and why does it matter?" (Under the hood)
**Ideal answer.** A flat table for a 48-bit space would be ~512 GB per process because it must have an entry for every virtual page; multi-level tables **allocate lower levels only for regions in use**, so a sparse process needs a few KB-MB of tables. The cost is a **4-memory-access page walk per translation**, so the **TLB** caches recent translations: with a 99% hit ratio the effective access time is ~105 ns vs 100 ns ideal, but at 90% it's ~141 ns. TLB reach (entries x page size) is why **huge pages** help big heaps; address-space switches need **PCID/ASID** tagging or flushes; and unmapping memory in multi-threaded programs causes **TLB shootdown IPIs**.

### Q4. "What happens on a page fault? Minor vs major?" (Trap)
**Ideal answer.** The MMU can't translate (page not present, or permission violation) and raises an **exception** with `CR2` = faulting address. The kernel checks whether the address is in a **valid VMA** with compatible permissions: if not, **`SIGSEGV`**. If valid, it obtains a frame (reclaiming if needed) and either **zero-fills** (anonymous first touch), **maps an existing page-cache frame**, **copies for CoW** (all **minor**, no disk), or **reads from file/swap** (**major**, blocks and takes ~100 us to ms). It updates the PTE, and the **faulting instruction is re-executed**. A page fault is therefore a *normal* mechanism, not an error; only **invalid** accesses crash, and **major faults** are the performance red flag.

### Q5. "What is copy-on-write and where is it used? What goes wrong?" (Scenario)
**Ideal answer.** Share pages read-only between address spaces and copy on first write. Used in **`fork()`** (cheap process creation), **zero page**, private file mappings, VM page sharing, filesystem snapshots. Problems: the **first write after fork** pays a fault + 4 KB (or 2 MB with THP) copy; a fork-then-write-heavy parent can **double memory** (Redis `BGSAVE`), and `fork()` of a huge process stalls while copying page tables. Mitigate with sharding, disabling THP, and `posix_spawn`/`vfork` when you immediately `exec`.

### Q6. "What is thrashing? How do you detect and prevent it?" (Systems)
**Ideal answer.** Thrashing occurs when the combined **working sets** exceed physical memory, so processes spend most of their time **faulting and waiting on paging I/O** while CPU utilization drops (and a naive scheduler worsens it by admitting more work). **Detect:** high swap in/out (`vmstat si/so`), high `wa`, rising `pgmajfault`, PSI memory pressure, response time collapse. **Prevent/cure:** the **working-set model** or **page-fault-frequency** control (suspend a process to free frames), reduce multiprogramming, add RAM, set cgroup limits, avoid swap for latency-critical services, and fix leaks/oversized heaps. No page replacement algorithm can fix a workload whose working set simply doesn't fit.

### Bonus Rapid-Fire

| Question | One-line answer |
|----------|-----------------|
| Who does address translation: OS or hardware? | **Hardware (MMU)** performs it; the **OS** builds and manages the tables. |
| Page size on x86-64? | 4 KB default; 2 MB and 1 GB huge pages. |
| How many page-table levels on x86-64? | 4 (5 with LA57). |
| Offset bits for 4 KB pages? | 12. |
| Is `malloc` a system call? | Usually no (a library over `brk`/`mmap`); big allocations use `mmap`. |
| Is memory allocated at `malloc` time? | Virtual yes, physical only on first touch (demand paging). |
| What does a `SIGSEGV` mean? | Invalid access: unmapped address or permission violation that the kernel couldn't fix. |
| What is RSS vs VSZ? | Resident physical pages vs reserved virtual size. |
| Kubernetes exit code 137? | SIGKILL, typically the OOM killer or kill after a failed graceful stop. |
| Why does fork() not copy memory? | CoW: it copies page tables and shares frames until a write. |
| What's the 50-percent rule? | First-fit fragmentation: ~0.5N blocks lost per N allocated (~1/3 of memory wasted). |
| TLB vs cache? | TLB caches translations; caches hold data/instructions. |

---

## 6.8 Chapter 6 Cheat Sheet

> [!summary] Key Takeaways
> 1. **Virtual addresses** are translated by the **MMU** using OS-built tables; this yields isolation, relocation, lazy allocation and sharing.
> 2. **Contiguous allocation** suffers fragmentation (internal in fixed partitions; external in dynamic). First/Best/Worst fit trade speed vs holes. **Buddy** and **slab** allocators serve the kernel.
> 3. **Paging:** fixed pages/frames, page table (PTE with P, R/W, U/S, A, D, NX bits), **no external fragmentation**. Multi-level tables (x86-64: 4 levels, 9+9+9+9+12 bits) keep tables small for sparse spaces.
> 4. **TLB** caches translations; EAT = hit x (t_tlb + t_mem) + miss x (walk cost). Locality, huge pages and PCID matter. Shootdowns cost multi-threaded mmap-heavy code.
> 5. **Segmentation** = logical, variable-size, external fragmentation; modern CPUs use flat paging (FS/GS survive).
> 6. **Demand paging:** pages load on first touch. **Minor fault** = no I/O (zero-fill, cache hit, CoW). **Major fault** = disk I/O (slow). Page fault handler **restarts** the instruction. Invalid access = `SIGSEGV`.
> 7. **CoW** makes `fork` cheap but can double memory (Redis). **OOM killer** and **cgroup limits** enforce reality since Linux overcommits.
> 8. **Thrashing** = working sets exceed RAM; fix with working-set/PFF control, less concurrency, more RAM, limits.

```mermaid
flowchart LR
    VA["Virtual address"] --> TLB{"TLB hit?"}
    TLB -- "Yes" --> PA["Physical address"]
    TLB -- "No" --> WALK["Page table walk"] --> P{"Present?"}
    P -- "Yes" --> PA
    P -- "No" --> PF["Page fault"] --> V{"Valid VMA?"}
    V -- "No" --> SEG["SIGSEGV"]
    V -- "Yes: minor" --> FIX1["Zero-fill / map cached / CoW"] --> PA
    V -- "Yes: major" --> FIX2["Disk I/O, block process"] --> PA
```

### Flashcards

What does the MMU do?::Translates virtual to physical addresses on every access and checks permissions, using OS-built page tables.
Internal vs external fragmentation?::Internal: wasted space inside an allocated block. External: free memory is split into holes too small to satisfy a request.
Which fragmentation does paging eliminate?::External (it leaves only internal waste in the last page).
Offset bits for 4 KB pages?::12 bits.
How is a physical address formed in paging?::frame number x page size + offset.
Why multi-level page tables?::To avoid allocating table space for unused regions of a huge sparse address space.
x86-64 paging levels and bit split?::4 levels: 9+9+9+9 index bits + 12-bit offset (48-bit virtual addresses).
What is the TLB?::A small cache of recent virtual-to-physical translations inside the MMU.
What is TLB reach?::Number of TLB entries x page size; huge pages increase it.
Minor vs major page fault?::Minor needs no disk I/O; major reads from disk/swap and blocks the process.
What does the kernel do after resolving a page fault?::Updates the PTE and re-executes the faulting instruction.
Why is fork cheap?::Copy-on-write: share frames read-only, copy a page only on first write.
What is thrashing?::System spends more time paging than executing because working sets exceed physical memory.
Working set WS(t, delta)?::Set of pages referenced in the last delta references/time units.
Why does OOMKilled happen with small -Xmx?::RSS includes metaspace, stacks, direct buffers, code cache and native allocations beyond the heap.

### Self-Check
- [ ] I can translate a virtual address through a page table and a 4-level walk by hand.
- [ ] I can compute EAT with TLB hit/miss ratios and with page-fault rates.
- [ ] I can run First/Best/Worst Fit dry runs and name the fragmentation type.
- [ ] I can narrate a page fault (minor vs major) including `CR2`, VMA check and instruction restart.
- [ ] I can explain CoW, overcommit, OOM killer, THP trade-offs and thrashing with the working-set model.

### Forward Links
- When RAM is full, **which page do we evict?** [[Belady's Anomaly]], [[LRU (Least Recently Used)]] and Clock: Chapter 7.
- The page cache, `mmap` and zero-copy I/O: Chapter 8.
- cgroup memory limits, OOM behavior in containers, PSI: Chapter 9.


---
---

# Chapter 7 - Page Replacement Algorithms and OS Caching
### What gets evicted when RAM is full, why real kernels only approximate LRU, and an O(1) LRU cache in Java

**Chapter goals.** Explain why replacement is needed and how the kernel reclaims memory; hand-simulate FIFO, Optimal, LRU, LFU and Clock on a reference string and count faults; demonstrate and explain [[Belady's Anomaly]] (and why LRU/OPT are immune); describe what Linux actually does (active/inactive lists, kswapd, MGLRU); and implement a production-grade **O(1) LRU cache** in Java with a clear line-by-line defense.

```mermaid
flowchart LR
    A["7.1 Why replacement?<br/>Reclaim in Linux"] --> B["7.2 FIFO, OPT, LRU,<br/>LFU, Clock<br/>dry runs"]
    B --> C["7.3 Belady's anomaly"]
    C --> D["7.4 What real OSes do"]
    D --> E["7.5 Java: O(1) LRU cache"]
    E --> F["7.6 Industry lab"]
    F --> G["7.7 Interview POV"]
```

---

## 7.1 Why Page Replacement Is Needed

### 7.1.1 The Situation

Demand paging (Chapter 6) loads pages on first touch. Eventually **every physical frame is in use**, and a page fault needs a frame. The kernel must **choose a victim page to evict**:

```mermaid
flowchart TD
    PF["Page fault: need a frame"] --> F{"Free frame available?"}
    F -- "Yes" --> USE["Use it"]
    F -- "No" --> V["Run replacement algorithm:<br/>choose VICTIM page"]
    V --> D{"Victim dirty?<br/>(PTE dirty bit)"}
    D -- "Clean" --> DROP["Just drop it<br/>(file-backed can be re-read;<br/>no write needed)"]
    D -- "Dirty" --> WB["Write back first:<br/>file-backed to its file,<br/>anonymous to SWAP"]
    DROP --> INV["Mark victim PTE not present,<br/>invalidate TLB entry"]
    WB --> INV
    INV --> LOAD["Load needed page into the freed frame,<br/>update PTE, restart instruction"]
    USE --> LOAD
```

**Goal:** choose victims so that the **fewest future page faults** occur (a major fault costs 100 microseconds to milliseconds: Chapter 6). We evaluate algorithms on a **reference string** (the sequence of pages a process touches) and count faults for a given number of frames.

> [!info] Under the Hood: what makes eviction cheap or expensive
> - **Clean file-backed page** (code, `mmap`'d or cached file data): **free to evict**, just drop it; it can be re-read from the file.
> - **Dirty file-backed page**: must be **written back** to the file first.
> - **Anonymous page** (heap, stack): has no file; evicting it means writing it to **swap** (if configured), otherwise it **cannot be evicted** and memory pressure ends in the **OOM killer**.
> - The **dirty bit** (set by hardware on writes) and the **accessed/reference bit** (set by hardware on any access; Chapter 6 PTE) are the only information hardware gives the OS for replacement decisions. No hardware timestamps per page exist, which is why exact LRU is impractical (7.4).

### 7.1.2 Allocation and Scope

| Choice | Meaning |
|--------|---------|
| **Global replacement** | A faulting process may take a frame from **any** process. Better throughput, but one process's behavior affects others (Linux does this, bounded by cgroups) |
| **Local replacement** | A process evicts only from **its own** frames. Predictable per-process, but may waste frames |

Frame allocation policies: **equal**, **proportional to size**, or **priority**; each process also needs a **minimum** number of frames (determined by the hardware: the most pages one instruction can touch).

---

## 7.2 The Algorithms (with Step-by-Step Dry Runs)

### The Master Reference String

`7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1` (20 references) with **3 frames**.

### 7.2.1 FIFO (First-In, First-Out)

**Rule:** evict the page that has been **in memory the longest** (a queue). Trivial to implement (one queue/pointer), **ignores usage**: a heavily used page that arrived early is evicted.

### 7.2.2 Optimal (OPT / MIN / Belady's Optimal)

**Rule:** evict the page whose **next use is farthest in the future** (or never). Provably gives the **minimum possible faults**, but requires **knowing the future**, so it's **unimplementable** online and serves as the **theoretical benchmark** (and for offline analysis, e.g., simulating cache traces).

### 7.2.3 [[LRU (Least Recently Used)]]

**Rule:** evict the page **not used for the longest time**: the past approximates the future (**temporal locality**). Performs close to OPT on real workloads. Exact LRU needs per-access bookkeeping (7.4), so OSes approximate it.

### 7.2.4 Combined Dry Run (3 frames)

Frame contents shown as `[slot0, slot1, slot2]`; `F` = fault, `H` = hit; "x out" is the evicted page.

| # | Ref | **FIFO** | **LRU** | **OPT** |
|---|-----|----------|---------|---------|
| 1 | 7 | F `[7,-,-]` | F `[7,-,-]` | F `[7,-,-]` |
| 2 | 0 | F `[7,0,-]` | F `[7,0,-]` | F `[7,0,-]` |
| 3 | 1 | F `[7,0,1]` | F `[7,0,1]` | F `[7,0,1]` |
| 4 | 2 | F `[2,0,1]` (7 out) | F `[2,0,1]` (7 out) | F `[2,0,1]` (7 out: used last, at #18) |
| 5 | 0 | H | H | H |
| 6 | 3 | F `[2,3,1]` (0 out) | F `[2,0,3]` (1 out) | F `[2,0,3]` (1 out: next use #14) |
| 7 | 0 | F `[2,3,0]` (1 out) | H | H |
| 8 | 4 | F `[4,3,0]` (2 out) | F `[4,0,3]` (2 out) | F `[2,4,3]` (0 out: next use #11) |
| 9 | 2 | F `[4,2,0]` (3 out) | F `[4,0,2]` (3 out) | H |
| 10 | 3 | F `[4,2,3]` (0 out) | F `[4,3,2]` (0 out) | H |
| 11 | 0 | F `[0,2,3]` (4 out) | F `[0,3,2]` (4 out) | F `[2,0,3]` (4 out: never used again) |
| 12 | 3 | H | H | H |
| 13 | 2 | H | H | H |
| 14 | 1 | F `[0,1,3]` (2 out) | F `[1,3,2]` (0 out) | F `[2,0,1]` (3 out: never again) |
| 15 | 2 | F `[0,1,2]` (3 out) | H | H |
| 16 | 0 | H | F `[1,0,2]` (3 out) | H |
| 17 | 1 | H | H | H |
| 18 | 7 | F `[7,1,2]` (0 out) | F `[1,0,7]` (2 out) | F `[7,0,1]` (2 out: never again) |
| 19 | 0 | F `[7,0,2]` (1 out) | H | H |
| 20 | 1 | F `[7,0,1]` (2 out) | H | H |
| | **Faults** | **15** | **12** | **9** |

**Reading the result:** OPT = 9 is the floor. LRU (12) is within 33% of OPT; FIFO (15) is 67% worse. **Hit ratios:** FIFO 25%, LRU 40%, OPT 55%.

**How to run LRU by hand (fast method):** at each fault, look **backward** from the current position; evict the resident page whose most recent use is **farthest in the past**. **How to run OPT by hand:** look **forward**; evict the page whose next use is farthest ahead (or never).

### 7.2.5 [[Belady's Anomaly]] (FIFO Can Get Worse With More Memory)

Intuition says more frames means fewer faults. **FIFO violates this.** Reference string: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`.

| Frames | FIFO faults | Trace summary |
|--------|-------------|---------------|
| **3** | **9** | F:1,2,3,4,1,2,5, H:1,2, F:3,4, H:5 |
| **4** | **10** | F:1,2,3,4, H:1,2, F:5,1,2,3,4,5 |

(3 frames: load 1,2,3; 4 evicts 1; 1 evicts 2; 2 evicts 3; 5 evicts 4; refs 1,2 hit; 3 evicts 1; 4 evicts 2; 5 hits. With 4 frames: after the initial 4 faults and two hits, 5 evicts 1, then each next reference (1,2,3,4,5) evicts the page needed *next*, producing six more faults.)

**Why it happens:** FIFO's resident set with `n+1` frames is **not necessarily a superset** of its resident set with `n` frames, so extra frames can change *which* pages are evicted for the worse.

**Why LRU and OPT are immune:** they are **stack algorithms**: they satisfy the **inclusion property**: the set of pages in memory with `n` frames is always a **subset** of the set with `n+1` frames. So adding frames can **never** increase faults.

> [!quote] Interview Gold
> "Belady's anomaly = more frames, more faults. Occurs in **FIFO** (and some non-stack algorithms); **not** in **LRU or OPT**, because they are **stack algorithms** with the **inclusion property**." Give the `1 2 3 4 1 2 5 1 2 3 4 5` example: **9 faults with 3 frames, 10 with 4**.

### 7.2.6 LFU (Least Frequently Used)

**Rule:** keep a **reference count** per page; evict the **lowest count** (ties: FIFO/LRU). Idea: frequently used pages are valuable.

**Weakness:** **frequency without recency**. A page that was hot long ago keeps a huge count and **never leaves**, while the pages that are hot *now* have low counts and get evicted over and over. Dry run (3 frames, string `1,1,1,2,2,3,4,3,4,3,4`; counts restart when a page is reloaded):

| Ref | Action | Frames (page:count) |
|-----|--------|---------------------|
| 1 | F | 1:1 |
| 1, 1 | H, H | 1:3 |
| 2 | F | 1:3, 2:1 |
| 2 | H | 1:3, 2:2 |
| 3 | F | 1:3, 2:2, 3:1 |
| 4 | F, evict lowest = 3 | 1:3, 2:2, 4:1 |
| 3 | F, evict lowest = 4 | 1:3, 2:2, 3:1 |
| 4 | F, evict 3 | 1:3, 2:2, 4:1 |
| 3 | F, evict 4 | 1:3, 2:2, 3:1 |
| 4 | F, evict 3 | 1:3, 2:2, 4:1 |

LFU: **8 faults in 11 references**, with the *stale* pages 1 and 2 squatting forever. **LRU on the same string: 4 faults** (it evicts 1, then keeps 3 and 4 resident). Remedies: **aging/decay** of counts, windowed frequency, or hybrids (**TinyLFU**, **ARC**, **LRU-K**).

### 7.2.7 Clock / Second-Chance: What Real OSes Approximate

**Problem:** exact LRU would require updating a timestamp or list **on every memory access**: impossible in software (the CPU accesses memory billions of times a second without involving the OS). Hardware gives only the **accessed (reference) bit**.

**Second-Chance (Clock) algorithm:**
- Arrange resident frames in a **circular list** with a **clock hand**; each frame has a **reference bit** (hardware sets it to 1 on access).
- To find a victim, **advance the hand**: if `ref == 1`, **clear it to 0** (give a second chance) and move on; if `ref == 0`, **evict this page**.
- A page referenced since the hand last passed survives; a page not referenced for a full sweep is evicted. Worst case (all bits 1) it degrades to FIFO after one sweep.

```mermaid
flowchart TD
    S["Need a victim: hand points at frame"] --> Q{"Reference bit of this page?"}
    Q -- "1 (recently used)" --> C["Clear bit to 0<br/>(second chance)"] --> N["Advance hand"] --> Q
    Q -- "0 (not used since last pass)" --> E["EVICT this page<br/>load new page here,<br/>set its ref bit, advance hand"]
```

**Dry run** (3 frames, reference string `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`; notation `page:refbit`; new/loaded pages and hits set the bit to 1; hand advances after a load):

| Ref | Result | Frames `[slot0, slot1, slot2]` | Hand after |
|-----|--------|--------------------------------|-----------|
| 1 | F | `[1:1, -, -]` | 1 |
| 2 | F | `[1:1, 2:1, -]` | 2 |
| 3 | F | `[1:1, 2:1, 3:1]` | 0 |
| 4 | F: sweep clears 1, 2, 3 bits, then evicts 1 (bit now 0) | `[4:1, 2:0, 3:0]` | 1 |
| 1 | F: slot1 (2) has bit 0 → evict 2 | `[4:1, 1:1, 3:0]` | 2 |
| 2 | F: slot2 (3) has bit 0 → evict 3 | `[4:1, 1:1, 2:1]` | 0 |
| 5 | F: sweep clears 4, 1, 2 bits, evicts 4 | `[5:1, 1:0, 2:0]` | 1 |
| 1 | H: set bit | `[5:1, 1:1, 2:0]` | 1 |
| 2 | H: set bit | `[5:1, 1:1, 2:1]` | 1 |
| 3 | F: sweep clears 1, 2, 5, evicts 1 (hand starts at slot1) | `[5:0, 3:1, 2:0]` | 2 |
| 4 | F: slot2 (2) has bit 0 → evict 2 | `[5:0, 3:1, 4:1]` | 0 |
| 5 | H | `[5:1, 3:1, 4:1]` | 0 |

**9 faults** (equal to FIFO here, but unlike FIFO it protects recently used pages like `1` and `2` after hits). **Enhanced Clock (NRU-like)** uses the pair `(reference, dirty)`: prefer evicting `(0,0)` (not recently used, clean: cheapest) over `(0,1)` (needs write-back), then `(1,0)`, then `(1,1)`.

### 7.2.8 Algorithm Comparison

| Algorithm | Evicts | Implementation cost | Belady's anomaly? | Quality | Where used |
|-----------|--------|--------------------|-------------------|---------|------------|
| **FIFO** | Oldest loaded | Trivial queue | **Yes** | Poor | Simple/embedded; teaching |
| **OPT** | Farthest next use | **Impossible** (needs future) | No | **Optimal** | Offline benchmark/analysis |
| **LRU** | Least recently used | Exact: costly (list/timestamps per access) | No (stack alg.) | Very good | Caches in software (this chapter's Java code), approximated in kernels |
| **LFU** | Lowest access count | Counters + heap/lists | Not stack-guaranteed | Fails on shifting patterns | Variants in Redis, **Caffeine (TinyLFU)** |
| **Clock / 2nd chance** | Unreferenced since last sweep | **Cheap**: 1 bit/page + hand | Possible degeneration to FIFO | Good LRU approximation | **Basis of real OS paging** (BSD, Linux's approximations, Windows working-set trimming) |
| **NRU / Aging** | By ref/dirty class or shifted history | Cheap | No/depends | Fair | Teaching, hardware-limited systems |

---

## 7.3 What Real Operating Systems Actually Do (Linux)

### 7.3.1 Background Reclaim: `kswapd` and Watermarks

Linux does **not** wait until memory is zero. Each memory zone has **watermarks**: `min`, `low`, `high`.

```mermaid
flowchart LR
    A["Free memory above HIGH watermark"] --> OK["Healthy: kswapd sleeps"]
    B["Free drops below LOW watermark"] --> K["kswapd wakes:<br/>reclaims pages in background"]
    C["Free drops below MIN watermark"] --> DR["DIRECT RECLAIM:<br/>the allocating thread itself must reclaim<br/>(application latency spike!)"]
    DR --> OOM["Reclaim fails repeatedly:<br/>OOM killer"]
```

- **kswapd** reclaims in the background until free memory is back above `high`: invisible to applications when it keeps up.
- **Direct reclaim**: if allocations outrun kswapd, the **faulting/allocating thread stalls** while it reclaims or writes pages: a classic cause of **tail latency**. Watch `allocstall*` and `pgscan_direct` in `/proc/vmstat`; PSI (`/proc/pressure/memory`).
- Tuning: `vm.min_free_kbytes` (larger reserve, earlier reclaim), `vm.swappiness`, `vm.vfs_cache_pressure`, cgroup `memory.high`.

### 7.3.2 Approximating LRU: Active / Inactive Lists

Classic Linux (2.6 to 5.x) keeps **two LRU lists per type** (anonymous and file-backed): **active** and **inactive**.

```mermaid
flowchart LR
    NEW["New page (first access)"] --> IN["INACTIVE list<br/>(eviction candidates at the tail)"]
    IN -- "Referenced again<br/>(ref bit seen, 2nd chance)" --> ACT["ACTIVE list<br/>(hot pages)"]
    ACT -- "Not referenced, list rebalanced" --> IN
    IN -- "Tail, ref bit clear" --> EV["EVICT: drop if clean,<br/>write back if dirty, swap if anonymous"]
```

A page must be **accessed twice** to be promoted to *active*: this makes the policy **scan-resistant** (a one-time sequential read, like `cat bigfile > /dev/null`, only churns the inactive list). It's a **second-chance / 2Q-style** design using the hardware accessed bit and `mark_page_accessed()` for file I/O. The **kernel decides between anon and file pages** using `vm.swappiness` (0-200 in recent kernels; low values prefer dropping page cache over swapping anonymous memory).

**Modern Linux (6.1+) adds MGLRU (Multi-Gen LRU):** several **generations** instead of two lists, with better aging using page-table scanning: significantly fewer wasted evictions and lower CPU use on large systems (adopted by Android and ChromeOS, Google fleets). Also **workingset detection (refault distance)** tracks recently evicted pages (shadow entries) to detect when a page was evicted too soon and should be active when it returns.

### 7.3.3 The Page Cache and Dirty Page Writeback

File I/O goes through the **page cache** (Chapter 1's `read()` sequence): reads populate it; writes mark pages **dirty** and return immediately (**write-back caching**); background flusher threads write them to disk when `dirty_background_ratio` is exceeded or pages age past `dirty_expire_centisecs`; if dirty pages exceed `dirty_ratio`, **writers are throttled** (they block). `fsync()` forces write-out to stable storage (what databases rely on for durability).

> [!warning] Common Trap
> "`write()` returned, so my data is on disk." **No**: it's in the page cache. Durability needs `fsync`/`fdatasync`/`O_SYNC`/`O_DSYNC`, and power loss before write-back loses data. This is why databases use **write-ahead logs with `fsync`** (Chapter 8) and why `fsync` latency matters so much.

### 7.3.4 OS Cache Hierarchy at a Glance

| Cache | What it holds | Evicted by |
|-------|---------------|-----------|
| **CPU caches (L1-L3)** | Cache lines of data/instructions | Hardware (pseudo-LRU) |
| **TLB** | Address translations | Hardware |
| **Page cache** | File data pages (the biggest consumer of "free" RAM) | LRU approximation (active/inactive/MGLRU) |
| **Dentry / inode caches** | Directory entries, inode metadata (Chapter 8) | Shrinkers under pressure |
| **Application caches** | Redis keys, Caffeine entries, DB buffer pool | Algorithm of the app (LRU/LFU/TinyLFU...) |
| **CDN / HTTP caches** | Objects | TTL + LRU (your HLD vault) |

---

## 7.4 Why Exact LRU Is Impractical in an OS

An exact LRU needs the **order of recent use of all pages**, updated on **every memory reference**:
- **Counter/timestamp per page**: hardware would write the clock into the PTE on each access, and the OS scans for the minimum: no such hardware exists, and scanning millions of pages is too slow.
- **Stack/list of page numbers**: move the page to the top on every reference: needs a **memory-access-speed pointer update** (6 pointers) per reference: impossible in software.

So the OS uses the **reference bit** (set by hardware for free) and **periodically samples/clears** it: that is **Clock/second-chance/aging**. A **software cache** (an in-process cache) *does* see every `get`/`put` call, so exact **O(1) LRU** is feasible there: next section.

---

## 7.5 Java: Production-Grade O(1) LRU Cache

### 7.5.1 Design

**Requirements:** `get(key)` and `put(key, value)` in **O(1)**; capacity bounded; evict the **least recently used** entry when full.

**Why a HashMap alone is not enough:** it gives O(1) lookup but no recency order. **Why a list alone is not enough:** it can keep recency order but lookup is O(n). **Combine them:**
- **HashMap<K, Node>**: O(1) key to node.
- **Doubly linked list**: order from **most recently used (MRU) at the head** to **least recently used (LRU) at the tail**; with a node pointer, we can **unlink in O(1)** (needs `prev` pointer, hence *doubly* linked) and re-insert at the head in O(1).

```mermaid
flowchart LR
    subgraph MAP["HashMap: key to Node"]
        direction TB
        K1["key 3"] --> N3
        K2["key 1"] --> N1
        K3["key 4"] --> N4
    end
    subgraph LIST["Doubly linked list (MRU to LRU)"]
        direction LR
        H["HEAD (sentinel)"] <--> N3["Node 3"] <--> N1["Node 1"] <--> N4["Node 4"] <--> T["TAIL (sentinel)"]
    end
    G["get(1): look up Node 1 in the map,<br/>unlink it, re-insert after HEAD"] -.-> N1
    E["Eviction when full:<br/>remove the node just before TAIL (Node 4),<br/>and remove its key from the map"] -.-> N4
```

### 7.5.2 Implementation

```java
import java.util.HashMap;
import java.util.Map;

/**
 * Thread-safe LRU cache with O(1) get and put.
 * Structure: HashMap<K, Node> for lookup + doubly linked list for recency order.
 * HEAD.next = most recently used, TAIL.prev = least recently used.
 */
public class LRUCache<K, V> {

    private static final class Node<K, V> {
        final K key;            // needed so eviction can remove the map entry
        V value;
        Node<K, V> prev, next;

        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }

    private final int capacity;
    private final Map<K, Node<K, V>> map;
    private final Node<K, V> head;   // sentinel on the MRU side
    private final Node<K, V> tail;   // sentinel on the LRU side

    public LRUCache(int capacity) {
        if (capacity <= 0) {
            throw new IllegalArgumentException("capacity must be positive");
        }
        this.capacity = capacity;
        this.map = new HashMap<>((int) (capacity / 0.75f) + 1);  // avoid rehashing
        this.head = new Node<>(null, null);
        this.tail = new Node<>(null, null);
        head.next = tail;        // empty list: HEAD <-> TAIL
        tail.prev = head;
    }

    /** Returns the value or null; a hit makes the entry most recently used. */
    public synchronized V get(K key) {
        Node<K, V> node = map.get(key);
        if (node == null) {
            return null;                       // cache miss
        }
        moveToFront(node);                     // mark as most recently used
        return node.value;
    }

    /** Inserts or updates; evicts the least recently used entry if over capacity. */
    public synchronized void put(K key, V value) {
        Node<K, V> node = map.get(key);
        if (node != null) {                    // update existing key
            node.value = value;
            moveToFront(node);
            return;
        }
        if (map.size() == capacity) {          // full: evict LRU (node before TAIL)
            Node<K, V> lru = tail.prev;
            unlink(lru);
            map.remove(lru.key);
        }
        Node<K, V> fresh = new Node<>(key, value);
        map.put(key, fresh);
        linkAtFront(fresh);
    }

    public synchronized int size() {
        return map.size();
    }

    // ----- O(1) doubly-linked-list primitives (sentinels remove all null checks) -----

    private void linkAtFront(Node<K, V> n) {
        n.prev = head;
        n.next = head.next;
        head.next.prev = n;
        head.next = n;
    }

    private void unlink(Node<K, V> n) {
        n.prev.next = n.next;
        n.next.prev = n.prev;
        n.prev = null;                         // help GC and catch misuse
        n.next = null;
    }

    private void moveToFront(Node<K, V> n) {
        unlink(n);
        linkAtFront(n);
    }
}
```

**Demo and expected output**

```java
public class LRUDemo {
    public static void main(String[] args) {
        LRUCache<Integer, String> cache = new LRUCache<>(2);
        cache.put(1, "A");                        // list: [1]
        cache.put(2, "B");                        // list: [2, 1]
        System.out.println(cache.get(1));         // A      list: [1, 2]  (1 is now MRU)
        cache.put(3, "C");                        // full: evicts 2 (LRU)   list: [3, 1]
        System.out.println(cache.get(2));         // null   (evicted)
        cache.put(4, "D");                        // full: evicts 1 (LRU)   list: [4, 3]
        System.out.println(cache.get(1));         // null
        System.out.println(cache.get(3));         // C      list: [3, 4]
        System.out.println(cache.get(4));         // D      list: [4, 3]
    }
}
```

### 7.5.3 Line-by-Line Walkthrough

1. **`Node` stores `key` as well as `value`.** When we evict the tail node, we only have the *node*; we need its **key to remove the entry from the map**. Forgetting this is the #1 interview bug.
2. **`map: key -> Node`** (not key to value): `get` must find the *node* in O(1) to move it; mapping straight to values would leave no way to reach the node.
3. **Two sentinel nodes (`head`, `tail`)** guarantee that every real node always has a non-null `prev` and `next`, so insert/unlink need **no `if (prev == null)` special cases** (empty list, single element, head/tail removal all use identical code). The LRU victim is simply `tail.prev`.
4. **`get`:** one hash lookup (O(1) average); on a hit, `moveToFront` = `unlink` (4 pointer writes) + `linkAtFront` (4 pointer writes): O(1). Reading **mutates recency**, which is why `get` needs the lock too.
5. **`put` (update path):** replace the value, mark as most recent.
6. **`put` (insert path):** if `map.size() == capacity`, evict `tail.prev` **before** inserting (so size never exceeds capacity): unlink from the list, remove from the map by its key. Then create the node, register it, and link it at the front.
7. **Why doubly linked?** `unlink` of an arbitrary node needs its predecessor's `next` pointer; with a singly linked list finding the predecessor is O(n). The `prev` pointer makes removal O(1).
8. **`synchronized`** on all public methods makes the cache **thread-safe**, because both structures must change **together atomically** (a map entry without its list node, or vice versa, would corrupt the cache). Complexity: **O(1) time** for both operations and **O(capacity) space**.
9. `new HashMap<>((int)(capacity / 0.75f) + 1)` pre-sizes the table for the default load factor so it **never rehashes** while filling to capacity.

### 7.5.4 The One-Liner You Should Also Know: `LinkedHashMap`

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class SimpleLRU<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public SimpleLRU(int capacity) {
        super(16, 0.75f, true);              // true = ACCESS order (not insertion order)
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;            // evict the eldest (LRU) after each put
    }
}
// Thread-safe wrapper (get() is a structural change in access-order mode):
// Map<K,V> cache = Collections.synchronizedMap(new SimpleLRU<>(100));
```

`LinkedHashMap` **is** exactly "hash map + doubly linked list" inside the JDK. In an interview, **write the manual version when asked to implement LRU** (they want to see the data structure), then **mention `LinkedHashMap` as the idiomatic shortcut**.

### 7.5.5 From Interview Code to Production

| Concern | What the interview version lacks | Production answer |
|---------|----------------------------------|-------------------|
| **Concurrency** | One global lock serializes all readers (even `get` mutates the list) | **Caffeine**: reads are recorded in lock-free buffers and **applied asynchronously**, with striped/segmented structures. Or shard the cache into N independent LRUs by `hash(key) % N` |
| **Eviction quality** | Pure LRU is vulnerable to **scan pollution** (one pass of cold keys flushes the hot set) | **Window TinyLFU** (Caffeine), **2Q**, **ARC**, **LRU-K**, InnoDB's **midpoint insertion** |
| **Expiration** | None | TTL / time-to-idle, refresh-ahead |
| **Sizing** | Entry count only | Weight-based (bytes), memory-aware |
| **Stampede** | Concurrent misses all hit the backend | **Single-flight / `computeIfAbsent`**, `LoadingCache`, request coalescing |
| **Observability** | None | Hit ratio, eviction count, load time (Caffeine `recordStats()`) |
| **Memory** | Strong refs may retain garbage; unbounded growth is a leak | Bounded capacity, `SoftReference`s rarely (GC-dependent), off-heap caches |

> [!tip] Common follow-ups to the LRU question
> **"Make it LFU in O(1)"**: two hash maps (`key -> (value, freq)` and `freq -> doubly linked list of keys in LRU order`) plus a `minFreq` variable; on access move the key from list `f` to list `f+1`, and update `minFreq` if list `f` empties; evict from the `minFreq` list's tail. **"Add TTL"**: store an expiry timestamp per node and check on access (lazy) plus a background sweep or a hierarchical timing wheel. **"Distributed LRU?"**: eviction is local per node (Redis `allkeys-lru` approximates LRU by **sampling** 5 random keys rather than keeping a full list, saving memory); consistent hashing for sharding is the HLD discussion.

---

## 7.6 Industry Problem Lab

### Case 1: "The nightly backup made the site slow in the morning" (scan pollution)
A full-table scan, log rotation, or backup reads gigabytes of **cold data once**, pushing the hot working set out of the page cache (or the database buffer pool). Morning traffic then hits **major faults/disk reads**. **Defenses:** InnoDB's **midpoint insertion** (new pages enter the middle "old" sublist and are promoted only on a later access, `innodb_old_blocks_pct`), Linux's two-touch active/inactive promotion, **`posix_fadvise(POSIX_FADV_DONTNEED)`** / `O_DIRECT` in backup tools, `nocache`/`ionice`, running the job in a **memory-limited cgroup**, and TinyLFU-style admission in app caches.

### Case 2: Write stalls from dirty page writeback
A service writes logs/segments quickly; dirty pages exceed `dirty_ratio`, so **`write()` calls block** until the disk catches up: random seconds-long stalls, then recovery. **Diagnose:** `grep -E 'Dirty|Writeback' /proc/meminfo`, `iostat -x`, `/proc/pressure/io`. **Fix:** smooth writeback (lower `dirty_background_bytes` to start flushing early; set `dirty_bytes` explicitly instead of percentages on large-RAM hosts), faster storage, rate-limit writers, use `sync_file_range`/periodic `fdatasync` (Kafka and databases batch flushes deliberately).

### Case 3: Direct reclaim latency spikes
Memory is nearly full of page cache + a growing heap; allocations dip below the `min` watermark, so **application threads stall in direct reclaim**. **Diagnose:** `allocstall` and `pgscan_direct` rising in `/proc/vmstat`; PSI `memory some avg10`; `perf trace`/`bpftrace` on `mm_vmscan_direct_reclaim_*`. **Fix:** raise `vm.min_free_kbytes` modestly (and `watermark_scale_factor`), reduce memory footprint, set cgroup `memory.high` below `max`, avoid unbounded caches.

### Case 4: Redis eviction misconfiguration
`maxmemory-policy noeviction` (default in many setups) makes writes **fail with OOM errors** at the limit; `allkeys-lru` / `allkeys-lfu` evict (approximated by sampling: `maxmemory-samples`), `volatile-*` evict only keys with TTL (can still fail if none has TTL). Choose by access pattern: **LRU** for recency-biased, **LFU** (Morris counter with decay) for popularity-biased. Remember OS-level effects (Chapter 6): `fork()` for persistence, THP and swap interplay.

### Case 5: Kafka and the page cache
Kafka deliberately **does not cache messages in the JVM heap**; it relies on the **OS page cache** (and `sendfile` zero-copy: Chapter 8): recently written segments are served from RAM at memory speed. Giving the JVM a huge heap **steals RAM from the page cache** and increases GC time. Typical guidance: a modest heap (6 to 8 GB) and leave the rest of RAM to the OS. Cold consumers reading old segments cause **cache churn**, which can hurt producers sharing the broker.

### Case 6: Unbounded in-process cache (a `HashMap` "cache")
A static `HashMap` used as a cache without eviction grows until the **old generation fills**, GC thrashes, then **`OutOfMemoryError`**. **Fix:** bounded cache with eviction (Caffeine `maximumSize`/`maximumWeight`, expiry), metrics on size and hit ratio, and load tests with realistic key cardinality.

---

## 7.7 FAANG Interview POV

### Q1. "Compare FIFO, LRU and Optimal page replacement. How would you evaluate them?" (Conceptual + computation)
**Ideal answer.** Evaluate by **number of page faults on a reference string** for a given number of frames. **FIFO** evicts the oldest-loaded page (simple, ignores recency, can suffer Belady's anomaly). **LRU** evicts the page unused the longest (exploits temporal locality, a stack algorithm, close to optimal in practice) but exact LRU is costly. **OPT** evicts the page whose next use is farthest away: minimal faults but needs the future, so it's a benchmark. On the standard string `7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 1 7 0 1` with 3 frames the counts are **FIFO 15, LRU 12, OPT 9**.

### Q2. "What is Belady's anomaly? Which algorithms suffer, and why are others immune?" (Trap)
**Ideal answer.** Belady's anomaly is when **adding more frames increases page faults**. It occurs with **FIFO** (e.g., `1 2 3 4 1 2 5 1 2 3 4 5`: **9 faults at 3 frames, 10 at 4**). **LRU and OPT are stack algorithms**: the pages resident with `n` frames are always a subset of those with `n+1`, so more memory can never hurt (**inclusion property**). Clock/second-chance can degrade toward FIFO and so doesn't carry the formal guarantee.

### Q3. "Why doesn't Linux implement true LRU? What does it do instead?" (Under the hood)
**Ideal answer.** True LRU would require recording an access order on **every memory reference**, but the OS isn't invoked on ordinary loads/stores and the hardware offers only a **one-bit accessed flag** per page. So Linux approximates LRU: it **samples and clears the accessed bit** and maintains **active/inactive lists** (a page needs two touches to become active, which is scan-resistant, plus second-chance on the inactive tail); newer kernels use **MGLRU** (multiple generations) and **refault-distance workingset detection**. Reclaim is done in the background by **`kswapd`** between watermarks, and by the **allocating thread (direct reclaim)** when memory is critically low, which is a latency hazard. Clean file pages are dropped; dirty ones are written back; anonymous pages need swap or else risk the OOM killer.

### Q4. "Implement an LRU cache with O(1) get and put." (Coding)
**Ideal answer.** Describe **HashMap + doubly linked list with head/tail sentinels**; `get` = map lookup + move node to front; `put` = update-and-move or insert-at-front, evicting `tail.prev` and **removing its key from the map** when at capacity. State **O(1)** time and **O(n)** space; explain *why doubly linked* (O(1) unlink) and *why nodes store the key*. Make it thread-safe with a lock (note even `get` mutates), mention `LinkedHashMap(accessOrder=true)` + `removeEldestEntry`, and for production **Caffeine (Window TinyLFU, async maintenance)**. Offer the LFU extension if asked. (Write the code from section 7.5 cleanly; hand-trace the demo.)

### Q5. "Your cache's hit ratio collapses whenever a batch job scans the whole dataset. Why, and what do you change?" (Scenario)
**Ideal answer.** **Scan pollution**: a one-pass sequential scan inserts huge numbers of cold items that, under plain LRU, push out the entire hot set. Fix with **scan-resistant policies**: **2Q / segmented LRU** (a probationary segment so one-time items never reach the protected segment), **LRU-K**, **ARC**, **TinyLFU admission** (admit a new key only if its estimated frequency beats the victim's), or **midpoint insertion** (InnoDB). Operationally: isolate the batch job (separate cache/cgroup/replica), bypass the cache (`O_DIRECT`, `fadvise DONTNEED`, a `bypass` flag), or rate-limit it.

### Q6. "A container is at its memory limit. What does Linux do before OOM-killing?" (Systems integration)
**Ideal answer.** At the cgroup limit (`memory.max`; reclaim starts earlier at `memory.high`) the kernel first **reclaims within that cgroup**: drops **clean page-cache pages** (cheap), **writes back dirty pages**, and **swaps anonymous pages** if swap is allowed. Allocating threads stall in **direct reclaim** (latency!). If it can't free enough, the **cgroup OOM killer** SIGKILLs a process (Kubernetes `OOMKilled`, exit 137). So the symptom order is: rising page-cache evictions and `pgmajfault`, PSI memory pressure and tail latency, then kill. The fix is correct sizing (heap + off-heap + stacks + page-cache needs), not just a bigger heap.

### Bonus Rapid-Fire

| Question | One-line answer |
|----------|-----------------|
| Which algorithm has the fewest faults? | OPT (but unimplementable). |
| Which suffers Belady's anomaly? | FIFO. |
| What are stack algorithms? | Those with the inclusion property (LRU, OPT): more frames never increase faults. |
| What does Clock use? | A circular list, a hand, and the hardware reference bit. |
| Cost of evicting a clean file page? | ~Zero: just drop it. |
| What must happen to a dirty page before eviction? | Write it back (file or swap). |
| What is a "victim page"? | The page chosen for replacement. |
| What triggers direct reclaim? | Free memory falling below the min watermark during an allocation. |
| Why does LRU fail on scans? | Sequential one-time pages flush the hot working set (scan pollution). |
| Data structure for O(1) LRU? | HashMap + doubly linked list. |
| Does `LinkedHashMap` give LRU? | Yes with `accessOrder=true` and `removeEldestEntry`. |
| What's the Caffeine eviction policy? | Window TinyLFU. |

---

## 7.8 Chapter 7 Cheat Sheet

> [!summary] Key Takeaways
> 1. When no frame is free, the kernel **picks a victim**; clean pages are dropped, dirty ones written back (anonymous to swap). Goal: minimize future **major faults**.
> 2. **Master string results (3 frames): FIFO 15, LRU 12, OPT 9.** **LFU** ignores recency and can stall on shifting patterns.
> 3. **Belady's anomaly:** FIFO with `1 2 3 4 1 2 5 1 2 3 4 5` gives 9 faults (3 frames) vs 10 (4 frames). **LRU/OPT are stack algorithms** and immune.
> 4. **Clock/second-chance** approximates LRU cheaply using the **hardware reference bit**; **Linux** uses active/inactive lists (now **MGLRU**), `kswapd` background reclaim, **direct reclaim** when critical.
> 5. **O(1) LRU = HashMap + doubly linked list + sentinels**; node stores key; evict `tail.prev`; lock around both structures; know `LinkedHashMap` and Caffeine.
> 6. **Scan pollution** is the classic LRU weakness: use 2Q/TinyLFU/midpoint insertion; isolate batch scans.
> 7. `write()` is not durable until `fsync`; dirty page throttling causes write stalls.

```mermaid
flowchart TD
    Q{"Which replacement idea?"} -->|"Benchmark only"| O["OPT"]
    Q -->|"Simple, no hardware support"| F["FIFO (beware Belady)"]
    Q -->|"Exact recency, software cache"| L["LRU: HashMap + DLL"]
    Q -->|"OS with only a reference bit"| C["Clock / second chance"]
    Q -->|"Scan-heavy or skewed popularity"| T["2Q / ARC / TinyLFU / midpoint insertion"]
```

### Flashcards

Fault counts on the master string with 3 frames?::FIFO 15, LRU 12, OPT 9.
What does OPT evict?::The page whose next use is farthest in the future (or never).
What is Belady's anomaly?::More frames causing more page faults (seen in FIFO).
Why are LRU and OPT immune to Belady's anomaly?::They are stack algorithms: pages in memory with n frames are always a subset of those with n+1.
FIFO example for Belady?::1 2 3 4 1 2 5 1 2 3 4 5: 9 faults with 3 frames, 10 with 4.
What does Clock use to approximate LRU?::The hardware reference bit and a circular hand that gives second chances.
Why can't an OS implement exact LRU?::It would need updating recency on every memory reference, but hardware only provides an accessed bit.
Cheapest page to evict?::A clean page (just drop it); dirty pages need write-back, anonymous pages need swap.
What is direct reclaim?::The allocating thread itself reclaims memory when free pages drop below the min watermark, causing latency spikes.
Data structures for an O(1) LRU cache?::HashMap from key to node plus a doubly linked list ordered by recency.
Why must LRU nodes store the key?::To remove the map entry when evicting the tail node.
What is scan pollution?::A one-time sequential access flushing the hot working set from an LRU cache.
Why is LFU weak?::Old high-frequency items stay forever while currently hot items are evicted (no recency).
Caffeine's policy?::Window TinyLFU with asynchronous maintenance.

### Self-Check
- [ ] I can hand-run FIFO, LRU, OPT and Clock on a reference string and get 15 / 12 / 9 on the master string.
- [ ] I can demonstrate Belady's anomaly and explain the stack-algorithm property.
- [ ] I can explain Linux reclaim: watermarks, kswapd, direct reclaim, active/inactive lists, MGLRU, writeback.
- [ ] I can write the O(1) LRU cache from scratch and justify every design choice.
- [ ] I can name scan-resistant alternatives and production concerns (concurrency, TTL, stampede).

### Forward Links
- The page cache is the bridge to **file systems, `fsync`, `mmap`, `sendfile`**: Chapter 8.
- Memory pressure, PSI and cgroup memory control: Chapter 9 ([[cgroups]]).
- Distributed caching, consistent hashing and eviction policy at scale belong in your HLD vault.


---
---

# Chapter 8 - File Systems, Disk Scheduling and I/O Models
### How bytes reach disk and network, and why epoll and zero-copy let one server handle a million sockets

**Chapter goals.** Explain the on-disk anatomy of a file system (superblock, inodes, data blocks, directories) and the three-table file-descriptor model; contrast hard and soft links; describe how journaling gives crash consistency; compute disk-scheduling head movement for FCFS, SSTF, SCAN, C-SCAN, LOOK and C-LOOK and explain why SSDs change the game; compare the five Unix I/O models (blocking, non-blocking, `select`/`poll`/`epoll`, `io_uring`) with a working Java NIO server; and explain DMA and zero-copy (`sendfile`) as used by Kafka and Nginx.

```mermaid
flowchart LR
    A["8.1 File system<br/>Inodes, links,<br/>journaling"] --> B["8.2 Disk scheduling<br/>HDD vs SSD"]
    B --> C["8.3 I/O models<br/>blocking to epoll<br/>to io_uring"]
    C --> D["8.4 DMA and<br/>zero-copy"]
    D --> E["8.5 Industry lab"]
    E --> F["8.6 Interview POV"]
```

---

## 8.1 File System Architecture

### 8.1.1 Why File Systems Exist and the Layers Involved

A raw disk is just a huge array of numbered **blocks** (sectors of 512 B or 4 KB). Humans and programs want **named, hierarchical, persistent, protected files**. The **file system (FS)** is the kernel layer that provides that abstraction on top of blocks.

```mermaid
flowchart TB
    APP["Application: open, read, write, fsync"] --> SC["System call interface"]
    SC --> VFS["VFS (Virtual File System)<br/>common API: inode, dentry, file objects<br/>dentry cache and inode cache"]
    VFS --> FS1["ext4"]
    VFS --> FS2["XFS"]
    VFS --> FS3["Btrfs / ZFS"]
    VFS --> FS4["tmpfs / procfs / overlayfs / NFS"]
    FS1 --> PC["Page cache (Chapter 7)"]
    FS2 --> PC
    PC --> BL["Block layer: I/O scheduler, request merging, blk-mq"]
    BL --> DRV["Device driver (NVMe, SCSI, virtio-blk)"]
    DRV --> DEV["Disk / SSD (DMA)"]
```

The **VFS** is why `read()` works identically on ext4, NFS, and `/proc`: every file system implements the same interface. It is also how Docker's **overlayfs** can stack layers.

### 8.1.2 On-Disk Layout (ext-style)

```mermaid
flowchart LR
    subgraph DISK["One partition / volume"]
        direction LR
        B["Boot block"] --- SB["SUPERBLOCK<br/>FS metadata: block size,<br/>block/inode counts, state flags"]
        SB --- BG1["Block group 0<br/>group descriptor, block bitmap,<br/>inode bitmap, INODE TABLE, DATA BLOCKS"]
        BG1 --- BG2["Block group 1 ..."] --- BGN["Block group N"]
    end
```

| Structure | Purpose |
|-----------|---------|
| **Superblock** | Global FS parameters (block size, total blocks/inodes, free counts, UUID, mount state). **Replicated** in several block groups; corruption of the only copy would lose the whole FS |
| **Block group** | ext4 splits the disk into groups so a file's inode, metadata and data are **physically close** (locality: fewer seeks on HDDs) |
| **Inode bitmap / block bitmap** | One bit per inode/block: free or used (allocation is bit-flipping) |
| **Inode table** | Array of fixed-size **[[Inodes|inodes]]** |
| **Data blocks** | The actual file contents and directory contents |

### 8.1.3 The Inode: The Real Identity of a File

An **inode** (index node) is the on-disk metadata record of a file. **It does not contain the file's name.**

| Inode contains | Inode does **not** contain |
|----------------|---------------------------|
| File type and permissions (`mode`), owner UID/GID | **The file name** (names live in directory entries) |
| Size, timestamps (atime, mtime, ctime) | |
| **Link count** (how many directory entries point here) | |
| **Pointers to data blocks** (direct/indirect pointers in ext2/3; **extents** in ext4/XFS) | |
| Flags, ACL/xattr references | |

**Block pointers (classic ext2/3 layout)** with 4 KB blocks and 4-byte pointers (so one indirect block holds 4096/4 = **1,024 pointers**):

| Pointer type | Count | Reaches | Capacity |
|--------------|-------|---------|----------|
| Direct | 12 | 12 data blocks | 12 x 4 KB = **48 KB** |
| Single indirect | 1 | 1,024 blocks | 1,024 x 4 KB = **4 MB** |
| Double indirect | 1 | 1,024² blocks | 1,048,576 x 4 KB = **4 GB** |
| Triple indirect | 1 | 1,024³ blocks | ~1.07 billion x 4 KB = **4 TB** |

Max file size is about **4 TB** (the four rows sum to roughly 4 TB). Small files are served by direct pointers with no extra reads; huge files need extra indirect-block reads. **ext4/XFS use extents** (`start block + length`) instead: one 12-byte extent can describe thousands of contiguous blocks, which is far more compact and faster for large files.

```mermaid
flowchart LR
    I["Inode"] --> D["12 direct pointers"] --> DB1["data blocks"]
    I --> S["1 single indirect"] --> SB["block of 1024 pointers"] --> DB2["data blocks"]
    I --> DD["1 double indirect"] --> DB3["pointer blocks"] --> DB4["pointer blocks"] --> DB5["data blocks"]
    I --> T["1 triple indirect"] --> TT["three levels of pointer blocks"] --> DB6["data blocks"]
```

### 8.1.4 Directories and Path Lookup

A **directory is just a special file** whose data blocks hold a list of **(name, inode number)** entries. That is why **hard links are possible** (several names, one inode) and why **renaming within a file system is O(1)** (edit directory entries; no data moves).

**Resolving `/home/alice/notes.txt`:**
1. Start at the **root inode** (inode 2 on ext*). Read its data blocks to find the entry `home`, giving inode *H*.
2. Check permissions (execute/search bit on each directory), read inode *H*'s data to find `alice`, giving inode *A*.
3. Read inode *A*'s data to find `notes.txt`, giving the file's inode *F*.
4. Load inode *F*; its pointers lead to the data blocks.

That is **several disk reads per path component**: avoided in practice by the **dentry cache** (path component to inode) and **inode cache** in RAM (Chapter 7's cache hierarchy). Deep paths and huge directories hurt only on cache misses.

### 8.1.5 Open Files: the Three-Table Model

A file descriptor is just an **index into a per-process table**. Understanding the three levels explains `dup`, `fork`, shared offsets, and the "deleted but still open" mystery.

```mermaid
flowchart LR
    subgraph PA["Process A: fd table"]
        A0["fd 0,1,2: stdin/out/err"]
        A3["fd 3"]
        A4["fd 4 (from dup(3))"]
    end
    subgraph PB["Process B (forked child): fd table"]
        B3["fd 3 (inherited)"]
    end
    subgraph OFT["System-wide OPEN FILE DESCRIPTIONS<br/>(offset, flags: O_RDONLY, O_APPEND ...)"]
        O1["Description X<br/>offset = 4096"]
        O2["Description Y<br/>offset = 0 (separate open() of same file)"]
    end
    subgraph INO["Inode table"]
        I1["inode 1234<br/>/var/log/app.log"]
    end
    A3 --> O1
    A4 --> O1
    B3 --> O1
    A0 --> O2
    O1 --> I1
    O2 --> I1
```

- **`dup()` / `fork()`** share the *same open file description*, so they **share the file offset** (writes from parent and child interleave correctly).
- **Two separate `open()` calls** on the same file create **two descriptions** with independent offsets.
- The **inode is freed only when its link count is 0 *and* no description references it.**

### 8.1.6 Hard Links vs. Soft (Symbolic) Links

| | **Hard link** | **Soft (symbolic) link** |
|---|---------------|--------------------------|
| What it is | Another **directory entry pointing at the same inode** | A **separate file (own inode)** whose content is a **path string** |
| Command | `ln target link` | `ln -s target link` |
| Link count | Increments the target inode's link count | Target's link count unchanged |
| Delete the original name | File **still accessible** via the other link (data freed only at link count 0) | Link becomes **dangling** (broken) |
| Cross file systems? | **No** (inode numbers are per-FS) | **Yes** |
| Link to directories? | **No** (prevents cycles; `.` and `..` are the exceptions) | Yes |
| Same inode number as target? | **Yes** (`ls -li` shows equal numbers) | No |
| Overhead | None (just a directory entry) | Extra inode + path resolution |
| Use cases | Backups with deduplication (rsync `--link-dest`, Time Machine), atomic package swaps | Version switching (`java -> jdk-21`), config indirection, cross-FS references |

```bash
echo hello > a.txt
ln a.txt hard.txt && ln -s a.txt soft.txt
ls -li a.txt hard.txt soft.txt     # a.txt and hard.txt share an inode number; link count = 2
rm a.txt
cat hard.txt                       # still works (data lives until link count hits 0)
cat soft.txt                       # fails: dangling symlink
stat hard.txt | grep -E 'Inode|Links'
```

### 8.1.7 Journaling: Crash Consistency

**The problem.** Appending one block to a file needs **several separate disk writes**: (1) mark a block used in the **block bitmap**, (2) update the **inode** (size, pointer), (3) write the **data block**. Power loss between them leaves **inconsistent metadata**: e.g., bitmap says "used" but no inode points to it (leaked block), or an inode points to a block marked free (**two files can end up sharing it**: data corruption). Old file systems ran **`fsck`** on boot to scan the entire disk and repair: **hours on large volumes**.

**The solution: write-ahead logging (journaling).** Before modifying the real structures, write a description of the intended change to a **journal** (a small reserved log area). Only after the journal entry is **safely committed** do you apply the changes ("checkpoint"). After a crash, **replay** committed transactions (or discard uncommitted ones): recovery takes **seconds**, not hours.

```mermaid
sequenceDiagram
    autonumber
    participant App as Application
    participant PC as Page cache
    participant J as Journal (log area)
    participant FS as Main FS area (final locations)

    App->>PC: write() and then fsync()
    PC->>J: 1. Journal write: transaction begin + new metadata blocks
    PC->>J: 2. Flush barrier, then COMMIT record written
    Note over J: Transaction is now DURABLE and atomic
    J->>FS: 3. Checkpoint: apply metadata to final locations
    J->>J: 4. Free the journal space
    Note over J,FS: CRASH before step 2: transaction discarded, FS unchanged and consistent
    Note over J,FS: CRASH after step 2, before step 3: REPLAY journal on mount, FS consistent
```

**ext4 journaling modes:**

| Mode | What is journaled | Safety | Performance |
|------|-------------------|--------|-------------|
| **`data=journal`** | **Data and metadata** (written twice) | Highest | Slowest |
| **`data=ordered`** (default) | **Metadata only**, but data blocks are **written to disk before** the metadata commit | Metadata consistent, no stale-data exposure | Good |
| **`data=writeback`** | Metadata only, data order unconstrained | Metadata consistent, **files may contain garbage/old data after a crash** | Fastest |

> [!warning] Common Trap
> **Journaling protects the file system's *structure*, not necessarily your *data*.** In the default `ordered` mode, a crash can still lose the last few seconds of buffered writes you never `fsync`ed. Applications that need durability must use **`fsync`/`fdatasync`** (and `fsync` the *directory* after creating/renaming a file). The standard **atomic-update recipe**: write to a temp file, `fsync` it, `rename()` over the target (rename is atomic), `fsync` the directory. Databases add their own **WAL**.

**Alternatives to classic journaling:** **Copy-on-write file systems** (ZFS, Btrfs, APFS) never overwrite live blocks: they write new blocks then atomically update a root pointer, so there is no journal and snapshots are free. **Log-structured** designs (F2FS for flash; LSM-trees in RocksDB) append everything sequentially.

### 8.1.8 File System Cheat Table

| FS | Notes |
|----|-------|
| **ext4** | Linux default; journaling, extents, mature, 1 EB max volume |
| **XFS** | High-performance, great with large files and parallel I/O (RHEL default) |
| **Btrfs / ZFS** | CoW, checksums, snapshots, built-in RAID/volume management |
| **NTFS / APFS** | Windows / Apple (APFS: CoW, snapshots) |
| **tmpfs** | RAM-backed (`/dev/shm`, `/tmp` on some distros): fast, volatile |
| **procfs / sysfs** | Kernel state exposed as files (`/proc/<pid>`, `/sys`) |
| **overlayfs** | Union of read-only lower layers + writable upper layer: **Docker image layers** (Chapter 9) |
| **NFS / EFS** | Network file systems: latency and consistency semantics differ (close-to-open) |

---

## 8.2 Disk Scheduling

### 8.2.1 Why It Exists (HDD Physics)

A hard disk services a request in three phases:

| Component | Meaning | Typical (7200 rpm) |
|-----------|---------|--------------------|
| **Seek time** | Move the head to the right **track/cylinder** | ~4-10 ms |
| **Rotational latency** | Wait for the sector to rotate under the head: on average **half a rotation** | 60/7200/2 = **4.17 ms** |
| **Transfer time** | Read the data | ~0.03 ms per 4 KB at 150 MB/s |

**Random 4 KB access is about 8 + 4.2 + 0.03 = ~12 ms, i.e., ~80 IOPS.** Seek time dominates, so the OS **reorders queued requests** to **minimize head movement**. The metric used below: **total head movement (in cylinders)**.

### 8.2.2 The Master Dataset

Disk with **200 cylinders (0-199)**. Pending request queue: **98, 183, 37, 122, 14, 124, 65, 67**. Head starts at **53**. For direction-based algorithms the head is initially moving **toward higher cylinders**.

### 8.2.3 FCFS

Serve in arrival order: `53 -> 98 -> 183 -> 37 -> 122 -> 14 -> 124 -> 65 -> 67`.

| Move | Distance |
|------|----------|
| 53 to 98 | 45 |
| 98 to 183 | 85 |
| 183 to 37 | 146 |
| 37 to 122 | 85 |
| 122 to 14 | 108 |
| 14 to 124 | 110 |
| 124 to 65 | 59 |
| 65 to 67 | 2 |
| **Total** | **640** |

Fair (no starvation) but wild zig-zagging.

### 8.2.4 SSTF (Shortest Seek Time First)

Always pick the request **nearest** the current head position. Order: `53 -> 65 (12) -> 67 (2) -> 37 (30) -> 14 (23) -> 98 (84) -> 122 (24) -> 124 (2) -> 183 (59)`. **Total = 236.** (At 67, `37` is 30 away and `98` is 31 away, so 37 wins.)
**Weakness:** a greedy "SJF for disks": **starvation** of distant requests if nearby requests keep arriving (e.g., 183 could wait forever), and it favors the middle of the disk.

### 8.2.5 SCAN (Elevator)

The head sweeps in one direction **to the physical end of the disk**, servicing requests on the way, then **reverses**. Order (up first): `53 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183 -> 199 (end) -> 37 -> 14`.
**Total** = (199 - 53) + (199 - 14) = 146 + 185 = **331**. No starvation (bounded wait of at most two sweeps), but requests just behind the head wait a full round trip, and the **middle is visited twice as often as the edges**.

### 8.2.6 C-SCAN (Circular SCAN)

Sweep in **one direction only** (servicing), then **jump back to the start** and continue the same direction: treats the disk as a **circular list**, giving **uniform wait times**. Order: `53 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183 -> 199 -> (jump to 0) -> 14 -> 37`.
**Total** = (199 - 53) + 199 (return jump) + 37 = 146 + 199 + 37 = **382** (if the fast return seek is not counted: 183).

### 8.2.7 LOOK and C-LOOK

**LOOK** = SCAN but the head **only goes as far as the last request** in each direction (doesn't travel to the physical end). **C-LOOK** = C-SCAN with the same shortcut.

- **LOOK:** `53 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183 -> 37 -> 14`. Total = (183 - 53) + (183 - 14) = 130 + 169 = **299**.
- **C-LOOK:** `53 -> ... -> 183 -> (jump to 14) -> 37`. Total = (183 - 53) + (183 - 14) + (37 - 14) = 130 + 169 + 23 = **322** (counting the jump; 153 without).

### 8.2.8 Results and Comparison

| Algorithm | Total head movement | Starvation? | Fairness / variance | Notes |
|-----------|---------------------|-------------|---------------------|-------|
| FCFS | **640** | No | Fair, high movement | Simple |
| **SSTF** | **236** (best here) | **Yes** | Unfair to extremes | Greedy |
| SCAN | 331 | No | Middle favored | Elevator |
| C-SCAN | 382 | No | **Uniform wait** | Good under heavy load |
| LOOK | 299 | No | Like SCAN, less travel | Practical form of SCAN |
| C-LOOK | 322 | No | Like C-SCAN, less travel | Practical form of C-SCAN |

> [!quote] Interview Gold
> Know *why* SCAN-family algorithms win under **heavy load**: they bound waiting (no starvation) and avoid the greedy trap of SSTF. State the SCAN/LOOK distinction clearly: **SCAN goes to the disk's end; LOOK goes only to the last pending request.**

### 8.2.9 HDD vs. Modern SSD/NVMe

| | **HDD** | **SSD / NVMe** |
|---|---------|----------------|
| Moving parts | Spinning platters, seeking head | **None** (NAND flash) |
| Random vs sequential | Random is ~100x slower | Random is *much* closer to sequential |
| Latency | ~10 ms | **~10-100 microseconds** |
| IOPS | ~80-200 | 100k to 1M+ (NVMe, with deep queues) |
| Does seek-minimizing scheduling help? | **Yes** | **No**: no head to move; reordering mostly wastes CPU |
| Dominant concerns | Seeks | **Parallelism / queue depth**, write amplification, garbage collection, wear |

SSD specifics every backend engineer should know: flash is **written in pages (4-16 KB) but erased in large blocks (MBs)**, so the **FTL (Flash Translation Layer)** remaps writes (out-of-place), performs **garbage collection** and **wear leveling**; this causes **write amplification** and **latency spikes** when the drive is nearly full. `TRIM`/`discard` tells the SSD which blocks are free. Linux's multi-queue block layer (**blk-mq**) with **NVMe supports up to 64K hardware queues of 64K entries**, so each CPU can submit without locking.

**Linux I/O schedulers (`/sys/block/<dev>/queue/scheduler`):** `none` (NVMe default: no reordering), **`mq-deadline`** (per-request deadlines to bound latency; prevents write starvation), **`bfq`** (fair queueing, good for desktops/HDD interactive), `kyber` (latency-targeting). The old "elevator" CFQ is gone. Cloud note: **EBS/persistent disks have provisioned IOPS/throughput caps**; hitting them looks like high `await` with a "healthy" device.

```bash
cat /sys/block/nvme0n1/queue/scheduler       # active scheduler in [brackets]
cat /sys/block/sda/queue/rotational          # 1 = HDD, 0 = SSD
iostat -x 1                                  # r/s w/s r_await w_await aqu-sz %util
pidstat -d 1                                 # per-process I/O (kB_rd/s kB_wr/s)
```

---

## 8.3 I/O Models (Crucial for Backend / SDE Interviews)

### 8.3.1 The Two Phases of an I/O Operation

Every network or disk read has **two phases**:
1. **Wait for data** to become ready (packet arrives, disk read completes).
2. **Copy data** from the kernel buffer to the user buffer.

The I/O **models** differ in **which phases block the calling thread**.

| Model | Phase 1 (wait) | Phase 2 (copy) | Thread behavior | Example API |
|-------|----------------|----------------|-----------------|-------------|
| **Blocking I/O** | Blocks | Blocks | Thread sleeps until all done | `read()` on a normal socket, `InputStream.read` |
| **Non-blocking I/O** | Returns immediately (`EAGAIN`) so you **poll** | Blocks (short) | Busy-loop of retries wastes CPU | `O_NONBLOCK` + repeated `read` |
| **I/O multiplexing** | **Blocks in `select/poll/epoll`** on *many* fds at once | Blocks (short) once ready | **One thread, many connections** | `epoll_wait`, Java NIO `Selector` |
| **Signal-driven I/O** | Async notification by `SIGIO` | Blocks (short) | Rarely used (signal pitfalls) | `O_ASYNC` |
| **Asynchronous I/O** | **Does not block** | **Kernel does the copy too**; you get a completion | Thread submits and continues | POSIX AIO, **`io_uring`**, Windows IOCP |

> [!warning] Common Trap
> "Non-blocking" and "asynchronous" are **not synonyms**. **Non-blocking** = the call returns immediately without data and *you* must retry. **Asynchronous** = you submit the whole operation and the **kernel completes it (including the copy) and notifies you**. By strict POSIX/Stevens terminology, **epoll-based servers are synchronous** I/O (readiness notification, then you do the `read`) even though they're event-driven. **Reactor** pattern = readiness-based (epoll, NIO); **Proactor** pattern = completion-based (IOCP, `io_uring`).

### 8.3.2 Blocking I/O and Thread-per-Connection

```mermaid
sequenceDiagram
    participant T as Thread (one per connection)
    participant K as Kernel
    participant N as NIC
    T->>K: read(socket) syscall
    Note over T,K: Thread moves to WAITING, off the CPU
    N-->>K: Packet arrives (interrupt, DMA into kernel buffer)
    K->>K: Wake thread, copy kernel buffer to user buffer
    K-->>T: read returns n bytes
```

Simple code, but **10,000 connections means 10,000 threads**: each costs a stack (~1 MB reserved) plus kernel structures and context switches (Chapter 2). This is the **C10K problem** (Kegel, 1999). Modern mitigation: **virtual threads** (blocking *style*, cheap threads) or event loops.

### 8.3.3 `select`, `poll` and [[epoll]]

One thread asks the kernel: **"tell me which of these N file descriptors are ready."**

| | **`select`** | **`poll`** | **`epoll`** (Linux) | (BSD/macOS: **`kqueue`**; Windows: **IOCP**) |
|---|--------------|------------|---------------------|-----|
| Interest set | Bitmask (`fd_set`), **max `FD_SETSIZE` = 1024** | Array of `pollfd`, no hard limit | **Kernel-maintained** set (red-black tree), registered once with `epoll_ctl` | |
| Per-call cost | Copy the **whole set to the kernel each call**, kernel **scans all N**, you **scan all N** again: **O(N)** | Same **O(N)** | **O(1) per ready event**: kernel keeps a **ready list**; `epoll_wait` returns **only ready fds** | |
| Scales to | Hundreds | Thousands | **Hundreds of thousands to millions** of mostly-idle connections | |
| Modes | Level-triggered | Level-triggered | **Level-triggered (LT)** and **edge-triggered (ET)** | |

**How `epoll` works under the hood:**

```mermaid
flowchart TD
    C1["epoll_create1(): create epoll instance<br/>(kernel object)"] --> C2["epoll_ctl(ADD, fd, events)<br/>insert fd into the interest set (red-black tree)<br/>and register a callback on the fd's wait queue"]
    C2 --> IDLE["Thread calls epoll_wait(): sleeps<br/>(no CPU use)"]
    NET["Packet arrives for socket fd 57<br/>(NIC DMA, interrupt, TCP stack)"] --> CB["Kernel callback on fd 57's wait queue<br/>adds fd 57 to epoll READY LIST (O(1))"]
    CB --> WAKE["Wake the thread blocked in epoll_wait"]
    IDLE --> WAKE
    WAKE --> RET["epoll_wait returns ONLY the ready fds"]
    RET --> H["Thread handles each: read/write (non-blocking), then loops"]
```

**Level-triggered vs edge-triggered:**
- **LT** (default): `epoll_wait` keeps reporting an fd **as long as data remains unread**. Forgiving; hard to lose events.
- **ET**: reports only on **state change** (new data arrived). Fewer wake-ups, but you **must drain the socket until `EAGAIN`** (with non-blocking fds), or you will **miss data and hang** the connection. Nginx and many high-performance servers use ET.

**Why epoll is O(1) and select O(N):** `select` has *no persistent registration*: each call re-sends and re-scans everything. `epoll` registers interest **once**, and readiness is **pushed** by callbacks into a ready list, so the cost depends on the **number of ready events, not the number of connections**.

> [!info] Under the Hood: files can't be epoll'd for readiness
> **Regular files are always "ready"** to epoll (reads may still block on disk). That's why **Node.js uses a thread pool (libuv) for file system calls**, why Java NIO file I/O isn't selector-driven, and why `io_uring` is attractive: it offers *truly* asynchronous disk I/O.

> [!tip] Real-World Scenario: who uses what
> **Nginx**: a few worker processes (about one per core), each running an **epoll** event loop (ET), handling tens of thousands of connections each. **Redis**: single-threaded **epoll/kqueue** event loop for command execution (I/O threads optional since Redis 6): it avoids locks entirely, and a **slow command (`KEYS *`) blocks everyone**. **Node.js**: libuv event loop on epoll; **blocking the loop** (CPU-heavy JS or sync I/O) stalls all requests. **Netty/Java NIO**: `Selector` is epoll on Linux; `EventLoopGroup` = a few event-loop threads; **never block an event-loop thread** (call blocking DB drivers on a separate executor). **Go**: the runtime **netpoller** uses epoll under goroutines (blocking-style code, event-driven underneath). **Java 21 virtual threads**: blocking-style code; the JVM parks the virtual thread and uses epoll internally.

### 8.3.4 Java NIO: a Selector-Based Echo Server

```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.SelectionKey;
import java.nio.channels.Selector;
import java.nio.channels.ServerSocketChannel;
import java.nio.channels.SocketChannel;
import java.util.Iterator;

public class NioEchoServer {
    public static void main(String[] args) throws IOException {
        Selector selector = Selector.open();                          // epoll_create on Linux
        ServerSocketChannel server = ServerSocketChannel.open();
        server.bind(new InetSocketAddress(9000));
        server.configureBlocking(false);                              // O_NONBLOCK
        server.register(selector, SelectionKey.OP_ACCEPT);            // epoll_ctl(ADD) for accepts

        ByteBuffer buffer = ByteBuffer.allocate(4096);

        while (true) {
            selector.select();                                        // epoll_wait: sleep until events
            Iterator<SelectionKey> it = selector.selectedKeys().iterator();
            while (it.hasNext()) {
                SelectionKey key = it.next();
                it.remove();                                          // else it fires again
                try {
                    if (key.isAcceptable()) {
                        SocketChannel client = server.accept();       // returns immediately (non-blocking)
                        if (client != null) {
                            client.configureBlocking(false);
                            client.register(selector, SelectionKey.OP_READ);
                        }
                    } else if (key.isReadable()) {
                        SocketChannel client = (SocketChannel) key.channel();
                        buffer.clear();
                        int n = client.read(buffer);                  // data is ready: copy phase only
                        if (n == -1) {                                // peer closed
                            key.cancel();
                            client.close();
                            continue;
                        }
                        buffer.flip();
                        while (buffer.hasRemaining()) {
                            client.write(buffer);                     // simplified echo
                        }
                    }
                } catch (IOException e) {
                    key.cancel();
                    try { key.channel().close(); } catch (IOException ignored) { }
                }
            }
        }
    }
}
```

**Walkthrough**
1. `Selector.open()` creates the OS multiplexer (an **epoll instance** on Linux; kqueue on macOS).
2. The server channel is set **non-blocking** and **registered for `OP_ACCEPT`**: the equivalent of `epoll_ctl(EPOLL_CTL_ADD)`.
3. **One thread** loops on `selector.select()` (= `epoll_wait`): it sleeps at zero CPU until some channel is ready, then returns **only the ready keys**.
4. On `OP_ACCEPT` we `accept()` the new connection (won't block: the kernel said it's ready), make it non-blocking, and register it for `OP_READ`. **Thousands of connections share this one thread.**
5. On `OP_READ`, `read` returns immediately with available bytes (phase 2: copy). `-1` means the peer closed, so we cancel the key and close the channel.
6. `it.remove()` is mandatory: the selected-key set isn't cleared automatically.
7. **Simplification warning:** `client.write` in a non-blocking channel may write *fewer bytes than requested* when the socket send buffer is full, and the `while` loop would then spin. Production code **registers `OP_WRITE`**, keeps a **per-connection output buffer**, and writes when the socket becomes writable (this is the back-pressure handling Netty does for you). Also allocate buffers **per connection** for partial reads/framing, and offload slow work to worker threads.

### 8.3.5 Asynchronous I/O and [[io_uring]]

Readiness APIs (epoll) still need **one syscall per I/O operation** after the notification (`read`, `write`) and don't support regular-file async I/O. **`io_uring`** (Linux 5.1+) inverts this: two **shared ring buffers** in memory mapped by both user space and kernel.

```mermaid
flowchart LR
    APP["Application"] -->|"1. write many Submission Queue Entries (SQEs)<br/>into the shared SQ ring (no syscall)"| SQ["Submission Queue ring<br/>(shared memory)"]
    SQ -->|"2. one io_uring_enter() submits a whole batch<br/>(or SQPOLL: kernel thread polls, ZERO syscalls)"| K["Kernel executes I/O<br/>(sockets, files, DMA)"]
    K -->|"3. writes Completion Queue Entries (CQEs)"| CQ["Completion Queue ring<br/>(shared memory)"]
    CQ -->|"4. application reaps completions<br/>by reading memory, no syscall"| APP
```

| Benefit | Detail |
|---------|--------|
| **Batching** | Hundreds of operations per syscall (or none with `SQPOLL`) reduce the mode-switch overhead from Chapter 1 |
| **True async disk and network I/O** | Fixes the "files are always ready" gap |
| **Registered buffers/files** | Pin buffers/fds once to avoid per-op bookkeeping |
| **Linked ops** | Chain operations (read then write) in kernel without returning to user space |

**Caveats:** **security**: `io_uring` has been a large kernel attack surface, so hardened environments (some container runtimes/seccomp profiles, ChromeOS/Android and some cloud sandboxes) **restrict or disable it**; **maturity**: adoption by runtimes (Tokio-uring, liburing, Netty's experimental transport, RocksDB options, Seastar/ScyllaDB's own AIO design) is growing but not universal; epoll remains the safe default. Compare: **Windows IOCP** is the long-standing proactor model; **Java NIO.2 `AsynchronousChannelGroup`** (AIO API) wraps these (on Linux it's implemented with epoll plus a thread pool, so it's not kernel-async).

### 8.3.6 Choosing a Concurrency Model for a Server

| Model | Pros | Cons | Best for |
|-------|------|------|----------|
| **Thread-per-connection** (platform threads) | Simplest code, easy debugging | Memory + context switches; thousands max | Low-concurrency services |
| **Thread pool + blocking I/O** | Bounded resources | Idle blocked threads cap throughput; queueing | Moderate concurrency, CPU-heavy handlers |
| **Event loop (epoll/NIO/Netty/Node)** | Massive connection counts, low memory | Callback complexity; **never block the loop**; one slow handler hurts all on that loop | Proxies, gateways, chat/websocket, caches |
| **Virtual threads / goroutines** | Blocking-style code **and** high concurrency | CPU-bound work still core-limited; pinning/leaks; observability | Most modern I/O-bound services |
| **`io_uring` / kernel-bypass (DPDK)** | Lowest syscall overhead / latency | Complexity, maturity, security | Storage engines, ultra-low-latency, CDNs |

---

## 8.4 Direct Memory Access (DMA) and Zero-Copy

### 8.4.1 DMA: Don't Make the CPU Copy Bytes

Without DMA (**programmed I/O**), the CPU would read each word from the device register and write it to RAM: burning cycles for the entire transfer. With **DMA**, the **device (or a DMA controller) moves data directly between itself and RAM** over the bus, while the CPU does other work.

```mermaid
sequenceDiagram
    autonumber
    participant D as Device driver (kernel)
    participant DMA as DMA engine / device (bus master)
    participant RAM as Main memory
    participant CPU as CPU
    D->>DMA: Program: source/dest physical address, length, direction (descriptors)
    Note over D,CPU: CPU is FREE to run other tasks (e.g. another process)
    DMA->>RAM: Transfer data directly over the bus (no CPU copying)
    DMA-->>CPU: Completion interrupt
    CPU->>D: Interrupt handler: mark I/O done, wake blocked process
```

Details that matter: DMA uses **physical addresses**, so buffers must be **pinned** (not swapped) and (without scatter-gather) **physically contiguous**; **scatter-gather DMA** lets a transfer span many discrete pages; the **IOMMU** translates/limits device DMA addresses (protects against rogue or buggy devices; essential for **VFIO/device passthrough** to VMs); **cache coherency** (DMA writes to RAM must not be hidden by stale CPU cache lines) is handled by the hardware or by explicit flush/invalidate in drivers. This is the mechanism behind the `read()` sequence in Chapter 1.

### 8.4.2 The Traditional Copy Path (File to Socket)

Serving a file over a socket with `read()` + `write()`:

```mermaid
flowchart LR
    DISK["Disk"] -- "1. DMA copy" --> PCACHE["Kernel page cache"]
    PCACHE -- "2. CPU copy<br/>(copy_to_user)" --> UBUF["User-space buffer"]
    UBUF -- "3. CPU copy<br/>(copy_from_user)" --> SOCK["Kernel socket buffer"]
    SOCK -- "4. DMA copy" --> NIC["NIC"]
```

**4 copies (2 by DMA, 2 by the CPU) and 4 mode switches** (two syscalls, each entering and leaving the kernel). The two CPU copies through user space are **pure waste** for a proxy/file server that never inspects the data, and they **pollute CPU caches** and **burn memory bandwidth**.

### 8.4.3 Zero-Copy with `sendfile`

```mermaid
flowchart LR
    DISK["Disk"] -- "1. DMA copy" --> PCACHE["Kernel page cache"]
    PCACHE -- "2. descriptors only<br/>(page refs + length appended<br/>to the socket buffer)" --> SOCK["Socket buffer<br/>(metadata)"]
    PCACHE -- "3. DMA with scatter-gather<br/>straight from page cache" --> NIC["NIC"]
```

`sendfile(out_fd, in_fd, offset, count)` tells the kernel to move data **file to socket entirely in kernel space**: **one syscall (2 mode switches), no CPU data copies, no user-space buffer.** With a NIC that supports **scatter-gather DMA**, even the page cache to socket-buffer copy disappears: the NIC gathers data directly from the page-cache pages.

| Approach | Syscalls | CPU copies | DMA copies | Notes |
|----------|----------|-----------|-----------|-------|
| `read` + `write` | 2 | **2** | 2 | Baseline |
| `mmap` + `write` | 2 | 1 | 2 | Maps page cache into user space; risk: file truncation causes `SIGBUS` |
| **`sendfile`** | **1** | **0** (with SG-DMA) | 2 | File to socket |
| `splice` | 1+ | 0 | 2 | Any fd to fd through a kernel pipe |
| `MSG_ZEROCOPY`, `io_uring` zero-copy send | | 0 | | User buffer sent without copying (needs completion notifications to know when the buffer is reusable) |
| **TLS (user-space)** | | | | **Breaks sendfile**: data must be encrypted by the CPU in user space (unless **kernel TLS, kTLS**, or NIC offload) |

```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.channels.FileChannel;
import java.nio.channels.SocketChannel;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

public class ZeroCopySender {
    public static void send(Path file, String host, int port) throws IOException {
        try (FileChannel src = FileChannel.open(file, StandardOpenOption.READ);
             SocketChannel dst = SocketChannel.open(new InetSocketAddress(host, port))) {
            long position = 0;
            long size = src.size();
            while (position < size) {
                // On Linux this maps to the sendfile(2) system call
                position += src.transferTo(position, size - position, dst);
            }
        }
    }
}
```

**Walkthrough:** `FileChannel.transferTo` asks the OS to push bytes from the file's **page cache** straight to the socket. It may transfer **fewer bytes than requested** (socket buffer full, or per-call limits around 2 GB), so we **loop on the returned count**. No `byte[]` ever exists in the JVM heap: **no GC pressure, no user-space copy.** Counterpart for the receive side: `transferFrom` (uses `splice` on Linux).

> [!tip] Real-World Scenario: why Kafka and Nginx are fast
> **Kafka** stores each partition as an append-only **log of segment files** and relies on the **OS page cache** (Chapter 7) rather than a heap cache. When consumers fetch, the broker calls `FileChannel.transferTo` (`sendfile`): recent data is **served from the page cache straight to the NIC with zero CPU copies**. Writes are **sequential appends** (disks and SSDs love sequential I/O), batched and flushed by the OS. This combination (sequential I/O + page cache + zero-copy + batching) is how a single broker saturates 10-25 Gb NICs. **Caveat:** with **TLS enabled the zero-copy path is lost** (encryption happens in the JVM), which is a known throughput hit. **Nginx** `sendfile on;` (+ `tcp_nopush`) uses the same trick for static content; CDNs, object stores and `rsync`-like servers do too.

> [!warning] Common Trap
> "Zero-copy means *no copies at all*." It means **no copies between kernel and user space made by the CPU**: DMA still moves data disk to RAM and RAM to NIC. And zero-copy only helps when you **don't need to touch the bytes** (no transformation, compression, or user-space TLS).

---

## 8.5 Industry Problem Lab

### Case 1: "Disk is 100% full but `du` shows plenty of free space"
A process still holds a **deleted file open** (e.g., a rotated log). The directory entry is gone (`rm` removed the *name*), but the inode stays allocated until **the last open description closes** (Section 8.1.5). **Diagnose:** `lsof +L1` (open files with link count < 1) or `ls -l /proc/<pid>/fd | grep deleted`. **Fix:** restart/signal the process to reopen logs (`copytruncate`, `SIGHUP`), or truncate via `: > /proc/<pid>/fd/<n>`.

### Case 2: "No space left on device" while `df -h` shows free space: inode exhaustion
Millions of tiny files (cache dirs, session files, mail queues) exhaust the **inode table** (fixed at `mkfs` time on ext4). **Diagnose:** `df -i`. **Fix:** delete files, restructure (bucketed dirs, a database/object store), or re-create the FS with more inodes (`mkfs.ext4 -N`) or use XFS (dynamic inode allocation).

### Case 3: "Commit latency spikes to hundreds of milliseconds": `fsync` cost
Databases call `fsync` per commit for durability. On HDD it waits for a platter rotation (~10 ms); on cloud disks the network round-trip adds more; a **busy journal** or **noisy neighbor** makes it spike. **Diagnose:** `strace -T -e trace=fsync,fdatasync`, `biolatency` (bcc), `iostat -x` (`w_await`, `aqu-sz`). **Fix:** faster/local NVMe, battery-backed write cache (don't lie about durability: `nobarrier`/disabled flush risks data loss), **group commit** (batch many transactions per fsync: what Postgres/MySQL/Kafka do), separate WAL device.

### Case 4: "Too many open files"
Each socket/file consumes an fd. Limits: per-process **`ulimit -n`** (often 1024 by default; raise via `LimitNOFILE` in systemd or container runtime), system-wide **`fs.file-max`**. **Diagnose:** `ls /proc/<pid>/fd | wc -l`, `lsof -p`, `ss -s`. Usually a **leak** (unclosed streams/connections: use try-with-resources; **`CLOSE_WAIT` pile-up** means *your side forgot to close*), occasionally real load (a 100k-connection gateway needs `nofile` in the hundreds of thousands and `net.core.somaxconn`, ephemeral port tuning).

### Case 5: "Event-loop service freezes under load"
A Netty/Node/Redis loop thread performs a **blocking call** (JDBC, DNS, sync file read, huge JSON parse, `KEYS *`): all connections on that loop stall (p99 explodes; `top -H` shows the loop thread at 100% or blocked). **Fix:** offload blocking/CPU work to a separate executor, use async drivers, break up big operations (`SCAN` instead of `KEYS`), monitor **event-loop lag**.

### Case 6: Cloud disk "healthy" but slow: provisioned IOPS/throughput caps
`iostat` shows `await` rising and queue depth growing while the device `%util` may look modest (on NVMe/virtual devices `%util` is misleading). Compare the **actual IOPS and MB/s** against the volume's provisioned limits (EBS gp3/io2, GCP PD). **Fix:** raise provisioned performance, stripe volumes, use instance store/local NVMe, reduce I/O (caching, compression, batching).

### Case 7: Slow `ls`/`find` on a huge directory over NFS
Every `stat` is a network round-trip; directory listing is O(entries) RPCs. **Fix:** restructure (hash-bucketed subdirectories), avoid `ls -l` in hot paths, use an object store/DB for millions of objects.

---

## 8.6 FAANG Interview POV

### Q1. "What is an inode? What does it store, and what does it *not* store? Hard link vs soft link?" (Conceptual)
**Ideal answer.** An inode is the on-disk metadata record of a file: **type, permissions, owner, size, timestamps, link count and pointers/extents to data blocks**: but **not the name**. Names live in **directory entries** that map `name -> inode number`, so **multiple names (hard links) can reference one inode**; the data is freed only when the **link count reaches 0 and no process has it open**. A **hard link** is just another directory entry to the same inode (same FS only, no directories, survives deletion of the original name). A **soft link** is a separate small file containing a **path**; it can cross file systems and point to directories but **dangles** if the target is removed. This also explains O(1) `rename` and the "deleted but disk still full" scenario.

### Q2. "How does journaling work? Why is it needed? Does it protect my data?" (Under the hood)
**Ideal answer.** File-system updates touch several structures (bitmaps, inode, data); a crash mid-way leaves inconsistent metadata, and `fsck` over a whole disk takes hours. **Journaling** logs intended metadata changes to a **write-ahead log**, writes a **commit record**, then **checkpoints** the changes to their final locations; on recovery it **replays committed** transactions and discards incomplete ones, so recovery takes seconds. In ext4's default `ordered` mode, only **metadata** is journaled (data is written first), so the **structure** is always consistent, but **un-`fsync`ed data can still be lost**; for durability use `fsync` (plus directory `fsync` and the temp-file-then-`rename` pattern). CoW file systems (ZFS/Btrfs) achieve consistency by never overwriting live blocks.

### Q3. "Explain SCAN vs C-SCAN vs LOOK, and do they matter for SSDs?" (Algorithmic)
**Ideal answer.** They're **elevator** algorithms: SCAN sweeps to the **physical end** of the disk, then reverses; C-SCAN sweeps in **one direction only** and jumps back (uniform waits); LOOK/C-LOOK go only to the **last pending request**. They bound waiting (no starvation, unlike SSTF) and reduce seek distance (for example head at 53 with queue 98, 183, 37, 122, 14, 124, 65, 67: FCFS = 640, SSTF = 236, SCAN = 331, LOOK = 299, C-LOOK = 322). **They matter for HDDs** where seeks dominate; **SSDs/NVMe have no head**, so Linux uses `none`/`mq-deadline` and focuses on **queue depth and parallelism**, write amplification and GC instead.

### Q4. "Explain blocking, non-blocking, `select`/`poll`/`epoll`, and async I/O. Why does epoll scale?" (Crucial)
**Ideal answer.** Blocking: the thread sleeps through both **wait** and **copy** phases (one thread per connection). Non-blocking: returns `EAGAIN` immediately, so you poll (wasteful). **Multiplexing**: one thread blocks on **many fds** and is told which are ready: `select`/`poll` pass and scan **all N fds on every call (O(N))** with `select` capped at 1,024 fds; **`epoll`** registers interest **once** in a kernel structure and uses **callbacks to push ready fds onto a ready list**, so `epoll_wait` costs **O(ready events)** and scales to hundreds of thousands of mostly-idle connections (Nginx, Redis, Netty, Node). It's still *synchronous* (you `read` after notification: the **reactor** pattern). **True async** (`io_uring`, IOCP: **proactor**) has the kernel perform the I/O and copy and post a **completion**, with shared rings that batch submissions and avoid syscalls. Add the **LT vs ET** trade-off (ET needs drain-until-`EAGAIN`) and the rule **"never block an event loop."**

### Q5. "What is zero-copy and how does Kafka achieve high throughput?" (Systems design bridge)
**Ideal answer.** The classic file-to-socket path costs **4 copies and 4 mode switches** (disk to page cache by DMA, to user buffer by CPU, to socket buffer by CPU, to NIC by DMA). **`sendfile`** (Java `FileChannel.transferTo`) keeps the transfer in the kernel: page cache to NIC with **scatter-gather DMA**, **no CPU copies and no user-space buffer**. Kafka combines that with **sequential append-only log segments**, the **OS page cache** instead of a heap cache (avoids GC), **batching/compression of messages**, and **`fsync` policy by replication** rather than per message. Caveats: **TLS defeats zero-copy** unless kTLS/offload is used, and it only helps when bytes aren't transformed.

### Q6. "How would you design a server for 1 million concurrent idle connections? What OS limits will you hit?" (Scenario)
**Ideal answer.** Use an **event-driven architecture** (epoll via Netty/Nginx/Go netpoller, or virtual threads) so connections cost **kilobytes, not a thread stack**; **non-blocking I/O with back-pressure**; per-connection buffers sized small; **offload blocking work**. OS limits to raise/check: **file descriptors** (`ulimit -n`, `fs.file-max`, `fs.nr_open`), **`net.core.somaxconn` / `tcp_max_syn_backlog`** (accept queue), **ephemeral ports** (`ip_local_port_range`, only for outbound/clients per destination tuple), **conntrack table** (`nf_conntrack_max`), **memory** (`tcp_mem`, socket buffers: ~4-10+ KB per idle connection, so about 10 GB at 1M), **CPU affinity/RSS/RPS** to spread interrupts across cores, and **timers/keepalive** settings. Mention **SO_REUSEPORT** (multiple listeners/threads with kernel load balancing) to avoid accept-lock contention and **thundering herd** (`EPOLLEXCLUSIVE`).

### Bonus Rapid-Fire

| Question | One-line answer |
|----------|-----------------|
| Where is the file name stored? | In the **directory entry**, not the inode. |
| Can hard links cross file systems? | No (inode numbers are per file system). |
| What happens when you `rm` a file a process has open? | The name is removed; the inode and data persist until the last close. |
| `read()` returned: is write durable? | No: `write` goes to the page cache; use `fsync`. |
| SCAN vs LOOK? | SCAN goes to the disk end; LOOK goes only to the last request. |
| Why does SSTF starve? | It always prefers nearby requests, so distant ones may wait forever. |
| Max `select` fds? | `FD_SETSIZE` = 1,024 by default. |
| epoll complexity? | O(1) per ready event (vs O(N) for select/poll). |
| Level vs edge triggered? | LT repeats while data remains; ET notifies only on change, so you must drain to `EAGAIN`. |
| Can epoll monitor regular files? | They are always "ready", so no useful async; use thread pools or `io_uring`. |
| `sendfile` copies? | 0 CPU copies (2 DMA), 1 syscall. |
| Does TLS break zero-copy? | Yes, unless kernel TLS/offload. |
| Reactor vs Proactor? | Readiness notification (epoll) vs completion notification (IOCP, `io_uring`). |

---

## 8.7 Chapter 8 Cheat Sheet

> [!summary] Key Takeaways
> 1. **FS anatomy:** superblock + block groups (bitmaps, inode table, data blocks). **Inode = metadata + block pointers/extents, never the name.** Directories map names to inodes; path lookup walks inodes and uses dentry/inode caches.
> 2. **FDs:** per-process fd table to system-wide open file descriptions (offset, flags) to inode. `dup`/`fork` share offsets. Deleted-but-open files keep space.
> 3. **Hard link** = extra name for the same inode (same FS); **soft link** = file holding a path (can dangle, crosses FS).
> 4. **Journaling** = write-ahead log + commit + checkpoint + replay; protects **structure**, not un-`fsync`ed data. CoW FS achieve consistency without a journal.
> 5. **Disk scheduling (HDD):** head 53, queue `98,183,37,122,14,124,65,67`: **FCFS 640, SSTF 236, SCAN 331, C-SCAN 382, LOOK 299, C-LOOK 322.** SSDs: no seeks; use `none`/`mq-deadline`, think queue depth and write amplification.
> 6. **I/O models:** blocking, non-blocking, multiplexing (`select`/`poll` O(N) vs **`epoll` O(ready)**), async (**`io_uring`**/IOCP). Non-blocking is not async. Never block an event loop.
> 7. **DMA** frees the CPU from copying; **`sendfile` zero-copy** removes CPU copies and user-space buffers (Kafka, Nginx); TLS breaks it unless kTLS.

```mermaid
flowchart TD
    Q{"I/O design question"} -->|"Durable write"| W["write, then fsync (and dir fsync); WAL; group commit"]
    Q -->|"Many idle connections"| E["epoll / NIO / netpoller / virtual threads"]
    Q -->|"Serve files fast"| Z["sendfile / transferTo, page cache"]
    Q -->|"High-IOPS storage engine"| U["io_uring, NVMe queues, batching"]
    Q -->|"Slow disk"| D["iostat await / aqu-sz, provisioned IOPS, fsync latency"]
```

### Flashcards

What does an inode contain?::File type, permissions, owner, size, timestamps, link count and block pointers/extents (not the name).
Where are file names stored?::In directory entries mapping name to inode number.
Hard vs soft link crossing file systems?::Hard links cannot; soft links can.
When is an inode freed?::When its link count is 0 and no process has it open.
What problem does journaling solve?::Crash inconsistency of multi-step metadata updates, avoiding long fsck runs.
ext4 default journaling mode?::data=ordered: metadata journaled, data written before metadata commit.
SCAN vs LOOK?::SCAN travels to the disk end before reversing; LOOK reverses at the last pending request.
Why does SSTF cause starvation?::It always picks the nearest request, so distant requests may never be served.
Head movement FCFS on 53 with 98,183,37,122,14,124,65,67?::640 cylinders.
Why is epoll faster than select?::It registers interest once and returns only ready fds from a kernel ready list (O(1) per event); select copies and scans all fds each call.
Edge-triggered rule?::Drain the fd until EAGAIN or you may miss data.
Non-blocking vs asynchronous I/O?::Non-blocking returns immediately and you retry; asynchronous means the kernel completes the operation and notifies you.
What is io_uring?::Linux async I/O interface using shared submission and completion rings to batch operations and cut syscalls.
Copies in classic read+write file-to-socket?::4 copies (2 DMA, 2 CPU) and 4 mode switches.
How does sendfile help?::Moves data page cache to NIC in kernel with no CPU copies and no user buffer.

### Self-Check
- [ ] I can describe inode/directory/dentry mechanics and the three-table fd model.
- [ ] I can explain hard vs soft links and the deleted-but-open file.
- [ ] I can sketch a journal transaction and name what each crash point does.
- [ ] I can compute FCFS/SSTF/SCAN/C-SCAN/LOOK/C-LOOK for a queue and explain SSD differences.
- [ ] I can compare blocking, non-blocking, epoll and io_uring and write the Selector loop.
- [ ] I can draw the 4-copy vs `sendfile` paths and explain Kafka's design.

### Forward Links
- Namespaces, mount namespaces, overlayfs and cgroup `io` controllers: Chapter 9.
- Debugging with `iostat`, `lsof`, `strace`, `vmstat`: Chapter 9.
- Event loops, back-pressure and queueing in system design belong in your HLD vault.


---
---

# Chapter 9 - Modern OS Internals (Linux, Containers) and FAANG Interview Execution
### What a container really is, how to debug a production box in 60 seconds, and the Top 20 rapid-fire questions

**Chapter goals.** Contrast virtual machines and containers at the kernel level; explain Linux **namespaces** (isolation) and **cgroups** (limits), build a container by hand, and trace `docker run`; internalize a systematic debugging method (**USE**) with `top`, `ps`, `lsof`, `strace`, `vmstat` and friends; narrate "what happens when you type a URL" and "what happens when you run a binary" **from the OS's perspective**; and drill the **Top 20** questions that decide OS rounds.

```mermaid
flowchart LR
    A["9.1 Virtualization<br/>Hypervisors, VMs"] --> B["9.2 Containers<br/>Namespaces + cgroups"]
    B --> C["9.3 Docker and<br/>Kubernetes mapping"]
    C --> D["9.4 Debugging mental models<br/>USE, tools"]
    D --> E["9.5 Two end-to-end traces<br/>URL and binary"]
    E --> F["9.6 Top 20 rapid-fire"]
    F --> G["9.7 Final prep kit"]
```

---

## 9.1 Virtualization: Hypervisors and Virtual Machines

### 9.1.1 Core Idea

**Virtualization** lets **one physical machine run multiple isolated machines**, each believing it owns the hardware. A **hypervisor (VMM, Virtual Machine Monitor)** multiplexes CPU, memory and devices among **guest operating systems**, each with its **own kernel**.

| | **Type 1 (bare-metal)** | **Type 2 (hosted)** |
|---|-------------------------|---------------------|
| Runs on | Directly on hardware | On top of a host OS |
| Examples | **Xen, VMware ESXi, Microsoft Hyper-V**, **KVM** (Linux kernel module turning Linux into a hypervisor) | VirtualBox, VMware Workstation/Fusion, Parallels |
| Used for | Cloud, data centers | Developer laptops |
| Overhead | Lower | Higher (extra host OS layer) |

```mermaid
flowchart TB
    subgraph T1["Type 1: bare-metal hypervisor"]
        direction TB
        G1["Guest OS A<br/>+ apps"] --> H1
        G2["Guest OS B<br/>+ apps"] --> H1
        H1["Hypervisor (KVM / Xen / ESXi / Hyper-V)"] --> HW1["Hardware"]
    end
    subgraph T2["Type 2: hosted hypervisor"]
        direction TB
        G3["Guest OS<br/>+ apps"] --> H2["Hypervisor application"]
        H2 --> HOS["Host OS"]
        HOS --> HW2["Hardware"]
    end
```

### 9.1.2 How a VM Actually Runs (Hardware Assist)

Early virtualization had to *trap and emulate* every privileged guest instruction in software (slow, and x86 had instructions that didn't trap cleanly). Modern CPUs add **hardware virtualization** (Intel **VT-x**, AMD **AMD-V**, ARM **EL2**):

- **Two CPU modes:** **VMX root** (hypervisor, the "ring -1" from Chapter 1) and **VMX non-root** (guest). The **guest kernel runs in Ring 0 of non-root mode** at near-native speed and the guest's user mode runs in Ring 3 as usual.
- **VM entry / VM exit:** the CPU runs guest code directly; when the guest does something the hypervisor must control (privileged operation, I/O port access, certain interrupts, EPT violation) the CPU performs a **VM exit**: it saves guest state in the **VMCS** (VM Control Structure), jumps into the hypervisor, which handles it, then does a **VM entry** to resume. **VM exits are the main virtualization overhead** (each costs on the order of a microsecond or more).
- **Memory virtualization:** the guest has *its own* page tables mapping **guest-virtual to guest-physical**; the hypervisor maps **guest-physical to host-physical**. **Hardware nested paging (Intel EPT / AMD NPT)** walks both in hardware: a TLB miss now costs up to **24 memory references** (4-level guest x 4-level host), which is why **huge pages** matter even more in VMs (Chapter 6).
- **I/O virtualization:** (1) **full emulation** of a legacy device (slow), (2) **paravirtualized drivers (`virtio`)**: the guest knows it's virtual and talks to the host through shared **ring buffers** (fast: same idea as `io_uring`), (3) **device passthrough / SR-IOV** (VFIO + IOMMU): give the VM direct access to a (virtual function of a) real NIC/GPU/NVMe for near-native performance.

```mermaid
sequenceDiagram
    participant GA as Guest app (Ring 3)
    participant GK as Guest kernel (non-root Ring 0)
    participant CPU as CPU (VT-x)
    participant HV as Hypervisor (root mode)
    participant HW as Real device
    GA->>GK: write() syscall (handled entirely inside the guest, no exit)
    GK->>CPU: Driver touches virtual device register or does a notify
    CPU->>HV: VM EXIT (state saved in VMCS)
    HV->>HW: Perform or queue the real I/O (virtio backend)
    HW-->>HV: Completion
    HV->>CPU: Inject virtual interrupt, VM ENTRY
    CPU->>GK: Guest continues, interrupt handler runs
```

> [!tip] Real-World Scenario: the cloud under your instance
> **AWS Nitro**: a lightweight KVM-based hypervisor plus **dedicated Nitro cards** that offload networking, EBS storage and security to hardware, so nearly all CPU goes to the guest (and EC2 "bare metal" instances skip the hypervisor entirely). **Firecracker** (AWS Lambda/Fargate): a minimal **KVM-based microVM** monitor with a tiny device model (virtio net/block, serial), **booting in roughly 125 ms** with a few MB of overhead: **VM-grade isolation with container-like density and startup**. **Google gVisor/Kata** apply similar ideas to container sandboxes. A **noisy neighbor** on a shared host appears inside your VM as **`%steal`** CPU in `top`/`mpstat` (the hypervisor ran someone else while your vCPU wanted to run).

---

## 9.2 Containers: Namespaces and cgroups Under the Hood

### 9.2.1 The Central Insight

> [!quote] Interview Gold
> **A container is not a lightweight VM. It is an ordinary Linux process (or group of processes) that the kernel has been told to *lie to* ([[Namespaces]]: what it can see) and *limit* ([[cgroups]]: what it can use).** No guest kernel, no boot, no hypervisor: the container shares the **host kernel**. That's why it starts in milliseconds and has near-zero overhead, and why its isolation boundary is *weaker* than a VM's.

```mermaid
flowchart TB
    subgraph VMSTACK["Virtual Machines"]
        direction TB
        VA1["App A + libs"] --> VG1["Guest kernel A"]
        VA2["App B + libs"] --> VG2["Guest kernel B"]
        VG1 --> VH["Hypervisor"]
        VG2 --> VH
        VH --> VHW["Hardware"]
    end
    subgraph CSTACK["Containers"]
        direction TB
        CA1["App A + libs<br/>(own namespaces + cgroup)"] --> CK["ONE shared host kernel"]
        CA2["App B + libs<br/>(own namespaces + cgroup)"] --> CK
        CK --> CHW["Hardware"]
    end
```

| | **Virtual Machine** | **Container** |
|---|---------------------|---------------|
| Kernel | **Own guest kernel** | **Shares host kernel** |
| Isolation boundary | Hypervisor + hardware virtualization (strong) | Kernel namespaces/cgroups/seccomp (shared attack surface) |
| Startup | Seconds to minutes (boot an OS); microVMs ~100s of ms | **Milliseconds** (just a `clone` + `exec`) |
| Image size | GBs | MBs to 100s of MB (layered) |
| Overhead | VM exits, nested paging, guest OS memory | Near zero (a process) |
| Density | Tens per host | **Hundreds to thousands** |
| OS flexibility | Any OS | **Same kernel type only** (Linux containers need a Linux kernel; Docker Desktop on Mac/Windows secretly runs a Linux VM) |
| Typical use | Strong multi-tenant isolation, different OSes | Microservices, CI, packaging, dense deployments |

### 9.2.2 Linux Namespaces (Isolation: "What Can I See?")

A **namespace** gives a set of processes **their own private view** of one kind of global system resource. Created with `clone(flags)` / `unshare()`; joined with `setns()`; inspected in `/proc/<pid>/ns/` and `lsns`.

| Namespace | Flag | Isolates | Effect inside the container |
|-----------|------|----------|-----------------------------|
| **PID** | `CLONE_NEWPID` | Process ID space | The container's first process is **PID 1**; it can't see or signal host processes (the host sees it with a different PID) |
| **Mount (mnt)** | `CLONE_NEWNS` | Mount points / filesystem tree | Own root filesystem (via `pivot_root`); host mounts invisible |
| **Network (net)** | `CLONE_NEWNET` | Network devices, IPs, routing table, ports, iptables | Own `eth0` and `127.0.0.1`; two containers can both listen on port 80 |
| **UTS** | `CLONE_NEWUTS` | Hostname and domain name | Own hostname |
| **IPC** | `CLONE_NEWIPC` | SysV IPC, POSIX message queues | Shared-memory segments private |
| **User** | `CLONE_NEWUSER` | UID/GID mappings | **UID 0 inside maps to an unprivileged UID outside**: rootless containers |
| **Cgroup** | `CLONE_NEWCGROUP` | View of the cgroup hierarchy | Container sees its own cgroup as root |
| **Time** | `CLONE_NEWTIME` (Linux 5.6+) | Boot/monotonic clock offsets | Used mainly for checkpoint/restore |

```mermaid
flowchart TB
    subgraph HOST["Host kernel: one global view"]
        direction TB
        subgraph C1["Container 1 (processes)"]
            direction LR
            N1["PID ns<br/>sees PIDs 1..n"]
            N2["NET ns<br/>own eth0, IP"]
            N3["MNT ns<br/>own rootfs"]
            N4["UTS, IPC, USER ns"]
        end
        subgraph C2["Container 2 (processes)"]
            direction LR
            M1["PID ns"]
            M2["NET ns"]
            M3["MNT ns"]
            M4["UTS, IPC, USER ns"]
        end
        CG["cgroups limit CPU, memory, I/O, pids per container"]
    end
    C1 --- CG
    C2 --- CG
```

### 9.2.3 cgroups (Limits: "What Can I Use?")

**Control groups** organize processes into a **hierarchy** and apply **resource controllers**: **limit, prioritize, account for, and isolate** CPU, memory, block I/O, process counts, and more. Modern systems use **cgroup v2**: a single unified hierarchy at `/sys/fs/cgroup/`.

| Controller | Key v2 files | Behavior |
|------------|--------------|----------|
| **cpu** | `cpu.weight` (relative share under contention), **`cpu.max`** (`quota period`, e.g. `200000 100000` = 2 CPUs), `cpu.stat` (`nr_throttled`) | Weight: proportional sharing; **max: hard cap with throttling** (Chapter 3 case) |
| **memory** | **`memory.max`** (hard limit: exceed it and the **cgroup OOM killer** acts), `memory.high` (soft throttle/reclaim), `memory.min/low` (protection), `memory.current`, `memory.events` (`oom_kill` counter), `memory.stat` | Counts anon + page cache + kernel memory |
| **io** | `io.max` (bps/IOPS per device), `io.weight` | Rate-limit or prioritize disk I/O |
| **pids** | `pids.max` | Caps number of processes/threads: stops **fork bombs** and explains "unable to create native thread" |
| **cpuset** | `cpuset.cpus`, `cpuset.mems` | Pin to specific cores and NUMA nodes |

> [!warning] Common Trap
> **Namespaces ≠ cgroups ≠ security.** Namespaces *hide* things, cgroups *cap* things, and neither is a security boundary by itself. Real container security layers on: **Linux capabilities** (root's powers split into ~40 pieces; Docker drops most by default), **seccomp** (syscall allow-list, Chapter 1), **AppArmor/SELinux** (mandatory access control), **user namespaces/rootless**, read-only rootfs, and for hostile multi-tenant code, **VM-based sandboxes** (Firecracker, Kata) or **gVisor**. Running `--privileged` or mounting `/var/run/docker.sock` into a container is **effectively giving it root on the host**.

**What containers do *not* virtualize:** the **kernel** (shared; a kernel exploit hits everyone), kernel modules, most `sysctl`s, hardware, and (historically) views like `/proc/meminfo` and `/proc/cpuinfo` still show **host** values, which is why **JVMs must be container-aware** (JDK 10+ read cgroup limits; use `-XX:MaxRAMPercentage`; Chapter 3/6 cases).

### 9.2.4 Build a Container by Hand (No Docker)

```bash
# 0. Get a root filesystem (any tarball works; here: extracted from an Alpine image)
mkdir -p /tmp/rootfs && docker export "$(docker create alpine)" | sudo tar -C /tmp/rootfs -xf -

# 1. New PID, mount, UTS, IPC, network namespaces + change root, then run a shell
sudo unshare --pid --fork --mount --uts --ipc --net \
     chroot /tmp/rootfs /bin/sh -c 'mount -t proc proc /proc; hostname demo; echo "I am PID $$"; ps; ip addr'
#   Inside: PID 1, own hostname, no network interfaces except loopback (down),
#   only the processes of this namespace visible.

# 2. Put a process under cgroup v2 limits (systemd hosts: easiest via systemd-run)
sudo systemd-run --scope -p CPUQuota=50% -p MemoryMax=100M -p TasksMax=64 -- \
     sh -c 'while :; do :; done'          # spins, but capped at half a core
#   Inspect: systemd-cgls ; cat /sys/fs/cgroup/system.slice/run-*.scope/cpu.max

# 3. Inspect namespaces of any process
ls -l /proc/$$/ns            # one symlink per namespace type: same inode = same namespace
lsns -t pid -t net           # list namespaces on the host
sudo nsenter -t <PID> -n ip addr   # run a command inside another process's network namespace
```

That's **essentially what `runc` does**: `clone` with namespace flags, set up cgroups, `pivot_root` into the image's rootfs, drop capabilities, apply seccomp, `exec` the entrypoint.

### 9.2.5 Image Layers: overlayfs

A container image is a stack of **read-only layers** (each Dockerfile step) merged by **overlayfs** with a thin **writable upper layer**:

```mermaid
flowchart TB
    M["merged view (container's /)"] --> U["Upper dir: writable layer<br/>(container changes, deleted-file whiteouts)"]
    M --> L3["Lower layer 3: app code (read-only)"]
    M --> L2["Lower layer 2: dependencies (read-only)"]
    M --> L1["Lower layer 1: base OS files (read-only)"]
```

**Copy-up:** modifying a file from a lower layer **copies the whole file** into the upper layer first (file-level copy-on-write, cousin of Chapter 6's page-level CoW); deletes create **whiteout** markers. Consequences: layers are **shared between containers** (disk and page-cache efficiency), writing big files in the container layer is **slow and ephemeral**: use **volumes** for databases/logs. Layer ordering matters for **build caching** (put rarely changing steps first).

---

## 9.3 Docker and Kubernetes: Mapping to the Kernel

### 9.3.1 What `docker run` Does

```mermaid
sequenceDiagram
    autonumber
    participant CLI as docker CLI
    participant D as dockerd (daemon)
    participant C as containerd
    participant R as runc (OCI runtime)
    participant K as Linux kernel
    CLI->>D: docker run -m 512m --cpus 1 myimage
    D->>D: Pull image layers if absent, prepare overlayfs mount
    D->>C: Create and start container (OCI bundle: rootfs + config.json)
    C->>R: runc create/start
    R->>K: clone(CLONE_NEWPID, NEWNS, NEWNET, NEWUTS, NEWIPC [+NEWUSER])
    R->>K: Create cgroup, write memory.max=512M, cpu.max=100000 100000, add PID
    R->>K: Network: veth pair, move one end into the net namespace, attach other to bridge, NAT rules
    R->>K: pivot_root to the image rootfs, mount /proc /sys /dev
    R->>K: Drop capabilities, load seccomp filter, set uid/gid
    R->>K: execve(entrypoint)  (becomes PID 1 in the container)
    K-->>CLI: Container running: an ordinary process, visible on the host with its host PID
```

The **host sees the container's processes** in `ps` (with host PIDs), runs them through the **normal scheduler (CFS/EEVDF)**, and counts their memory in the cgroup. `docker stop` sends **`SIGTERM` to PID 1** (then `SIGKILL` after the grace period): hence the Chapter 1-2 lessons about PID 1, signals and zombie reaping (`--init`/`tini`).

### 9.3.2 Kubernetes Resource Settings to Kernel Mechanisms

| Kubernetes field | Kernel mechanism | Consequence |
|------------------|------------------|-------------|
| `resources.requests.cpu` | **`cpu.weight`** (shares) + scheduler placement | Only matters **under contention**; guarantees a proportional share |
| `resources.limits.cpu` | **`cpu.max`** (CFS bandwidth quota) | **Hard cap and throttling**: latency spikes with average CPU "fine" (Chapter 3) |
| `resources.limits.memory` | **`memory.max`** | Exceed it: **cgroup OOM kill, exit 137, `OOMKilled`** |
| `resources.requests.memory` | Scheduler placement (and `memory.min` protection with newer features) | Over-committing requests leads to node memory pressure and evictions |
| **QoS class** (Guaranteed / Burstable / BestEffort) | Sets **`oom_score_adj`** (Guaranteed about -997, BestEffort 1000) | Under node pressure BestEffort pods die first |
| `livenessProbe` | Restart on failure | The practical **deadlock recovery** (Chapter 5) |
| `securityContext` | Capabilities, seccomp, user namespace/`runAsNonRoot`, read-only root fs | Defense in depth |
| Pod = containers sharing namespaces | Containers in a pod **share the network (and optionally IPC/PID) namespace** via a "pause" container | Containers in a pod talk over `localhost` |

---

## 9.4 Essential Linux Debugging Mental Models for SDEs

### 9.4.1 The USE Method (Brendan Gregg)

For **every resource**, check **U**tilization (how busy), **S**aturation (queued/waiting work: the leading indicator of pain), **E**rrors. Systematically sweep CPU, memory, disk, network, instead of guessing.

| Resource | **Utilization** | **Saturation** | **Errors** |
|----------|-----------------|----------------|------------|
| **CPU** | `mpstat -P ALL 1`, `top` (`us+sy`) | **Run-queue length** > cores (`vmstat` `r`), PSI `/proc/pressure/cpu`, **cgroup throttling** | Machine-check logs (`dmesg`) |
| **Memory** | `free -m` (`available`!), `vmstat` | **Swap activity** (`si/so`), PSI memory, direct reclaim (`allocstall`), major faults | **OOM kills** (`dmesg -T | grep -i oom`), failed allocations |
| **Disk** | `iostat -x` (`%util`; unreliable on NVMe/virtual) | **`aqu-sz` and `await`** rising, PSI io | `dmesg` I/O errors, `smartctl` |
| **Network** | `sar -n DEV 1`, `ip -s link` | **Drops, retransmits, listen-queue overflow** (`ss -s`, `nstat`, `netstat -s`) | Interface errors, `CLOSE_WAIT`/timeouts |
| **File descriptors / threads / pids** | `ls /proc/<pid>/fd \| wc -l`, `ps -eLf \| wc -l` | Hitting `ulimit -n`, `pids.max` | "Too many open files", "unable to create native thread" |

### 9.4.2 The 60-Second Checklist (Netflix performance engineering)

```bash
uptime                       # 1. load averages (1/5/15 min): trend: getting worse or better?
dmesg -T | tail              # 2. OOM kills, hardware errors, TCP drops, kernel warnings
vmstat 1                     # 3. r (run queue), b (blocked), si/so (swap), cs, us/sy/id/wa/st
mpstat -P ALL 1              # 4. per-core: one hot core = single-threaded bottleneck / IRQ imbalance
pidstat 1                    # 5. per-process CPU (rolling): who is burning it?
iostat -xz 1                 # 6. disk: r/s w/s await aqu-sz %util
free -m                      # 7. memory: look at 'available', not 'free'
sar -n DEV 1                 # 8. network throughput per interface
sar -n TCP,ETCP 1            # 9. TCP: active/passive opens, retransmits
top                          # 10. final cross-check
```

### 9.4.3 Reading the Tools Like a Senior Engineer

**`top` / `htop`**
- **Load average** = average number of tasks **running + runnable + uninterruptible (`D`)** over 1/5/15 min. Compare to **core count** (`nproc`): load 16 on 16 cores is fully busy; on 4 cores it's 4x oversubscribed. Rising 1-min vs 15-min = getting worse. **High load with idle CPU = tasks stuck in `D` (I/O wait, NFS)** (Chapter 2).
- `%Cpu(s)`: **us** user, **sy** kernel (syscalls, drivers), **ni** nice, **id** idle, **wa** idle-waiting-on-I/O, **hi/si** hard/soft interrupts, **st** stolen by hypervisor. High `sy` points at syscall storms/lock contention (Chapter 1 and 4); high `si` at network packet processing; high `st` at a noisy neighbor.
- Per process: `VIRT` (reserved), `RES` (resident), `SHR` (shared), `S` state (`R, S, D, Z, T`), `%CPU` (>100% = multi-threaded). Keys: `1` per-core, **`H` per-thread** (find the hot thread, convert TID to hex for `jstack`), `M` sort by memory.

**`ps`**
```bash
ps aux --sort=-%mem | head                      # memory hogs
ps -eo pid,ppid,stat,wchan:20,cmd | awk '$3 ~ /D|Z/'   # stuck (D) or zombie (Z) processes + what they wait on
ps -eLf | grep java | wc -l                     # thread count of the JVM
ps -o pid,min_flt,maj_flt,rss,cmd -p <PID>      # page fault counts (Chapter 6)
```

**`vmstat 1`** columns: `procs r b` (runnable, blocked), `memory swpd free buff cache`, `swap si so` (**non-zero sustained = memory pressure/thrashing**), `io bi bo`, `system in cs` (interrupts and **context switches per second**), `cpu us sy id wa st`. First line is the **average since boot**: ignore it.

**`lsof` (list open files: *everything is a file* on Unix: sockets, pipes, devices)**
```bash
lsof -p <PID>                # all fds of a process
lsof -i :8080                # who is listening on / connected to port 8080
lsof +L1                     # deleted-but-still-open files (the 'disk full' mystery, Chapter 8)
lsof -u alice -a -i          # network connections of a user
ss -tlnp                     # listening TCP sockets + owning process (modern netstat)
ss -s                        # socket summary: estab, time-wait, close-wait counts
```

**`strace` (watch the system-call boundary from Chapter 1)**
```bash
strace -f -tt -T -p <PID>                    # follow threads, timestamps, time spent IN each syscall
strace -c -f -p <PID>                        # summary: which syscalls, counts, total time (Ctrl-C to print)
strace -e trace=network -p <PID>             # only socket calls
strace -e trace=openat,read,write -f ./app   # watch file access
strace -f -e trace=futex -c -p <PID>         # lock contention check (Chapter 4)
```
Look for: **a syscall that never returns** (the hang location), **`EAGAIN`/`ECONNREFUSED`/`ENOENT` storms** (misconfigured paths or dependencies), **many tiny `read`/`write`** (unbuffered I/O), **`futex` dominating** (contention). *Caution:* `strace` slows the target significantly (uses `ptrace`); on hot production paths prefer **`perf trace`** or **eBPF** tools.

**`perf`, flame graphs and eBPF (the senior toolbox)**
```bash
perf top -p <PID>                            # live hottest functions
perf record -F 99 -g -p <PID> -- sleep 30    # sample stacks, then:  perf report   (or make a flame graph)
perf stat -e context-switches,cpu-migrations,page-faults,cache-misses -p <PID> -- sleep 10
# bpftrace one-liner: which process opens which files, live
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'
# bcc tools: execsnoop (new processes), opensnoop, biolatency (disk latency histogram),
#            runqlat (scheduler run-queue latency), tcpconnect, tcpretrans, offcputime
```
**eBPF** runs *verified* sandboxed programs inside the kernel with low overhead: the modern way to observe production safely (Chapter 1).

### 9.4.4 Symptom-Driven Triage Flow

```mermaid
flowchart TD
    S["Service is slow or timing out"] --> L["uptime and vmstat 1: load vs cores,<br/>r, b, si/so, us/sy/wa/st"]
    L --> Q1{"CPU busy?<br/>(us+sy high, r > cores)"}
    Q1 -- "us high" --> P1["Profile user code:<br/>perf, async-profiler, flame graph;<br/>check GC; thread count vs cores"]
    Q1 -- "sy high" --> P2["strace -c / perf: syscall storms,<br/>futex contention, tiny I/O, KPTI cost"]
    Q1 -- "st high" --> P3["Noisy neighbor:<br/>move/resize instance"]
    Q1 -- "No" --> Q2{"wa high or D-state tasks?"}
    Q2 -- "Yes" --> P4["iostat -x, pidstat -d,<br/>fsync latency, NFS, cloud IOPS caps"]
    Q2 -- "No" --> Q3{"Swap in/out or OOM in dmesg?"}
    Q3 -- "Yes" --> P5["Memory: free -m available, PSI,<br/>RSS growth, cgroup memory.events,<br/>thrashing, THP, direct reclaim"]
    Q3 -- "No" --> Q4{"Throttled? (container cpu.stat)"}
    Q4 -- "Yes" --> P6["Raise/remove CPU limit,<br/>reduce threads"]
    Q4 -- "No" --> P7["Blocked on locks/network/dependencies:<br/>thread dumps x3 (jstack), ss -s, retransmits,<br/>connection pools, timeouts, DNS"]
```

> [!tip] Real-World Scenario: "p99 latency doubled after the deploy": a worked triage
> 1. `uptime`: load unchanged, so not a classic CPU saturation spike. 2. `vmstat 1`: `r` low, `cs` jumped 5x, `sy` up. 3. `pidstat -w`: **involuntary** switches high on the app. 4. `cat /sys/fs/cgroup/.../cpu.stat`: **`nr_throttled` climbing**: the new pod spec added a CPU **limit** of 2 cores while the JVM (sized from `availableProcessors()`) runs 16 GC/ForkJoin threads. 5. **Fix:** raise the limit or set `-XX:ActiveProcessorCount`, reduce pool sizes, keep requests. *Chapters 2, 3, 6 and 9 in one incident.*

---

## 9.5 Two End-to-End Traces from the OS's Perspective

### 9.5.1 "What Happens When You Run `ls` in a Terminal?"

```mermaid
sequenceDiagram
    autonumber
    participant U as You (keyboard)
    participant TTY as Kernel tty + line discipline
    participant SH as Shell (bash)
    participant K as Kernel
    participant LD as Dynamic linker ld.so
    participant LS as ls (after exec)
    U->>TTY: Keystrokes (hardware interrupts, driver, echo)
    TTY-->>SH: read() returns the line when Enter pressed
    SH->>SH: Parse, expand, search PATH (stat attempts) for /usr/bin/ls
    SH->>K: fork() (clone): child is a CoW copy of the shell
    K-->>SH: child PID returned to the parent
    SH->>K: Parent: wait4(child), shell blocks (Waiting state)
    Note over K: In the child: setpgid, dup2 for redirections, signals reset
    K->>K: Child: execve("/usr/bin/ls")
    Note over K: Check exec permission, read ELF header (or shebang),<br/>discard old address space, map segments with mmap (lazy),<br/>build stack with argv, envp, auxv, set PC to the entry
    K->>LD: Program interpreter ld.so runs first
    LD->>K: openat + mmap shared libraries (libc.so...), relocations
    LD->>LS: Jump to _start, __libc_start_main, main()
    LS->>K: Page faults load code pages on demand (minor/major)
    LS->>K: openat + getdents64 (read directory entries from the inode), fstat
    LS->>K: write(1, listing) to the tty
    K-->>U: Terminal driver renders text
    LS->>K: exit_group(0)
    K-->>SH: SIGCHLD, wait4 returns exit status (zombie reaped)
    SH->>TTY: Print prompt, read() again
```

**Key OS concepts exercised:** system calls and mode switches (Ch 1), `fork`/`exec`/`wait`, CoW, zombies (Ch 2), demand paging and page faults, shared libraries mapped once in the page cache (Ch 6), directory/inode lookup via dentry cache (Ch 8), tty and file descriptors 0/1/2, signals. **Lab:** `strace -f -tt bash -c ls 2>&1 | head -80` and `strace -c ls`.

### 9.5.2 "What Happens When You Type a URL and Press Enter?" (OS and Network-Stack View)

```mermaid
sequenceDiagram
    autonumber
    participant HW as Keyboard / NIC (hardware)
    participant K as Kernel (drivers, scheduler, TCP/IP stack)
    participant B as Browser (multi-process, user mode)
    participant DNS as DNS resolver
    participant S as Remote server
    HW->>K: Key interrupts, input subsystem, compositor delivers events
    K->>B: Browser UI process wakes (epoll), handles the keystrokes
    B->>K: getaddrinfo: read /etc/hosts, resolv.conf, socket(UDP), sendto
    K->>DNS: UDP/IP, route lookup, ARP/neighbor, NIC driver, DMA, wire
    B->>K: Browser thread blocks in epoll_wait: sleeps, CPU runs others
    DNS-->>K: Reply packet: NIC DMA into ring buffer, interrupt, NAPI softirq
    K->>K: UDP demux to the socket buffer, wake the browser thread
    B->>K: socket(TCP), connect(): kernel sends SYN, TCP state machine, 3-way handshake
    K->>S: SYN
    S-->>K: SYN-ACK, then ACK completes: connect() returns
    B->>B: TLS handshake in USER space (e.g. BoringSSL), send/recv over the socket
    B->>K: send() HTTP request: copy_from_user into socket send buffer
    K->>S: TCP segmentation (TSO offload), IP, NIC DMA out
    S-->>K: Response packets: interrupt, softirq, TCP reassembly, socket receive buffer
    K->>B: Wake browser (epoll), recv() copies bytes to user space
    B->>B: Network process hands data to a renderer process via IPC (Unix sockets/shared memory)
    B->>K: Renderer: page faults for new memory, mmap fonts/libs from page cache, GPU via ioctl
    K-->>HW: Display driver: frame presented
```

**Concepts to name while narrating:** keyboard **hardware interrupt** and driver (Ch 1), **multi-process architecture** and **IPC** (Ch 2), **blocking vs epoll** and thread sleeping while waiting (Ch 8), **DMA** and **NAPI/softirq** packet path (Ch 1, 8), **socket buffers** and the **copy** between kernel and user, **TCP state machine** in the kernel, **TLS in user space** (so no `sendfile` zero-copy for dynamic HTTPS), **page cache** and **demand paging** (Ch 6-7), **scheduler** waking threads when data arrives (Ch 3). Then say: *"the network side (DNS, TCP, TLS, HTTP, CDN, load balancers) is the HLD half of the same question."*

---

## 9.6 Top 20 Rapid-Fire FAANG/MANGO OS Interview Questions

> [!quote] How to use this list
> Practice each answer **out loud in under 60 seconds** using the **three-layer format**: *what the app does, what the kernel does, what the hardware does*, then a **trade-off or production consequence**. The "Deep dive" column points to the chapter section to revisit.

| # | Question | Crisp answer | Deep dive |
|---|----------|--------------|-----------|
| 1 | **Process vs thread?** | Process = program instance with its own address space and kernel resources (PCB). Thread = execution unit inside a process: shares code/heap/fds, has its own stack, registers, TLS. Threads: cheap switching and sharing but no isolation; processes: isolation but heavier and need IPC. In Linux both are `task_struct`s made by `clone` with different sharing flags. | Ch 2 |
| 2 | **What is a context switch? Why expensive?** | Saving one task's registers/PC/SP (and switching `CR3` for another process) and restoring another's. Direct cost µs; the bigger indirect cost is **cold caches and TLB**. Voluntary (blocking) vs involuntary (preempted); too many runnable threads causes thrash. | Ch 2 |
| 3 | **User mode vs kernel mode; why both?** | CPU privilege levels (Ring 3/0): privileged instructions and kernel memory only in Ring 0, enforced by hardware (privileged instructions, page-table U/S bit, timer interrupt). Protects the system from buggy/malicious apps; apps use **system calls** to cross. | Ch 1 |
| 4 | **How does a system call work?** | App puts the number in `RAX`, args in registers, executes `syscall`; CPU switches to Ring 0 at the kernel entry (`LSTAR`), kernel saves regs, dispatches via the syscall table, validates args, does the work, `sysret` back. May block (context switch). Cost is high enough that we batch (buffering, `epoll`, `io_uring`). | Ch 1 |
| 5 | **What is virtual memory and why?** | Each process gets a private contiguous address space mapped by the MMU to physical frames: isolation, relocation, lazy allocation, sharing, and running programs larger than RAM via demand paging. | Ch 6 |
| 6 | **Explain paging and the TLB.** | Fixed-size pages map to frames via multi-level page tables (x86-64: 4 levels, rooted at `CR3`); the TLB caches translations so most accesses avoid the 4-level walk. EAT at 99% hit ≈ 105 ns vs 141 ns at 90%. Huge pages extend TLB reach; PCID avoids flushes; unmaps cause TLB shootdowns. | Ch 6 |
| 7 | **Page fault: what happens? Minor vs major?** | MMU can't translate, exception to kernel with the faulting address; if address invalid, `SIGSEGV`; else allocate frame, zero-fill/map cached/CoW (**minor**, no I/O) or read from disk/swap (**major**, blocks); update PTE; **restart the instruction**. | Ch 6 |
| 8 | **What is thrashing?** | Combined working sets exceed RAM: constant faults, CPU idle, throughput collapses. Detect via swap activity, `wa`, major faults, PSI. Fix: reduce concurrency or memory, add RAM, working-set/PFF control, limits. | Ch 6 |
| 9 | **Deadlock: conditions and prevention?** | Mutual exclusion, hold-and-wait, no preemption, circular wait: all four needed. Prevent by breaking one: practically **global lock ordering** (also `tryLock`+back-off). Avoidance: Banker's. Detection: wait-for graph cycles (databases roll back a victim). Linux mostly ignores (Ostrich). | Ch 5 |
| 10 | **Mutex vs semaphore vs spinlock?** | Mutex: sleeping lock with ownership (futex fast path). Semaphore: counter for N resources or signaling, no owner. Spinlock: busy-wait, only for very short critical sections on multi-core or in interrupt context. Monitor = lock + condition variables (Java `synchronized`). | Ch 4 |
| 11 | **Solve producer-consumer.** | Bounded buffer protected by a lock with two conditions (not-full/not-empty), or semaphores `empty`, `full`, `mutex` (acquire counting semaphore before mutex). In Java: `BlockingQueue`. Always `while` around `wait`; bounded size gives back-pressure. | Ch 4 |
| 12 | **Preemptive vs non-preemptive; how does Linux schedule?** | Non-preemptive keeps the CPU until block/exit (FCFS, SJF); preemptive can take it away (RR, SRTF, priority). Linux: **CFS/EEVDF**: pick the task with the smallest weighted `vruntime` from a red-black tree; cgroups add weights/quotas; RT classes sit above. | Ch 3 |
| 13 | **Zombie vs orphan?** | Zombie: exited, parent hasn't `wait()`ed (holds a PID slot; fix the parent). Orphan: alive but parent died; re-parented to PID 1/subreaper. In containers PID 1 must reap and handle signals (`tini`). | Ch 2 |
| 14 | **fork vs exec vs clone; what is CoW?** | `fork` = clone the process (copy page tables, share frames read-only, copy on first write); `exec` = replace the image; `clone` = generalized creation with sharing flags (threads, containers). CoW makes fork cheap but can double memory (Redis `BGSAVE`). | Ch 2, 6 |
| 15 | **IPC mechanisms; which is fastest?** | Pipes/FIFOs, message queues, sockets (incl. Unix domain), signals, shared memory. **Shared memory** is fastest (no copies after setup) but you synchronize yourself. Sockets work across machines. | Ch 2 |
| 16 | **Blocking vs non-blocking vs async I/O; why epoll?** | Blocking sleeps through wait+copy; non-blocking returns `EAGAIN`; multiplexing waits on many fds; async has the kernel complete the I/O. **epoll** registers interest once and returns only ready fds (O(1) per event) vs select/poll O(N), enabling 100k+ connections per thread. `io_uring` = batched true async. | Ch 8 |
| 17 | **What is DMA and zero-copy?** | DMA lets devices transfer to/from RAM without CPU copying (CPU gets an interrupt at the end). `sendfile`/`transferTo` moves file to socket in the kernel: no user-space buffer, no CPU copies (Kafka, Nginx); TLS in user space defeats it. | Ch 8 |
| 18 | **Inode, hard vs soft links, journaling?** | Inode = metadata + block pointers (not the name); directories map names to inodes. Hard link: another name for the same inode (same FS); soft link: a path-holding file (can dangle). Journaling = write-ahead metadata log, commit, checkpoint, replay: consistent after a crash; use `fsync` for data durability. | Ch 8 |
| 19 | **Container vs VM; namespaces and cgroups?** | Container = process with **namespaces** (restricted view: pid, net, mnt, uts, ipc, user) and **cgroups** (limits: cpu, memory, io, pids) sharing the host kernel; VM has its own guest kernel on a hypervisor. Containers: fast, dense, weaker isolation; VMs: stronger isolation, heavier. | Ch 9 |
| 20 | **What happens when you type a URL / run a binary?** | Walk the traces in 9.5: keystroke interrupt, `fork`/`exec`/ld.so/page faults, DNS via UDP sockets, TCP handshake in the kernel, TLS in user space, epoll wake-ups, DMA and softirq packet path, copies to user space, IPC to the renderer, page-cache-backed mmap. | Ch 9 |

### Bonus Round: Five More That Separate Senior Candidates

| # | Question | Crisp answer |
|---|----------|--------------|
| 21 | **Why is load average high but CPU idle?** | Load counts runnable **and uninterruptible (`D`)** tasks; stuck I/O (NFS, dying disk) inflates it. Find `D` tasks with `ps`, check `iostat`, `dmesg`. |
| 22 | **Why was my container `OOMKilled` though the heap is small?** | RSS includes metaspace, thread stacks, direct buffers, code cache, native/glibc arenas; cgroup `memory.max` counts them (plus page cache pressure). Use NMT, `memory.stat`, `MaxRAMPercentage`, cap direct memory and threads. |
| 23 | **CPU is 50% but latency is terrible. Why?** | **CFS bandwidth throttling** (`cpu.max`), run-queue saturation on a few cores, lock contention, GC pauses, or `%steal`. Check `cpu.stat nr_throttled`, `mpstat -P ALL`, `pidstat -w`. |
| 24 | **What is priority inversion?** | A low-priority task holds a lock needed by a high-priority one while a medium task preempts the holder; fix with **priority inheritance** (Mars Pathfinder). |
| 25 | **What is eBPF and why does it matter?** | Verified, sandboxed programs run inside the kernel (tracing, networking, security) without modules or reboots: safe production observability (`bpftrace`, bcc, Cilium, Falco). |

---

## 9.7 The Final Prep Kit

### 9.7.1 One-Page Course Map

```mermaid
flowchart TB
    HW["HARDWARE: CPU (PC, SP, registers, MMU, TLB, timer), RAM, disk/SSD, NIC, DMA"]
    CH1["Ch 1: user/kernel mode, interrupts, syscalls, boot, kernel types"]
    CH2["Ch 2: processes, threads, PCB, context switch, fork/exec, IPC"]
    CH3["Ch 3: scheduling: FCFS, SJF, SRTF, RR, MLFQ, CFS/EEVDF, throttling"]
    CH4["Ch 4: races, atomics, mutex, semaphore, monitor, classic problems"]
    CH5["Ch 5: deadlock: Coffman, RAG, Banker's, detection, Java fixes"]
    CH6["Ch 6: virtual memory: paging, TLB, page faults, CoW, thrashing"]
    CH7["Ch 7: replacement: FIFO/LRU/OPT/Clock, Belady, LRU cache, reclaim"]
    CH8["Ch 8: file systems, inodes, journaling, disk scheduling, epoll, zero-copy"]
    CH9["Ch 9: VMs, containers (namespaces + cgroups), debugging, interview execution"]
    HW --> CH1 --> CH2 --> CH3 --> CH4 --> CH5
    CH1 --> CH6 --> CH7 --> CH8 --> CH9
    CH2 --> CH6
    CH4 --> CH5
```

### 9.7.2 Cross-Chapter Connections (the Senior-Level Moves)

| Production symptom | Concepts that explain it |
|--------------------|--------------------------|
| Latency spikes at 3 AM | Page cache eviction (Ch 7), major faults (Ch 6), `fsync`/writeback stalls (Ch 8) |
| p99 up, CPU "fine" | CFS throttling (Ch 3, 9), run-queue saturation, GC + threads (Ch 2), lock contention (Ch 4) |
| OOMKilled | cgroup memory accounting, overcommit, RSS composition (Ch 6, 9) |
| Hung service, zero CPU | Deadlock/thread-pool starvation (Ch 4-5), `D` state I/O (Ch 2, 8), dead dependency |
| Thousands of connections stall | Blocked event loop, fd limits, epoll semantics (Ch 8) |
| Redis latency spike | `fork` + CoW + THP (Ch 2, 6), AOF `fsync` policy (Ch 8) |
| Kernel update broke boot | initramfs/driver, GRUB, boot chain (Ch 1) |
| "Disk full" with free space | Deleted-open files, inode exhaustion (Ch 8) |

### 9.7.3 A Study Plan (4 Weeks to Interview-Ready)

| Week | Focus | Output |
|------|-------|--------|
| **1** | Ch 1-3: redraw diagrams from memory; do all labs (`strace`, `vmstat`, `pidstat`); hand-compute scheduling tables | Explain syscall + context switch + CFS aloud in 5 minutes |
| **2** | Ch 4-5: **code** counter fixes, bounded buffer, readers-writers, dining philosophers, deadlock + fixes without looking | 3 clean Java solutions in 20 minutes each |
| **3** | Ch 6-7: translate addresses, EAT math, FIFO/LRU/OPT/Clock dry runs; write the LRU cache twice (manual + `LinkedHashMap`) | LRU in 12 minutes; Belady example from memory |
| **4** | Ch 8-9: Selector loop, `sendfile` story, namespaces/cgroups demo, USE triage drills, **mock interviews** with the Top 20 | Full mock: 20 questions in 60 minutes |

### 9.7.4 Interview Communication Playbook

1. **Clarify** the scenario (workload, OS, language, scale) before diving in.
2. **State the model first** ("a process is...", "a deadlock needs four conditions...") then mechanism, then **trade-off**.
3. **Use the three layers**: app/runtime, kernel, hardware.
4. **Anchor with a number or an example** (page-cache hit vs miss, EAT 105 vs 141 ns, 640 vs 236 head movement, 9 vs 10 faults).
5. **Tie to production**: name the tool you'd use (`strace -c`, `jstack`, `iostat -x`, `cpu.stat`) and the first metric you'd look at.
6. **Admit limits** ("this varies by kernel version; modern kernels use EEVDF/MGLRU") and offer the next level of depth.
7. **Code**: narrate invariants ("while, not if"; "acquire counting semaphore before mutex"; "node stores key for eviction"), then complexity, then thread-safety, then testing.

### 9.7.5 Last-Night Checklist

- [ ] Draw: syscall sequence, process state diagram, context switch, page-table walk with TLB, page fault flow, `epoll` flow, container creation.
- [ ] Recite: four Coffman conditions, three CS requirements, five I/O models, namespaces list and cgroup files.
- [ ] Numbers: scheduling averages (FCFS 8.75 / SJF 7.75 / SRTF 6.5 / RR 11.75 WT), replacement faults (15 / 12 / 9), disk head movement (640 / 236 / 331 / 382 / 299 / 322), Belady (9 vs 10), TLB EAT (105 vs 141 ns).
- [ ] Code from memory: bounded buffer, LRU cache, dining philosophers (ordering), deadlock fix (`tryLock`), CAS loop.
- [ ] Commands: `top -H`, `vmstat 1`, `iostat -xz 1`, `pidstat -w`, `strace -c -f -p`, `lsof +L1`, `ss -s`, `jstack`, `cat /sys/fs/cgroup/.../cpu.stat`.

---

## 9.8 Chapter 9 Cheat Sheet

> [!summary] Key Takeaways
> 1. **VM** = guest kernel on a hypervisor (VT-x/EPT/virtio, VM exits cost); **container** = host-kernel process with **namespaces** (pid, mnt, net, uts, ipc, user, cgroup, time) and **cgroups** (cpu, memory, io, pids). Containers are faster and denser; VMs isolate better. MicroVMs (Firecracker) blend both.
> 2. **Docker** = overlayfs image layers + `runc` doing `clone`, cgroups, `pivot_root`, capabilities, seccomp, `exec`. **Kubernetes** limits map to `cpu.max` (throttling) and `memory.max` (OOMKilled, 137); requests map to `cpu.weight`/placement; QoS maps to `oom_score_adj`.
> 3. **Debug with USE** (utilization, saturation, errors) per resource; run the **60-second checklist**; read `top`, `vmstat`, `iostat`, `ps` `D`/`Z`, `lsof`, `strace -c`, `perf`, eBPF; prefer **saturation** signals (run queue, `aqu-sz`, swap, throttling).
> 4. **Two end-to-end traces** (run a binary, type a URL) exercise nearly every chapter: rehearse them with the **three-layer** answer.
> 5. Ship answers as **model, mechanism, trade-off, production tool**.

### Flashcards

Container vs VM in one line?::A container is a host-kernel process restricted by namespaces and limited by cgroups; a VM runs its own guest kernel on a hypervisor.
Name the Linux namespaces.::PID, mount, network, UTS, IPC, user, cgroup, time.
What does cgroup memory.max do?::Hard memory limit; exceeding it triggers the cgroup OOM killer (OOMKilled, exit 137).
Kubernetes limits.cpu maps to?::cgroup cpu.max (CFS bandwidth quota), causing throttling when exceeded.
Kubernetes requests.cpu maps to?::cpu.weight (relative share under contention) plus scheduling placement.
What does runc do?::Creates namespaces and cgroups, pivot_roots into the image rootfs, drops capabilities, applies seccomp, and execs the entrypoint.
What is overlayfs copy-up?::Modifying a lower-layer file copies it into the writable upper layer first.
Why is --privileged dangerous?::It grants all capabilities and devices, effectively root on the host.
VM exit?::The CPU leaving guest mode to run the hypervisor for a privileged or I/O event; the main virtualization overhead.
What is EPT/NPT?::Hardware nested page tables translating guest-physical to host-physical addresses; TLB misses can need up to 24 memory references.
USE method?::For each resource check Utilization, Saturation, Errors.
Which vmstat columns reveal memory pressure?::si and so (swap in/out), plus b, wa and free/cache trends.
Why avoid strace on hot production paths?::It uses ptrace and slows the target; prefer perf trace or eBPF.
What do you check first for p99 latency with low CPU?::Container throttling (cpu.stat), run-queue/lock contention, GC pauses, steal time, blocked dependencies.
Name two things containers do not isolate.::The kernel itself (shared) and, by default, hardware/most sysctls; /proc views may show host values.

### Self-Check
- [ ] I can contrast VMs and containers at the kernel level and explain VM exits and EPT.
- [ ] I can list namespaces/cgroup controllers, and trace `docker run` into `clone` + cgroups + `pivot_root`.
- [ ] I can map Kubernetes requests/limits/QoS to kernel mechanisms and diagnose throttling and OOMKilled.
- [ ] I can run the 60-second checklist and interpret `top`, `vmstat`, `iostat`, `strace -c`, `lsof`.
- [ ] I can narrate "run a binary" and "type a URL" in 3-5 minutes using the three-layer format.
- [ ] I can answer the Top 20 in under a minute each.

---

> [!success] The guide is complete (Chapters 1 to 9)
> Next steps for your vault: (1) create each `[[Wikilink]]` as an atomic note and link it to HLD notes (caching, queues, load balancers, Kafka), LLD notes (thread pools, LRU, rate limiter) and DSA notes (heaps, red-black trees, graphs for deadlock detection); (2) enable the **Spaced Repetition** plugin to drill every flashcard block; (3) run the labs on a real Linux machine; (4) do timed mock interviews from the Top 20.
> Tell me if you want any of these next: a **coding drill pack** (Java problems with solutions: thread-safe rate limiter, print-in-order, H2O, read/write cache), a **mock interview script** with follow-ups, a **one-page printable cheat sheet**, or **deep-dive appendices** (networking stack, TCP internals, NUMA, real-time Linux).

<!-- ============ END OF GUIDE | CHAPTERS 1-9 COMPLETE ============ -->
