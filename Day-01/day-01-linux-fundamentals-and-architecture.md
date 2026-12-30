# Day 01 — Linux Fundamentals and System Architecture

**Date:** 30 December 2026  
**Learning track:** Linux → Networking → Python → SRE / AI Infrastructure  
**Scope:** Operating system fundamentals, Linux architecture, CPU topology, memory hierarchy, procfs, system load and kernel modules.

## Why I started with Linux

My long-term goal is to move from DevOps into infrastructure software engineering, AI SRE, AIOps and platform engineering. Before working with Kubernetes, distributed systems or GPU clusters, I want to understand the operating system on which those systems run.

A large part of infrastructure troubleshooting ultimately comes back to CPU scheduling, memory allocation, storage, networking or process isolation. Restarting a service might restore availability temporarily, but it does not necessarily explain what went wrong. My objective is to understand the underlying mechanisms, interpret evidence from the operating system and eventually diagnose incidents independently.

These are my notes from the first study session after setting up my Linux lab. I have included the outputs I actually observed, followed by my interpretation and the production relevance of each concept. Additional commands that I have not yet executed are marked as follow-up exercises. All outputs are point-in-time observations; they will naturally change between sessions.

---

## Table of contents

1. [Lab environment](#1-lab-environment)
2. [What is an operating system?](#2-what-is-an-operating-system)
3. [Linux kernel vs distribution](#3-linux-kernel-vs-distribution)
4. [Linux architecture and kernel subsystems](#4-linux-architecture-and-kernel-subsystems)
5. [Kernel architecture and modularity](#5-kernel-architecture-and-modularity)
6. [CPU architecture and topology](#6-cpu-architecture-and-topology)
7. [CPU cache and memory hierarchy](#7-cpu-cache-and-memory-hierarchy)
8. [Endianness](#8-endianness)
9. [NUMA and hardware locality](#9-numa-and-hardware-locality)
10. [CPU capabilities and vulnerability reporting](#10-cpu-capabilities-and-vulnerability-reporting)
11. [The procfs and sysfs kernel interfaces](#11-the-procfs-and-sysfs-kernel-interfaces)
12. [Reading memory statistics](#12-reading-memory-statistics)
13. [Load average and scheduling entities](#13-load-average-and-scheduling-entities)
14. [Uptime and CPU idle accounting](#14-uptime-and-cpu-idle-accounting)
15. [Kernel modules and dependencies](#15-kernel-modules-and-dependencies)
16. [System libraries, shell and utilities](#16-system-libraries-shell-and-utilities)
17. [Production SRE applications](#17-production-sre-applications)
18. [Command reference and reproducibility](#18-command-reference-and-reproducibility)
19. [Session progress and next steps](#19-session-progress-and-next-steps)
20. [References](#20-references)

---

## 1. Lab environment

I am using Ubuntu Server as a separate Linux guest on my Apple Silicon MacBook. The guest runs under QEMU with hardware virtualization through UTM. I access it over SSH from the Mac terminal.

| Component | Configuration |
|---|---|
| Host | MacBook Air M4, macOS, 16 GB RAM |
| Virtualization | UTM / QEMU, ARM64 hardware virtualization |
| Guest operating system | Ubuntu 24.04.5 LTS (Noble Numbat) |
| Running kernel | `6.8.0-163-generic` |
| Guest CPU architecture | `aarch64` |
| Virtual CPU configuration | 4 logical CPUs; 1 virtual socket, 4 cores, 1 thread/core |
| Assigned memory | 4 GiB |
| Virtual storage | 40 GiB, LVM-backed root filesystem |
| Access | SSH |
| Recovery point | Powered-off disk snapshot, `baseline-ubuntu-24.04-clean` |

The machine is a controlled learning environment, not an actual production server. All CPU topology and physical-hardware-related information in these notes should be interpreted as **guest-visible** information. A vCPU is a virtual execution resource scheduled by the host; it is not automatically an exclusive physical core.

I verified the environment before these lessons and installed a basic SRE toolkit, including Git, GCC, htop, sysstat, strace, lsof, tcpdump, dig, iperf3, stress-ng and fio. I also checked that there were no failed systemd units after reboot. The machine has an initial disk snapshot so that I can return to a known baseline later. A snapshot is not an independent backup; restoring it can discard newer work.

```mermaid
flowchart TD
    A["MacBook Air M4 (host)"] --> B["UTM / QEMU hardware virtualization"]
    B --> C["Ubuntu Server ARM64 (guest)"]
    C --> D["Linux kernel and virtual hardware"]
    E["Mac Terminal SSH client"] -->|"Private lab connection"| F["OpenSSH in Ubuntu"]
    F --> G["Bash shell"]
    G --> H["Linux commands and practical labs"]
```

The installation steps are not part of this chapter. The rest of this document starts with the operating system concepts I studied after installation.

## 2. What is an operating system?

A computer contains hardware such as a CPU, RAM, disk, network interface and possibly GPUs. Hardware alone does not provide a convenient, safe environment for several independent applications to run together. An operating system provides the necessary abstractions and coordinates access to these resources.

For example, an application needs to read a file. Instead of programming every detail of a specific storage controller, it can request a file operation using an operating system interface. The kernel checks access permissions, resolves the filesystem object and obtains the data through the appropriate subsystem. This allows different applications to use a consistent API across many kinds of storage hardware.

The OS also allows programs to coexist. If multiple tasks need CPU time, the scheduler allocates execution time among runnable tasks. If applications need memory, the kernel manages virtual address spaces, page mappings and physical memory. Process isolation prevents an ordinary program from arbitrarily accessing another program's private memory.

### Core responsibilities

| Responsibility | What I expect from the operating system | Infrastructure example |
|---|---|---|
| CPU management | Scheduling runnable tasks and coordinating execution | Several web services share a server |
| Process management | Creating, tracking and terminating tasks | A service starts new workers |
| Memory management | Virtual memory, protection and allocation of physical pages | A database builds an in-memory cache |
| Storage management | Filesystems, block I/O and caching | Logs are persisted to disk |
| Device management | Communication with devices through drivers | Linux accesses a NIC or GPU |
| Network management | Sockets, protocol processing and routing | A service accepts TCP connections |
| Security | Access control, resource isolation and permission enforcement | A service account cannot read another user's files |
| Resource accounting | Tracking utilization and applying resource limits | A container has a memory limit |

The kernel provides the privileged mechanisms, while user-space services and tools build a usable operating system around them.

### Why this matters in an SRE role

Consider a server running an API, a database and a monitoring agent. A latency problem could originate in any of these applications or in the shared resources beneath them. For example, the API may wait for CPU time, the database may wait for storage, or the monitoring agent may consume excessive memory.

My first responsibility during an incident is not to assume which subsystem is at fault. I need to gather evidence and determine whether the constraint is capacity, saturation, an error, an application dependency or a configuration issue.

## 3. Linux kernel vs distribution

Linux, in the strict technical sense, is the kernel. Ubuntu is a Linux distribution: a complete operating environment assembled from the kernel, system libraries, utilities, an init system, package management and applications.

Different distributions can use the same upstream kernel release while shipping different configurations, patches and packages. Conversely, a single distribution release can support multiple kernel releases. The operating system release and the running kernel are not the same version number.

| Linux kernel | Linux distribution |
|---|---|
| Core privileged software | Complete operating environment |
| Scheduling, memory, networking, filesystems, drivers | Kernel plus user-space software and services |
| Exposes system calls | Provides administration and application tools |
| Can be configured and built independently | Packages, updates and maintains software for users |

Examples of distributions include Ubuntu, Debian, Red Hat Enterprise Linux, Rocky Linux, Fedora and Alpine Linux. They differ in areas such as package management, support policy, default libraries and service configuration.

### Practical verification

Commands executed in the guest:

```bash
uname -s
uname -r
cat /etc/os-release
uname -m
nproc
```

Observed output (selected fields):

```text
$ uname -s
Linux

$ uname -r
6.8.0-163-generic

$ cat /etc/os-release
PRETTY_NAME="Ubuntu 24.04.5 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION="24.04.5 LTS (Noble Numbat)"
VERSION_CODENAME=noble
ID=ubuntu
ID_LIKE=debian

$ uname -m
aarch64

$ nproc
4
```

Meaning of the kernel release `6.8.0-163-generic`:

- `6.8.0`: the base kernel release string used for this Ubuntu kernel series.
- `163`: Ubuntu's kernel ABI number in this release naming scheme, not the upstream Linux patch version.
- `generic`: the Ubuntu general-purpose kernel flavour.

The kernel package may include distribution-specific security and maintenance updates even when the base version string stays the same. I should not infer patch status solely from the upstream-looking portion of a version number.

`/etc/os-release` describes the installed user-space distribution. `uname -r` reports the kernel that is running now, which may differ from a newer kernel sitting on disk awaiting a reboot.

The value from `nproc` indicates processing units available to the current process. It matches the four guest logical CPUs in my lab. On constrained workloads, CPU affinity or other resource restrictions can make available CPU information differ from the system-wide topology.

## 4. Linux architecture and kernel subsystems

For learning purposes I picture a layered system: hardware, the kernel, system libraries, system utilities and applications. These are not rigid dependency layers: applications can use libraries or call kernel interfaces without launching a shell, and libraries are themselves user-space code.

```mermaid
flowchart TD
    subgraph U["User space"]
        A["Applications: Python, Nginx, databases"]
        B["Shell and tools: Bash, ps, ls"]
        C["Libraries: libc and other shared libraries"]
        A --> C
        B --> C
    end
    C -->|"System-call interface when needed"| K
    A -. "Direct kernel interface when needed" .-> K
    subgraph K["Kernel space"]
        direction LR
        S["Scheduler"]
        M["Memory manager"]
        V["VFS / filesystems"]
        N["Network stack"]
        D["Device drivers"]
        X["Security and isolation"]
    end
    K --> H["Physical or virtual hardware: CPU, RAM, disk, NIC"]
```

### 4.1 Hardware

- **CPU:** executes machine instructions.
- **RAM:** holds active instructions and data, including memory pages used by processes.
- **Storage:** persists data across restarts.
- **NIC:** supports communication over a network.
- **GPU:** executes highly parallel computation.
- **MMU:** hardware that participates in virtual address translation and access protection using mappings managed by the operating system.

The OS does not execute every application instruction itself. Ordinary instructions execute directly on the CPU in an unprivileged execution mode. The kernel is involved when services requiring privileged operations are requested, when hardware events occur and when the scheduler needs to manage execution.

### 4.2 Scheduler

The scheduler decides which runnable task runs on a logical CPU and when. Linux schedules tasks (including threads), not just entire applications as indivisible units. A multithreaded application may have several runnable tasks.

If there are more runnable threads than usable CPUs, some must wait. CPU affinity can limit CPUs on which a task may run. Cgroups can restrict the CPU bandwidth available to a group of tasks. Both concepts become important when troubleshooting containers.

### 4.3 Memory manager

The kernel maintains mappings between virtual and physical memory, handles allocation and reclaim and enforces memory protection. It also manages file caching and swap where configured.

An application asking for memory does not necessarily receive all corresponding physical RAM immediately. The memory manager may allocate physical pages when they are first needed. I will study this in detail under demand paging, page faults, copy-on-write and memory reclaim.

### 4.4 VFS and storage

The Virtual Filesystem layer provides common abstractions for filesystem operations. A program can open, read or write a file without having to understand the internal format of every filesystem.

The layer underneath may be an ext4 filesystem backed by a virtual disk, a network filesystem, or a virtual interface such as procfs. I saw the distinction directly when reading `/proc/cpuinfo`: it behaves like a readable file even though it is not a normal persistent disk file.

### 4.5 Networking

The networking subsystem handles operations such as sockets, packets, routing and transport protocols. A user-space application can communicate with a remote endpoint using sockets while the kernel handles many of the underlying networking mechanisms.

Networking will be a separate deep-dive phase. For this chapter it is enough to recognize that an application-level timeout can reflect an issue somewhere below the application.

### 4.6 Drivers and security

Drivers communicate with devices through hardware-specific or virtual-device interfaces. Security mechanisms enforce access restrictions, such as file permissions, capabilities and process isolation. Application security also requires correct user-space configuration; the kernel cannot guarantee safe behavior for every application by itself.

### Example: a container memory limit

Kubernetes and container runtimes rely on Linux cgroups to account for resources and enforce limits. Suppose a workload has a 512 MiB memory limit. The kernel accounts for the memory charged to the relevant cgroup, attempts reclaim when required and can trigger a cgroup OOM event if a charge cannot be satisfied within the limit. A process may be killed. If the container's main process is killed by this event, Kubernetes may report the container as `OOMKilled`.

A node can therefore have plenty of free RAM while one container suffers an OOM event. Node capacity and the container's enforced limit are different constraints. I will reproduce this safely in a later cgroup lab; it was not induced in today's session.

## 5. Kernel architecture and modularity

Operating systems organize privileged services differently. The architecture influences communication, isolation and implementation complexity.

| Architecture | Organization | Examples |
|---|---|---|
| Monolithic | Major OS services run in kernel space | Linux |
| Microkernel | Small privileged core; more services can run as separate user-space processes | QNX, MINIX 3 |
| Hybrid | Combines elements of both approaches | XNU, Windows NT |

These categories are simplified descriptions rather than precise performance rankings. Actual reliability and performance depend on implementation and workload.

```mermaid
flowchart LR
    subgraph MON["Monolithic"]
        direction TB
        MU["Applications in user space"] --> MK["Kernel: scheduler, memory, VFS, drivers, networking"]
        MK --> MH["Hardware"]
    end
    subgraph MIC["Microkernel model"]
        direction TB
        IU["Applications"] --> IS["User-space services"]
        IS -->|"IPC"| IK["Minimal privileged kernel"]
        IK --> IH["Hardware"]
    end
```

Linux is a **modular monolithic kernel**. Its major subsystems execute in privileged kernel space, but additional functionality can be built as loadable kernel modules. A driver compiled into the kernel is already present; a driver packaged as a loadable module may be loaded when needed. Being modular does not mean that a module runs in a separate isolated process. A faulty privileged module can affect the entire kernel.

Some hybrid kernels keep substantial functionality in kernel space for performance or compatibility while retaining architectural ideas associated with microkernels.

### Loadable kernel modules

A loadable kernel module is commonly used to add support for a device, filesystem or other kernel functionality at runtime, provided the kernel supports it and the module is compatible and accepted by system policy.

A module must not be confused with a user-space package. A package can distribute a module, but installing a package does not automatically prove that its module is loaded or that the hardware is functional.

This distinction is relevant to GPU infrastructure. Installing a GPU user-space utility is different from ensuring that the appropriate GPU kernel driver is loaded and that the device is accessible. Section 15 records my first module inspection.


## 6. CPU architecture and topology

### 6.1 How to inspect CPU information

I executed:

```bash
lscpu
```

Selected observed output:

```text
Architecture:          aarch64
CPU op-mode(s):        64-bit
Byte Order:            Little Endian
CPU(s):                4
On-line CPU(s) list:   0-3
Vendor ID:             Apple
Model name:            -
Model:                 0
Thread(s) per core:    1
Core(s) per socket:    4
Socket(s):             1
Stepping:              0x0
BogoMIPS:              48.00
NUMA node(s):          1
NUMA node0 CPU(s):     0-3
```

I use this command to identify the processor architecture, logical CPU count, guest topology, cache information and reported hardware features. The output represents what Linux can see. In a VM, it cannot automatically reveal the host's physical core types, physical CPU placement or complete cache layout.

| Field | Interpretation |
|---|---|
| Architecture | Instruction-set architecture exposed to the guest |
| CPU op-mode(s) | Supported execution mode(s) reported |
| Byte Order | Endianness used by the running system |
| CPU(s) | Logical CPUs exposed to the guest |
| On-line CPU(s) list | CPU identifiers currently online |
| Vendor ID | Processor vendor as exposed to Linux |
| Model / stepping | Hardware identification fields, possibly virtualized |
| Threads per core | Guest-reported logical hardware threads per core |
| Cores per socket | Guest-reported cores per virtual socket |
| Sockets | Guest-reported processor packages or topology groups |
| BogoMIPS | Timing calibration value; not a meaningful performance benchmark |
| NUMA nodes | Memory locality domains exposed to the guest |

### 6.2 ARM64 vs x86-64

My Mac uses Apple Silicon, and the Ubuntu guest uses ARM64. The name `aarch64` refers to the 64-bit Arm architecture. For x86-64 systems, Linux often reports `x86_64`; package and container ecosystems may use the name `amd64`.

| ARM64 / AArch64 | x86-64 / AMD64 |
|---|---|
| 64-bit Arm instruction set | 64-bit x86 instruction set |
| Apple M-series, AWS Graviton, NVIDIA Grace | Intel Xeon, AMD EPYC |
| Linux packages and executables must target ARM64 unless translated | Linux packages and executables must target x86-64 unless translated |

A 64-bit architecture has an instruction set and register/addressing model; it does not imply that every processor exposes all 2^64 virtual or physical addresses. Actual implemented address widths vary.

For infrastructure engineering the most practical issue is binary compatibility. A container image can contain an architecture-specific executable even if its Dockerfile looks portable. Running an AMD64-only image on an ARM64 worker may require emulation and can fail if no translation is available. Multi-architecture images, architecture labels and correct build targets are therefore important.

For AI infrastructure, the host CPU architecture also matters when installing GPU runtime libraries and choosing compatible container images. GPU computation is not inferred merely from the host architecture; compatible GPU hardware and software are required.

### 6.3 Sockets, cores, hardware threads and vCPUs

On a physical server, a socket connects a processor package to the motherboard. A core is a CPU execution unit. Simultaneous multithreading (SMT), when supported, exposes multiple logical execution contexts per core. Those logical threads share some core resources, so doubling logical CPUs through SMT does not guarantee double the throughput.

A vCPU is the virtual processor presented by a hypervisor. Its execution is scheduled onto underlying host resources. My guest topology contains one socket, four cores and one thread per core.

```mermaid
flowchart TD
    S["Virtual socket 0"]
    S --> C0["Core 0"]
    S --> C1["Core 1"]
    S --> C2["Core 2"]
    S --> C3["Core 3"]
    C0 --> P0["Logical CPU 0"]
    C1 --> P1["Logical CPU 1"]
    C2 --> P2["Logical CPU 2"]
    C3 --> P3["Logical CPU 3"]
```

For a uniform topology:

```text
Logical CPUs = sockets × cores per socket × threads per core

My lab:
1 × 4 × 1 = 4 logical CPUs
```

Example only: a dual-socket server with 16 cores per socket and two threads per core exposes 64 logical CPUs if all are online. This arithmetic is not a performance model. CPU pinning, heterogeneity, SMT sharing, virtualization scheduling and CPU quotas can affect actual throughput. It is also important to distinguish physical cores from the resources visible to a specific process.

### 6.4 Extended topology output

I ran:

```bash
lscpu -e
```

Observed table:

| CPU | NODE | SOCKET | CORE | L1d:L1i:L2 | ONLINE |
|---:|---:|---:|---:|---|---|
| 0 | 0 | 0 | 0 | 0:0:0 | yes |
| 1 | 0 | 0 | 1 | 0:0:0 | yes |
| 2 | 0 | 0 | 2 | 0:0:0 | yes |
| 3 | 0 | 0 | 3 | 0:0:0 | yes |

Each row is one logical CPU. All four are online, in socket 0 and NUMA node 0, with distinct reported core IDs.

The cache column contains cache **identifiers**, not cache capacities. Identical IDs here reflect the exposed virtual topology; I cannot infer the real M4 cache associations and sizes from this table. When available, `lscpu -C` reports cache details; physical measurements require a suitable physical or otherwise accurately exposed environment.

### 6.5 Reading CPU information via procfs

I also ran:

```bash
cat /proc/cpuinfo
```

It returned four blocks, one for each logical CPU. Selected fields from the block for CPU 0:

```text
processor        : 0
BogoMIPS         : 48.00
CPU implementer  : 0x61
CPU architecture : 8
CPU variant      : 0x0
CPU part         : 0x000
CPU revision     : 0
```

The other blocks have processor IDs 1, 2 and 3, and similar exposed capability information. The Features line contains a substantial list of instruction-set extensions.

- Processor is the logical CPU index.
- BogoMIPS is not the clock frequency or a throughput measurement.
- Implementer 0x61 corresponds to the Apple vendor reported in the earlier lscpu output.
- Architecture, variant, part and revision are identification fields provided to the guest. They do not constitute an exact model specification for the host CPU.

`lscpu` formats topology and related information from kernel interfaces. `/proc/cpuinfo` is a direct kernel-provided view containing processor-specific fields. The output layout varies across architectures.

## 7. CPU cache and memory hierarchy

Processors execute instructions much faster than they can retrieve data from many forms of storage. Cache memory exploits the fact that programs frequently access recently used data and nearby memory locations.

The following is a conceptual hierarchy, not a measurement of my VM or the M4.

```text
       +----------------+
       | CPU registers  |   Smallest, fastest direct CPU storage
       +----------------+
       |    L1 cache    |   Often split into instruction and data caches
       +----------------+
       |    L2 cache    |   Intermediate on-processor cache
       +----------------+
       |    L3 cache    |   Larger/shared on many designs (if present)
       +----------------+
       |      RAM       |   Main memory
       +----------------+
       |    SSD/disk    |   Persistent storage, not a CPU cache
       +----------------+
       Capacity tends to increase and access speed tends to decrease downward.
```

Actual processor designs can include different cache levels and sharing arrangements. Disk is shown as a further level in the overall storage hierarchy, not as a CPU-addressable cache level.

### Cache concepts

- **L1d:** first-level data cache, used when loading or storing data.
- **L1i:** first-level instruction cache, used for instruction fetch.
- **L2:** additional cache level that can reduce requests to more distant levels.
- **L3:** often a last-level cache shared across multiple cores on certain designs.
- **Cache hit:** requested information exists in the relevant cache level.
- **Cache miss:** the request must be satisfied from another cache or memory.
- **Temporal locality:** recently accessed data is likely to be reused.
- **Spatial locality:** nearby data is likely to be accessed in the near future.
- **Cache line:** a block of bytes transferred or tracked as a cache unit.
- **Cache coherence:** hardware mechanisms keep shared memory values coherent across multiple CPU caches, subject to the architecture's memory ordering model.

A cache miss can increase execution time. A workload with poor locality may perform less work per CPU second even if CPU utilization is high. That is why utilization alone does not explain application performance.

### SRE / AI relevance

A CPU serving an AI workload may spend time tokenizing, scheduling requests, preparing tensors or copying data. Slow execution in those CPU-side stages can starve downstream GPU computation. Cache pressure, memory bandwidth or poor locality may matter even if the GPU itself is healthy.

This is a conceptual failure mode, not a measured GPU incident in my lab. Later I want to investigate CPU cycles, instructions, cache misses and workload latency with supported performance counters and profiling tools. A virtual machine may expose only some counters, so measurements must be qualified.

## 8. Endianness

The `lscpu` result reports Little Endian. Endianness refers to the order in which bytes of a multi-byte value are stored or serialized.

Example value: hexadecimal 0x12345678.

| Memory address | Big Endian | Little Endian |
|---|---:|---:|
| Address + 0 | 12 | 78 |
| Address + 1 | 34 | 56 |
| Address + 2 | 56 | 34 |
| Address + 3 | 78 | 12 |

The numeric value is the same. What changes is its representation as consecutive bytes. Big Endian stores the most significant byte first. Little Endian stores the least significant byte first.

This matters for binary interoperability: network protocols, executable formats and binary data exchanges may define a specific byte order. Standard Internet network byte order for multi-byte integer fields is Big Endian, although individual application protocols may specify their own encoding.

When debugging a binary protocol I must interpret the bytes according to the protocol specification, not assume that they follow the CPU's native endianness.

This is an introductory concept; practical packet analysis and byte-order conversions will be studied during networking and system programming.

## 9. NUMA and hardware locality

NUMA stands for Non-Uniform Memory Access. In some multiprocessor systems, memory is organized in locality domains. Accessing memory local to a CPU's domain can have different latency and bandwidth characteristics from accessing memory in another domain.

My observed output:

```text
NUMA node(s):           1
NUMA node0 CPU(s):      0-3
```

My VM exposes one NUMA node. I cannot use it to claim that I tested real cross-socket memory locality.

```mermaid
flowchart LR
    subgraph N0["NUMA node 0 — illustrative"]
      A["CPU group 0"] -->|"Local memory access"| R0["RAM 0"]
    end
    subgraph N1["NUMA node 1 — illustrative"]
      B["CPU group 1"] -->|"Local memory access"| R1["RAM 1"]
    end
    A <-->|"Interconnect"| B
    A -. "Remote memory access" .-> R1
    B -. "Remote memory access" .-> R0
```

Two NUMA nodes can exist on a server without mapping exactly one-to-one to CPU sockets, depending on the hardware and configuration. The diagram is a simplified example.

### AI infrastructure relevance

On multi-socket GPU servers, different GPUs and NICs may be closer to different CPU or memory domains. CPU-to-GPU transfer efficiency depends on hardware topology, data placement and the application. Poor locality can reduce bandwidth or increase latency for CPU-side preprocessing, communication and data transfers.

When I reach GPU infrastructure, I will study CPU affinity, NUMA-aware allocation, PCIe topology and GPU communication. Linux-only measurements from this ARM64 guest cannot validate GPU locality or physical NUMA performance. Those tests require appropriate hardware and tools.

## 10. CPU capabilities and vulnerability reporting

### 10.1 Feature flags

Feature flags communicate instruction-set extensions and capabilities that Linux exposes to programs. The screenshot showed flags including these:

| Flag | Purpose |
|---|---|
| fp | Floating-point instructions |
| asimd | Advanced SIMD vector operations |
| aes | AES-related cryptographic instructions |
| sha1, sha2 | SHA-related cryptographic instructions |
| crc32 | CRC32 instructions |
| atomics | Arm Large System Extensions atomic instructions |
| fphp | Half-precision floating-point instructions |
| i8mm | Integer 8-bit matrix multiplication extension |
| bf16 | Bfloat16-related instruction support |
| bti | Branch Target Identification support |

SIMD means Single Instruction, Multiple Data: an instruction operates on multiple elements in a vector register. Matrix and reduced-precision instruction extensions can be useful for optimized numerical workloads, including some CPU inference paths.

These flags describe the guest-visible CPU feature set. They do not tell me that an application actually uses a feature, that it achieves a particular throughput or that an NVIDIA GPU is present.

### 10.2 Vulnerability reporting

The lscpu output included:

| Vulnerability | Guest-reported status |
|---|---|
| Meltdown | Not affected |
| MDS | Not affected |
| Retbleed | Not affected |
| Spectre v1 | Mitigation; __user pointer sanitization |
| Spectre v2 | Mitigation; CSV2, but not BHB |
| Speculative Store Bypass | Vulnerable |

This is a report of kernel-assessed CPU vulnerability and mitigation status, not a malware scan or a complete host-security assessment. Some classes of CPU vulnerabilities exploit microarchitectural effects associated with speculative execution. Their applicability and mitigations are architecture-, firmware- and kernel-dependent.

A status of Not affected, Mitigation or Vulnerable needs to be interpreted for the specific vulnerability and threat model rather than treating every status label as equivalent. The precise Spectre v2 text in my output matters: it has a qualification regarding BHB. The VM's reported status is not necessarily the status of the host.

An inspection-only follow-up command, not yet run in today's session:

```bash
grep -H . /sys/devices/system/cpu/vulnerabilities/*
```

I will revisit speculative execution, security mitigation trade-offs and hardware trust boundaries in a later chapter. I did not change any kernel mitigation settings today.


## 11. The procfs and sysfs kernel interfaces

One of the most useful observations from this session was that Linux exposes significant kernel information through file-like interfaces. I can inspect those interfaces using simple commands even on a system without a full monitoring stack.

- **procfs**, typically mounted at `/proc`, exposes process information and many system-wide kernel statistics and controls.
- **sysfs**, typically mounted at `/sys`, exposes kernel objects, devices, topology and related attributes.
- Neither should be confused with a directory of ordinary persistent documents. Reading certain attributes invokes kernel-backed operations; some interfaces also accept writes that change kernel behavior. Today I used read-only commands.

### 11.1 Why a readable file has size zero

I ran:

```bash
ls -lh /proc/cpuinfo
```

Observed output:

```text
-r--r--r-- 1 root root 0 Dec 30 15:03 /proc/cpuinfo
```

| Part | Meaning |
|---|---|
| - | Presented as a regular file |
| r--r--r-- | Owner, group and others have read permission; no write or execute permission shown |
| 1 | Reported link count |
| root root | Owner and group |
| 0 | Reported size in bytes |
| Dec 30 15:03 | Displayed timestamp in that guest's timezone |
| /proc/cpuinfo | Path |

The interesting part is the zero-byte size. Reading the file with cat still produced all the CPU information. In this case, the size metadata is not a precomputed count of the characters that the kernel will generate during a read. A tool that assumes every file's reported size equals the number of bytes readable would make a wrong assumption here.

```mermaid
flowchart TD
    A["cat /proc/cpuinfo"] --> B["User-space program calls kernel file interfaces"]
    B --> C["Virtual Filesystem (VFS)"]
    C --> D["procfs handler"]
    D --> E["Kernel-generated CPU information"]
    E --> F["Data returned to user space"]
    F --> G["Terminal via stdout"]
```

The exact system calls and implementation details will be investigated with strace in a later lesson. The diagram deliberately shows the general data path rather than pretending to be a recorded syscall trace.

Follow-up command to count bytes returned from the virtual file:

```bash
wc -c /proc/cpuinfo
```

### 11.2 Other useful procfs paths

| Path | What I can inspect |
|---|---|
| /proc/cpuinfo | CPU identifiers and instruction capabilities |
| /proc/meminfo | Memory counters |
| /proc/loadavg | System load summary |
| /proc/uptime | Elapsed uptime and accumulated idle time |
| /proc/stat | CPU and other kernel statistics |
| /proc/interrupts | Interrupt statistics, when exposed |
| /proc/modules | Loaded kernel modules |
| /proc/PID/status | Process information for a numeric PID |
| /proc/PID/fd | File descriptors of a process, subject to permissions |
| /proc/sys | Kernel parameters, some writable |

I have not explored every path in this list during the first session. Process descriptors, permissions, kernel parameters and CPU counters will be covered in their respective chapters.

One corresponding sysfs path used in the learning material is `/sys/devices/system/cpu/online`, which reports the currently online CPU range.

### 11.3 Pipelines and output filtering

I used the command:

```bash
cat /proc/meminfo | head -10
```

The shell creates a pipe that connects the standard output of cat to the standard input of head. The cat process reads the procfs file, while head selects the first ten lines and writes them to standard output.

A pipe is an input/output connection, not a sequential temporary-file operation. The shell arranges the necessary file descriptor redirections; commands can run concurrently. I will study shell execution, file descriptors, exit status and how pipelines behave under failure in a later lesson.

For a single file the shorter equivalent is:

```bash
head -n 10 /proc/meminfo
```

The original pipeline was useful because it introduced the pattern I will later use for filtering diagnostic output. I also used `lsmod | head -15`; because the header is one of the displayed lines, that command returned a header plus up to 14 module entries, not necessarily 15 modules.

## 12. Reading memory statistics

The source is `/proc/meminfo`. I executed:

```bash
cat /proc/meminfo | head -10
```

Observed output:

```text
MemTotal:        3995124 kB
MemFree:         3626276 kB
MemAvailable:    3690012 kB
Buffers:           20204 kB
Cached:           174656 kB
SwapCached:            0 kB
Active:           181712 kB
Inactive:          47808 kB
Active(anon):      47444 kB
Inactive(anon):        0 kB
```

Linux uses the historical label kB for these memory counters, counting 1024-byte units. For this table I converted using 1024 kB per MiB and 1024 MiB per GiB.

| Metric | Raw value (kB) | Converted value | Interpretation |
|---|---:|---:|---|
| MemTotal | 3,995,124 | 3.81 GiB | Usable RAM seen by the kernel |
| MemFree | 3,626,276 | 3.46 GiB | RAM currently unused |
| MemAvailable | 3,690,012 | 3.52 GiB | Estimated capacity available for new workloads without swapping |
| Buffers | 20,204 | 19.7 MiB | Temporary block-related buffering |
| Cached | 174,656 | 170.6 MiB | Memory used by page cache plus certain shared-memory data |
| SwapCached | 0 | 0 MiB | Pages in RAM that also retain a valid swap copy |
| Active | 181,712 | 177.5 MiB | Pages categorized as active for memory management |
| Inactive | 47,808 | 46.7 MiB | Pages categorized as inactive |
| Active(anon) | 47,444 | 46.3 MiB | Active anonymous pages |
| Inactive(anon) | 0 | 0 MiB | Inactive anonymous pages |

These fields are not ten disjoint buckets that can be added together. Some counters overlap. For example, the active anonymous counter is part of the broader active memory accounting.

### 12.1 MemTotal

The VM was configured with 4 GiB of RAM. MemTotal is lower because it reflects usable memory after certain reserved memory and kernel regions are excluded. It is not proof that a memory module is defective or that UTM failed to allocate memory.

### 12.2 MemFree vs MemAvailable

MemFree is currently unused memory. MemAvailable is a kernel estimate that accounts for free memory, reclaimable memory and the need to retain some memory for normal system operation. It aims to estimate the capacity that new programs could use without swapping. It is not a guarantee that a specific allocation will succeed.

```text
Available / Total = 3690012 / 3995124 ≈ 92.4%
```

At the time of the screenshot the guest had substantial available memory. It would be incorrect to state that all remaining 7.6% was exclusively application memory. Kernel allocations, reserved operating capacity and non-reclaimable memory can contribute.

A container may also have an independent cgroup memory limit, even when the node's MemAvailable is high.

### 12.3 Buffers and cache

Linux uses memory to reduce unnecessary I/O. Cached file data may be reused without a storage read. Under pressure, some cached data may be reclaimable. Not all Cached memory is immediately discardable: dirty pages might need writeback, and tmpfs/shared-memory-related accounting has different reclaim behavior.

I should not equate low MemFree with memory exhaustion. An idle page cache is useful; manually dropping caches just to make the free-memory figure larger may reduce performance.

### 12.4 SwapCached

A memory page may have been swapped out earlier and later read back into RAM while retaining a valid copy in swap. Keeping that copy may avoid rewriting the page if it is reclaimed again without modification.

SwapCached = 0 only tells me that this particular counter was zero at the observed instant. It does not, by itself, establish whether swap is configured or whether swap I/O occurred earlier. I would inspect `free -h`, `swapon --show` and interval data from `vmstat` for a broader view.

### 12.5 Active, inactive, anonymous and file-backed memory

The active/inactive accounting is related to the kernel's page aging and reclaim mechanisms. Inactive does not mean unused. Active does not mean permanently pinned. The specific reclaim implementation depends on the kernel and configuration.

Anonymous pages generally represent process memory not backed by an ordinary file, such as much of an application's heap and stack. Some memory mappings are file-backed and can be reclaimed differently from anonymous pages. Anonymous pages may need swap if they are to be evicted while retaining content.

This distinction helps when diagnosing whether a server's memory consumption comes mainly from application memory, file access or another subsystem. Full analysis needs additional counters beyond the first ten lines.

### 12.6 Production example — low free memory

Hypothetical server:

| Metric | Value |
|---|---:|
| Total RAM | 16 GiB |
| MemFree | 0.5 GiB |
| MemAvailable | 9 GiB |

I would not declare an OOM incident based on MemFree alone. I would gather evidence on memory availability, allocation pressure, swapping, application latency, OOM logs and cgroup limits.

Read-only investigation commands for a later practice lab:

```bash
free -h
vmstat 1 5
cat /proc/pressure/memory
swapon --show
```

These commands provide different perspectives. A single reading is not a full diagnosis. Pressure stall information, for example, reports time lost because of contention, whereas free presents a capacity summary.

I did not induce memory pressure in this session. Page tables, TLBs, page faults, OOM selection, memory fragmentation, NUMA allocation and cgroup v2 memory controls remain separate topics.

## 13. Load average and scheduling entities

I executed:

```bash
cat /proc/loadavg
```

Observed output:

```text
0.06 0.02 0.00 1/144 1219
```

| Field | Value | Interpretation |
|---|---|---|
| First | 0.06 | 1-minute load average |
| Second | 0.02 | 5-minute load average |
| Third | 0.00 | 15-minute load average |
| Fourth (before slash) | 1 | Currently runnable scheduling entity count |
| Fourth (after slash) | 144 | Total existing scheduling entities |
| Fifth | 1219 | Most recently created process ID as reported by the interface |

Load average tracks runnable tasks and tasks in uninterruptible sleep, using decaying averages associated with the 1-, 5- and 15-minute time constants. It is not a literal CPU utilization percentage and not simply a count of running user-space applications.

The 1/144 field is an instantaneous indicator from the kernel's scheduling accounting; threads contribute to scheduling entity counts. The task executing the measurement can itself contribute to runnable activity.

### 13.1 Interpreting a four-CPU system

My guest has four logical CPUs and a one-minute load of just 0.06. This indicates very low load at the time of the observation.

For a simplified CPU-bound workload with no additional constraints:

| Load average | Interpretation on four logical CPUs |
|---:|---|
| 1 | Approximately one runnable task on average |
| 4 | Around four runnable tasks on average, broadly comparable to CPU concurrency capacity |
| 8 | Around eight tasks on average; some may need to wait if all are CPU-bound |

These are teaching examples, not exact utilization estimates or an assertion that all CPUs are continuously busy. Linux load also includes uninterruptible tasks. CPU quota, CPU affinity, heterogeneous cores, SMT and virtualization can make four logical CPUs an imperfect throughput benchmark.

```text
Illustrative CPU-only case

4 runnable tasks for 4 CPUs:
CPU0 [ task A ] CPU1 [ task B ] CPU2 [ task C ] CPU3 [ task D ]

8 runnable tasks for 4 CPUs:
CPU0 [ task A ] CPU1 [ task B ] CPU2 [ task C ] CPU3 [ task D ]
Waiting: task E, task F, task G, task H
```

The scheduler can switch which runnable task runs on each CPU. The example does not imply static assignment or a round-robin scheduling algorithm.

### 13.2 High load with low CPU utilization

A task may enter uninterruptible sleep while waiting for certain kernel events, commonly I/O. If many tasks are blocked this way, the system load average can be high even while CPU utilization is low. Restarting processes without investigating the blocking dependency can make this problem harder to diagnose.

A more reliable investigation correlates:

- Load average for aggregate demand.
- Per-CPU utilization and scheduler information for CPU activity.
- Task states for runnable and uninterruptible tasks.
- Storage and network metrics to identify waiting dependencies.
- Application latency and errors to establish user-visible impact.

Read-only commands for the next CPU troubleshooting lab (not measured as part of today's recorded load observation):

```bash
uptime
mpstat -P ALL 1 5
vmstat 1 5
ps -eo pid,stat,comm,wchan:24
iostat -xz 1 5
```

The details of each command, including how to interpret interval sampling, will be covered later. No stress workload was required to produce the screenshot's low load values.

## 14. Uptime and CPU idle accounting

I executed:

```bash
cat /proc/uptime
```

Observed output:

```text
2610.56 10426.86
```

Both values are measured in seconds.

- The first value is elapsed guest system uptime, including suspend time as accounted for by the kernel.
- The second value is accumulated idle time across CPU idle accounting.

The output indicates approximately 43 minutes 30 seconds of uptime. A cumulative idle value can be greater than elapsed wall time because several CPUs can be idle simultaneously.

Assuming four CPUs were continuously online throughout the observed interval:

```text
Elapsed uptime:           2610.56 s
Theoretical CPU seconds:  2610.56 × 4 = 10442.24 s
Accumulated idle:         10426.86 s
Illustrative idle ratio:  10426.86 / 10442.24 × 100 ≈ 99.85%
```

This rough calculation is meaningful only as a guest-level cumulative illustration, and it assumes the time bases and CPU availability align. CPU hotplug, suspend and accounting differences can invalidate that simplification. It is not an instantaneous CPU utilization reading, and it does not show whether macOS or an unrelated host application was busy.

For current performance I prefer interval-based sampling (for example, mpstat over several seconds), with awareness of guest versus host measurements.

## 15. Kernel modules and dependencies

At the end of today's practical session I executed:

```bash
lsmod | head -15
```

The visible output from my machine was:

```text
Module                    Size  Used by
uas                      32768  0
usb_storage              90112  1 uas
input_leds               12288  0
joydev                   36864  0
hid_generic              12288  0
usbhid                   86016  0
hid                     184320  2 usbhid,hid_generic
qrtr                     49152  2
cfg80211               1261568  0
binfmt_misc              28672  1
snd_hda_codec_generic   114688  1
snd_hda_intel            57344  0
snd_intel_dspcfg         20480  1 snd_hda_intel
snd_hda_codec           212992  2 snd_hda_codec_generic,snd_hda_intel
```

The header and values may vary with kernel configuration and loaded drivers. The list is a partial snapshot, not every module on the machine.

### 15.1 Interpreting the columns

- Module: the module's name.
- Size: reported module size in bytes, not the module's disk file size or a complete accounting of runtime memory allocated by its code.
- Used by: reference count and named dependent modules when available. The count is not necessarily the number of named modules or the number of users or devices.

Example:

```text
usb_storage    90112    1 uas
```

The listed module uas depends on usb_storage. The named dependency indicates a relationship between loaded modules.

```mermaid
flowchart TD
    U["uas"] -->|"Depends on"| S["usb_storage"]
    H1["usbhid"] -->|"Depends on"| H["hid"]
    H2["hid_generic"] -->|"Depends on"| H
```

It would be unsafe to assume that a module can be unloaded merely because its reference count is zero. Module removal depends on whether unloading is supported, module policy, device state, reference tracking and other constraints.

### 15.2 Visible modules and their purpose

| Module | Purpose |
|---|---|
| uas | USB Attached SCSI transport support |
| usb_storage | USB mass storage support |
| input_leds | Input device LED support |
| joydev | Joystick compatibility interface |
| hid_generic | Generic Human Interface Device driver |
| usbhid | USB HID transport |
| hid | HID subsystem |
| qrtr | Qualcomm IPC Router protocol support |
| cfg80211 | Wireless networking configuration subsystem |
| binfmt_misc | Miscellaneous executable format handler support |
| snd_hda_codec_generic | Generic high-definition audio codec support |
| snd_hda_intel | HD Audio controller driver |
| snd_intel_dspcfg | Audio DSP configuration support |
| snd_hda_codec | HD Audio codec infrastructure |

A driver may be loaded even if no corresponding physical device is attached. UTM presents virtual devices and the guest may load supporting modules for them. The presence of an Intel-named HD Audio driver on ARM64 is not proof that the host CPU is Intel. Driver names refer to supported interfaces or hardware families, not necessarily the CPU architecture.

### 15.3 Module lifecycle and useful commands

| Command | Purpose | Session status |
|---|---|---|
| lsmod | List loaded kernel modules | Executed |
| modinfo MODULE | Inspect module metadata | Planned next |
| modprobe MODULE | Load a module and dependencies | Concept only |
| insmod FILE.ko | Insert a specified module file | Concept only |
| rmmod MODULE | Request removal of a module | Concept only |
| modprobe -r MODULE | Remove a module while considering dependencies | Concept only |

Module lifecycle discussion is not authorization to load or unload drivers on a production machine. Unloading an active network, filesystem or storage driver can interrupt service, and incompatible modules can destabilize a system.

The next practical step is inspection rather than modification:

```bash
modinfo usb_storage
modinfo uas
```

I will inspect filename, description, license, aliases, dependencies and version compatibility fields when the output is available. These commands were assigned after the last screenshot and remain unexecuted in the recorded session. Kernel module building and debugging are also deferred.

### 15.4 Why modules matter for AI infrastructure

On a compatible NVIDIA GPU host, a failure to access the GPU could relate to driver loading, driver/kernel version compatibility, device discovery, permissions, container runtime integration, scheduling or application configuration. Inspecting the loaded driver is one part of that investigation.

For a later GPU lab, useful checks would include driver/module inspection, PCI device discovery and GPU health tools such as nvidia-smi on a suitable machine. I did not run these GPU checks here. My Mac's ARM64 Linux VM has not been configured with an NVIDIA GPU, so it cannot reproduce an NVIDIA GPU-driver incident.

## 16. System libraries, shell and utilities

These concepts were introduced in today's Linux architecture discussion. Deeper practical verification will follow.

### Libraries

A system library lets applications reuse functions through a defined interface. glibc is a major C library in Ubuntu. An application may call a function that performs work entirely in user space or that invokes a system call when a privileged kernel service is needed.

For example memory allocation libraries can manage already-mapped memory internally, and may request additional address space from the kernel when needed. It is wrong to assume every library call triggers a system call.

The following will show the shared libraries associated with a trusted local executable:

```bash
ldd /usr/bin/ls
```

This is a planned follow-up, not a recorded output. I will avoid using ldd on untrusted executables and will study linking and binary analysis in a later chapter.

### Shell vs terminal

- A terminal is the interface through which I enter commands and see program output.
- A shell interprets command syntax, performs expansion and redirection, and launches commands or runs its builtins.
- SSH allows my Mac terminal to communicate with a remote shell on the Linux guest.
- A shell is not the kernel. Applications and services can operate without an interactive shell.

My typical remote prompt is:

```text
sunny@sre-linux-lab-01:~$
```

The username is sunny, the hostname identifies the lab VM, tilde represents the home directory in this prompt, and the dollar sign conventionally represents a non-root shell. A prompt is customizable; it is not a trustworthy security check by itself.

Commands planned for verifying the configured login shell and current shell process:

```bash
echo $SHELL
ps -p $$
```

The SHELL variable generally identifies the configured login shell, not necessarily the shell currently interpreting a command. The shell expands $$ to an associated shell PID; in a normal interactive Bash session it allows ps to identify that shell.

The deeper boundaries between user and kernel space, privileged execution, exceptions, system calls and shell command execution remain for the next session.

## 17. Production SRE applications

As part of my learning, I want to connect the fundamentals to the way I would investigate a real incident. These examples are hypothetical scenarios based on the concepts above; I have not simulated these failures in my lab yet.

### 17.1 An application slows down after a traffic increase

**Observation:** Application request latency increases and the node reports a high load average.

My first step would be to establish the size and CPU capacity of the affected machine. I would need to distinguish CPU saturation from tasks accumulating while waiting on storage or other kernel resources.

```bash
nproc
lscpu
cat /proc/loadavg
mpstat -P ALL 1 5
vmstat 1 5
ps -eo pid,stat,comm,wchan:24
iostat -xz 1 5
```

I would approach the evidence as follows:

| Observation | Hypothesis to investigate |
|---|---|
| High load and high CPU usage across all CPUs | CPU-bound workload or excessive runnable threads |
| High load and one heavily utilized CPU | Single-thread bottleneck, affinity or uneven work distribution |
| High load with many tasks in state D | Blocking kernel operations, potentially storage or network-backed I/O |
| High load inside a constrained container | CPU quota throttling or insufficient assigned capacity |
| Increased application latency but low guest CPU usage | Another bottleneck, upstream dependency, host contention or application-level locking |

I would compare these findings with request throughput, latency percentiles, error rates and deployment changes. CPU capacity alone is not enough to establish a root cause. For example, scaling out may reduce genuine compute contention but will not necessarily fix an overloaded shared database.

### 17.2 Linux reports very little free memory

**Observation:** A memory alert triggers because free memory is below a static threshold.

I would distinguish free RAM from available RAM before deciding that a node is running out of memory.

```bash
free -h
cat /proc/meminfo
vmstat 1 5
cat /proc/pressure/memory
swapon --show
```

The questions I would ask are:

- Is available memory declining over time?
- Is the workload allocating anonymous memory faster than it can release it?
- Is Linux using RAM as file cache?
- Is the system spending significant time reclaiming memory?
- Is a container approaching its own memory limit even if the node is healthy?
- Is swap activity contributing to a latency increase?

A meaningful remediation must follow the evidence. For instance, a growing application heap requires a different investigation from harmless filesystem caching. I would not clear the page cache or reboot a healthy server just to change MemFree.

### 17.3 Software runs on one server but fails on another

**Observation:** A container image or downloaded executable is rejected on my ARM64 lab.

```bash
uname -m
lscpu
cat /etc/os-release
```

A candidate cause is an incompatible instruction-set architecture. I would check the binary or image architecture separately, rather than assuming that installing the same distribution on two machines makes every binary interchangeable. Other causes may include missing shared libraries, missing CPU features or an incompatible executable format.

This is particularly important when building container images on Apple Silicon and deploying them to an x86-64 Kubernetes cluster. Multi-platform images should contain the appropriate manifest entries and platform-specific binaries. I will cover the build and verification workflow during the container and Kubernetes portion of the learning plan.

### 17.4 A GPU is not accessible on an AI infrastructure node

**Observation:** An AI workload cannot initialize a GPU even though the server is expected to have an accelerator attached.

At the Linux level I would first establish whether the machine sees the expected device and whether the driver is available and loaded. On a genuine supported NVIDIA GPU server, the following could contribute to that investigation:

```bash
uname -r
lspci
lsmod
modinfo nvidia
nvidia-smi
```

The final two commands require the relevant NVIDIA software to be present. They are examples for a GPU-enabled server and are not expected to provide GPU information on my current Apple Silicon Ubuntu VM.

A driver appearing in lsmod does not guarantee that the complete GPU stack is healthy. I would separately inspect driver/device compatibility, kernel logs, permissions, the GPU container runtime, Kubernetes device discovery, resource requests and scheduling. I would use that evidence to narrow the failure domain before changing driver versions or restarting components.

### 17.5 A workload scales poorly on a large multi-socket machine

**Observation:** Adding CPU workers gives little improvement in throughput and increases latency.

On a physical NUMA server, one hypothesis is inefficient locality: processes or threads running on CPUs remote from the memory holding their working set. Cache contention and memory bandwidth saturation are other possibilities; adding workers can make either problem worse.

```bash
lscpu
lscpu -e
lscpu -C
```

CPU topology is an initial clue, not proof of a locality problem. NUMA-aware measurements and workload-specific profiling are needed to validate this hypothesis. Hardware topology must also be combined with process placement and cgroup constraints.

This distinction is relevant to AI inference systems that move large amounts of data between CPU memory and accelerators. My single-NUMA-node VM is suitable for learning the concepts but cannot reproduce the physical topology of a large accelerator server.

### My takeaway

The Linux interfaces I explored today are the beginning of the diagnostic chain. I should establish what the OS can see, understand which subsystem produced a metric, determine whether it is an instantaneous value or an accumulated counter, and corroborate it with other observations before I recommend a fix.

## 18. Command reference and reproducibility

The following commands are the recorded practical exercises from today's post-installation lesson, in approximately the order in which I explored them. They can be executed from an interactive shell inside my Ubuntu VM, either directly through UTM or over SSH from macOS. They are read-only inspection commands.

| Command | What I learned from it |
|---|---|
| `uname -s` | Kernel name |
| `uname -r` | Running kernel release |
| `cat /etc/os-release` | Distribution identity and release |
| `uname -m` | Machine architecture |
| `nproc` | Processing units available to the current process |
| `lscpu` | Architecture, CPU count, topology, flags and vulnerability report |
| `lscpu -e` | Per-logical-CPU topology and online status |
| `cat /proc/cpuinfo` | Kernel-provided per-CPU information |
| `ls -lh /proc/cpuinfo` | File metadata and permissions for a virtual procfs entry |
| `cat /proc/meminfo \| head -10` | First ten kernel memory statistics |
| `cat /proc/loadavg` | Load averages, scheduling entities and last-created PID |
| `cat /proc/uptime` | Elapsed uptime and cumulative CPU idle time |
| `lsmod \| head -15` | Partial list of loaded kernel modules and dependencies |

### Reproducing my lab observations

```bash
uname -s
uname -r
cat /etc/os-release
uname -m
nproc

lscpu
lscpu -e
cat /proc/cpuinfo
ls -lh /proc/cpuinfo

cat /proc/meminfo | head -10
cat /proc/loadavg
cat /proc/uptime

lsmod | head -15
```

I would expect the structure of these outputs to be similar on a comparable Ubuntu system, but not the precise numbers. Kernel releases, CPU flags, virtual device topology, module sizes, memory counters, process IDs and load values vary across machines and over time.

### Additional inspection commands to practise later

| Command | Planned purpose |
|---|---|
| `modinfo usb_storage` | Inspect the USB storage module metadata |
| `modinfo uas` | Inspect the UAS module metadata |
| `lscpu -C` | View cache information exposed by the guest |
| `wc -c /proc/cpuinfo` | Compare readable content length with reported procfs metadata |
| `cat /sys/devices/system/cpu/online` | Inspect the online-CPU list via sysfs |
| `ldd /usr/bin/ls` | Inspect shared library dependencies of a trusted binary |
| `echo "$SHELL"` | Inspect my configured login shell |
| `ps -p $$` | Identify my current interactive shell process |
| `mpstat -P ALL 1 5` | Measure interval-based CPU utilization |
| `vmstat 1 5` | Observe runnable tasks, memory, swap and CPU counters |

These are not recorded results from today's session. Some were introduced as examples while others are useful extensions of the material. I will run and document them as I progress.

## 19. Session progress and next steps

I started this session with a working Ubuntu server and finished with a foundational understanding of how the kernel exposes information about CPU topology, memory, system demand, uptime and loaded modules.

| Topic | Session status |
|---|---|
| Operating system fundamentals | Studied |
| Linux kernel versus Linux distribution | Studied and verified in the VM |
| Linux architecture and kernel responsibilities | Studied conceptually |
| Kernel design and modularity | Studied conceptually |
| CPU architecture and virtual CPU topology | Studied and verified in the VM |
| CPU cache, endianness and NUMA | Studied at a foundational level |
| CPU features and reported vulnerabilities | Inspected; deeper security analysis deferred |
| procfs and sysfs | Foundations covered; procfs inspected directly |
| Memory information | Inspected and interpreted at a foundational level |
| Load average and uptime | Inspected and interpreted |
| Loaded kernel modules and dependencies | Inspected with lsmod |
| Individual module metadata | Pending |
| System libraries and shell | Introduced; deeper practical work pending |
| User space vs kernel space and system calls | Detailed study pending |
| Linux boot process and process internals | Pending |
| Performance experiments and incident simulations | Pending |
| Assessment and interview questions | Deferred |

My stopping point is the output of:

```bash
lsmod | head -15
```

I will resume by inspecting the two related modules with `modinfo usb_storage` and `modinfo uas`. After that, I want to understand the boundaries between user space and kernel space, the role of system calls, shared libraries, and the way commands are executed.

I am deliberately not moving directly to advanced tuning before understanding the meaning of the underlying metrics. My next milestone is to be able to explain what happens inside Linux when a process starts, requests memory, accesses a file or communicates over the network.

## 20. References

These resources are useful for extending the concepts and verifying details independently. The descriptions and practical interpretations in these notes are my own study notes based on the session, rather than reproductions of book chapters.

### Books

- Brian Ward, [How Linux Works, 3rd Edition](https://nostarch.com/howlinuxworks3/) — operating system architecture, processes, devices, storage, networking and system administration.
- Brendan Gregg, [Systems Performance: Enterprise and the Cloud, 2nd Edition](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) — resource analysis, performance methodology, CPU, memory, storage and observability.

### Documentation

- [Linux kernel documentation — The /proc filesystem](https://docs.kernel.org/filesystems/proc.html)
- [Linux kernel documentation — sysfs](https://docs.kernel.org/filesystems/sysfs.html)
- [lscpu(1) — CPU architecture information](https://man7.org/linux/man-pages/man1/lscpu.1.html)
- [proc_cpuinfo(5)](https://man7.org/linux/man-pages/man5/proc_cpuinfo.5.html)
- [proc_meminfo(5)](https://man7.org/linux/man-pages/man5/proc_meminfo.5.html)
- [proc_loadavg(5)](https://man7.org/linux/man-pages/man5/proc_loadavg.5.html)
- [proc_uptime(5)](https://man7.org/linux/man-pages/man5/proc_uptime.5.html)
- [lsmod(8)](https://man7.org/linux/man-pages/man8/lsmod.8.html)
- [modinfo(8)](https://man7.org/linux/man-pages/man8/modinfo.8.html)
- [ARM64 ELF hardware capabilities](https://docs.kernel.org/arch/arm64/elf_hwcaps.html)
- [Linux kernel documentation — Spectre](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html)

I can also use Linux manual pages directly within the lab, for example `man lscpu`, `man proc_meminfo`, `man proc_loadavg` and `man lsmod`, where the corresponding manual pages are installed.

---

*End of Day 01 notes — continuing from kernel module metadata in the next session.*
