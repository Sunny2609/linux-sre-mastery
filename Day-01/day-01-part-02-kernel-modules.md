# Day 01 — Part 02: Linux Kernel Modules and Driver Fundamentals

**Date:** 1 January 2027  
**Learning track:** Linux fundamentals and systems architecture for SRE and AI infrastructure  
**Lab:** Ubuntu Server 24.04 LTS (ARM64), running in UTM on macOS  
**Status:** Day 01 is still in progress. This is the continuation of my first study session.

## Introduction

In the first part of Day 01, I explored the operating system, Linux kernel architecture, CPU topology, memory information, the `/proc` filesystem, load average, uptime, and the list of loaded kernel modules. I wanted to continue from kernel modules rather than move directly to the next topic.

My goal was to understand what these modules actually do, where Linux stores them, how they relate to hardware, and why one module can depend on another. Initially, the large amount of information returned by `modinfo` was difficult to interpret. Breaking it down into a few fundamental concepts helped me understand the purpose of each component before looking at the more advanced metadata.

These notes record the commands and outputs I examined in the lab. I have separated observed results from conceptual examples and follow-up commands that I have not yet run.

**Reading reference:** Brian Ward, *How Linux Works*, 3rd Edition, Chapter 3 (Devices). The kernel and kmod documentation in the references section provides additional technical detail.

---

## Table of contents

1. [What is a kernel module?](#1-what-is-a-kernel-module)
2. [How drivers connect software and hardware](#2-how-drivers-connect-software-and-hardware)
3. [Built-in components vs loadable modules](#3-built-in-components-vs-loadable-modules)
4. [Installed, loaded, and in-use modules](#4-installed-loaded-and-in-use-modules)
5. [Exploring the kernel module directory](#5-exploring-the-kernel-module-directory)
6. [Locating the USB storage module](#6-locating-the-usb-storage-module)
7. [Reading module metadata with modinfo](#7-reading-module-metadata-with-modinfo)
8. [Module aliases and hardware discovery](#8-module-aliases-and-hardware-discovery)
9. [Understanding module dependencies](#9-understanding-module-dependencies)
10. [Kernel version compatibility](#10-kernel-version-compatibility)
11. [Module signatures and trust](#11-module-signatures-and-trust)
12. [Module parameters](#12-module-parameters)
13. [Module loading tools and lifecycle](#13-module-loading-tools-and-lifecycle)
14. [Applications in SRE and AI infrastructure](#14-applications-in-sre-and-ai-infrastructure)
15. [Practical command reference](#15-practical-command-reference)
16. [Progress and next steps](#16-progress-and-next-steps)
17. [References](#17-references)

## 1. What is a kernel module?

The Linux kernel is responsible for managing the system's resources and providing services to applications. These responsibilities include CPU scheduling, memory management, networking, process management, storage access, and device management.

A kernel module is a compiled component that can extend the functionality of the kernel. A loadable kernel module (LKM) can be inserted into a running kernel, subject to the kernel's configuration, compatibility requirements, and security restrictions.

For example, if an operating system needs to support an additional type of storage controller, a compatible driver may be available as a loadable module. It does not necessarily need to rebuild the entire kernel to use that support.

Some common examples:

| Module | Purpose |
|---|---|
| `usb_storage` | USB mass-storage support |
| `uas` | USB Attached SCSI transport support |
| `usbhid` | USB Human Interface Device transport support, such as keyboards and mice |
| `overlay` | Overlay filesystem support |
| `nvidia` | NVIDIA GPU kernel driver, on supported systems where the driver is installed |

Not every kernel module is a device driver. Filesystems, networking protocols, and other kernel features can also be implemented as modules.

One of the important reasons for learning this topic is that a failure inside a kernel module may affect the entire operating system. Unlike an ordinary user-space application, a loaded module executes as part of the kernel and has privileged access to kernel facilities.

## 2. How drivers connect software and hardware

A simple example is connecting a USB flash drive to a Linux computer. An application wants to read a file from the drive, but it does not need to implement USB communication itself. It requests a file operation through the operating system. The kernel then coordinates the relevant filesystem, storage, and device-driver operations.

In a simplified view:

```mermaid
flowchart TD
    A["Application: read a file"] --> B["Kernel system call interface"]
    B --> C["Filesystem and block storage layers"]
    C --> D["SCSI / USB storage transport"]
    D --> E["USB host controller and device"]
    E --> F["USB flash drive"]
```

This diagram represents the logical layers involved; the exact implementation and transport depend on the device and the kernel.

A device driver acts as an interface between the kernel's subsystem abstractions and the hardware or virtual device. It knows how to communicate with the device in ways that an ordinary application generally does not need to understand.

In my UTM lab, the guest sees virtual hardware presented by the virtualization environment. Some devices can also be passed through to the guest, depending on the VM configuration. The presence of a USB driver in the guest does not establish that a physical drive is attached to it.

### Why modularity is useful

- A kernel can support many categories of hardware without making every optional component part of the kernel image.
- A distribution can package drivers and other features separately.
- Additional functionality can often be activated without rebooting.
- Optional modules can sometimes be removed when no longer needed.

The last two points depend on the module and system policy. Not every module is removable, and unloading a driver used by a production service may interrupt that service.

## 3. Built-in components vs loadable modules

Linux supports both built-in kernel components and separately loadable modules. This is part of why the architecture is described as a modular monolithic kernel.

| Characteristic | Built-in component | Loadable kernel module |
|---|---|---|
| Compilation | Linked into the kernel image | Built as a separate kernel object |
| Activation | Available as part of the running kernel; initialization may occur during boot or later | Loaded when requested or needed |
| Removal | Cannot be unloaded independently as a module | May be removable if conditions permit |
| Visibility in `lsmod` | Not shown as a loaded module | Shown when loaded |
| Module file | No independently loadable file required | Commonly a `.ko` or compressed `.ko` file |
| Typical example | Core scheduling functionality | Many device and filesystem drivers |

Both approaches place functionality inside the kernel. Loading a module does not create a new user-space process that acts as a device driver.

One distinction I need to remember is that **in-tree** and **built-in** mean different things:

- In-tree describes a component built as part of the kernel source tree.
- Built-in describes a component linked into the kernel image rather than provided as a separately loadable object.

A driver can be in-tree and still be a loadable module. The USB storage driver in my lab is an example of this.

## 4. Installed, loaded, and in-use modules

There are three separate states that I need to distinguish.

| State | Meaning | How I can inspect it |
|---|---|---|
| Installed | A compatible module file or related metadata is available on disk | `modinfo MODULE`, module directory |
| Loaded | The module has been inserted into the running kernel | `lsmod`, `/proc/modules`, `/sys/module/` |
| In use | The module has references or is providing functionality to other kernel components or devices | Module reference information, device bindings, and subsystem-specific inspection |

A useful way to visualize it is to think of the module directory as a collection of available components. The kernel loads the components it needs instead of loading every item simply because it is available on disk.

```mermaid
flowchart LR
    subgraph D["Module files on disk"]
        U["USB storage"]
        N["Network drivers"]
        A["Audio drivers"]
        F["Filesystem modules"]
    end
    U -->|"Module requested and loaded"| K["Running kernel"]
    K -->|"Driver can bind when appropriate"| V["USB storage device"]
```

A loaded module may not currently have a physical device bound to it. A reference count of zero is also not sufficient evidence that removing a module is safe.

### Three essential commands

| Command | Question it answers |
|---|---|
| `uname -r` | Which Linux kernel release is currently running? |
| `lsmod` | Which loadable modules are currently loaded? |
| `modinfo usb_storage` | What metadata is available about the USB storage module? |

The distinction matters during investigation. A module file may be installed but not loaded. Alternatively, a module may be loaded but not attached to the device I am trying to use. Each situation requires different evidence.

---

## 5. Exploring the kernel module directory

### 5.1 Identify the active kernel

I executed the following command in my Ubuntu SSH session:

```bash
uname -r
```

Observed:

```text
6.8.0-163-generic
```

This is the running kernel release. The installed distribution is Ubuntu 24.04 LTS, but the distribution release and kernel release are different pieces of information.

### 5.2 Inspect the installed module directories

```bash
ls -lh /lib/modules/
```

Observed:

```text
total 4.0K
drwxr-xr-x 5 root root 4.0K Dec 30 14:32 6.8.0-163-generic
```

There is one visible kernel-release directory in this listing. Its name matches my running kernel.

A system may have modules for more than one installed kernel release. For example, after installing an update, the older kernel and the newer kernel can both have separate module directories. Until the system boots into the new kernel, the older kernel may still be active.

The directory entry size shown by `ls -lh` is not the recursive size of its contents. I would use a disk-usage command for that question instead.

The permissions string indicates a directory (`d`) whose owner, root, has read, write, and execute permissions; group and other users have read and execute permissions. Directory execute permission allows traversal. These are basic observations; Linux permissions will be covered separately.

### 5.3 Inspect the active kernel's module directory

```bash
ls -lh /lib/modules/$(uname -r)/
```

The expression `$(uname -r)` is Bash command substitution. The shell executes the inner command and inserts its result into the outer command. In my case, the effective path was `/lib/modules/6.8.0-163-generic/`.

The advantage is that I do not have to manually change the command when the running kernel release changes.

The output showed these entries (sizes normalized from my screenshots):

| Entry | Observed size | Purpose |
|---|---:|---|
| `build` | 40 bytes | Symbolic link to the corresponding kernel headers/build directory |
| `initrd/` | 4.0K | Distribution-provided directory associated with initial RAM disk modules or packaging |
| `kernel/` | 4.0K | Kernel module files organized by subsystem |
| `modules.alias` | 2.0M | Text list of aliases and associated module names |
| `modules.alias.bin` | 2.0M | Indexed alias lookup data |
| `modules.builtin` | 22K | List of built-in components |
| `modules.builtin.alias.bin` | 12K | Alias lookup data for built-in components |
| `modules.builtin.bin` | 24K | Built-in module lookup index |
| `modules.builtin.modinfo` | 127K | Metadata for built-in components |
| `modules.dep` | 934K | Text representation of module dependencies |
| `modules.dep.bin` | 1.3M | Binary dependency index used by kmod |
| `modules.devname` | 333 bytes | Information about certain module-associated device nodes |
| `modules.order` | 310K | Build ordering used in module handling, including deterministic alias resolution |
| `modules.softdep` | 2.2K | Additional module soft dependency information |
| `modules.symbols` | 717K | Text mapping of exported symbols to modules |
| `modules.symbols.bin` | 875K | Binary symbol lookup index |
| `vdso/` | 4.0K | Files relating to the virtual dynamic shared object |

The listing reported `total 8.2M`. This is a directory listing allocation total, not the total recursive on-disk storage occupied by all installed kernel modules.

The `build` entry was a symbolic link:

```text
build -> /usr/src/linux-headers-6.8.0-163-generic
```

Kernel headers are needed for building many external modules against the appropriate kernel build environment. The existence of a symbolic link does not by itself prove that all required build dependencies are installed or healthy.

### Why the metadata files matter

Suppose I request that the module `uas` be loaded. The module management tools need to know where its file is stored and whether another module must be loaded first. They use the available dependency and alias metadata rather than requiring me to manually search every module file.

The binary dependency index, `modules.dep.bin`, is generated by `depmod` and used by kmod utilities such as `modprobe`. The text counterpart is useful for human inspection. I should not manually edit generated module indexes.

---

## 6. Locating the USB storage module

I executed:

```bash
find /lib/modules/$(uname -r)/ -name 'usb-storage.ko*'
```

Observed:

```text
/lib/modules/6.8.0-163-generic/kernel/drivers/usb/storage/usb-storage.ko.zst
```

This confirmed the location of the module file for the running kernel.

| Part of the path or filename | Meaning |
|---|---|
| `6.8.0-163-generic` | Kernel-release-specific directory |
| `kernel/drivers/usb/storage/` | Subsystem hierarchy for USB storage drivers |
| `usb-storage` | Module filename |
| `.ko` | Kernel object file |
| `.zst` | Zstandard compression format |

The quotes around `'usb-storage.ko*'` prevent the interactive shell from expanding the wildcard before passing it to `find`. The wildcard allows the command to match the module regardless of a possible compression suffix.

The uncompressed kernel object contains compiled code and module information. Ubuntu stores this particular file in compressed form. When the module is loaded, the appropriate loader path handles the compressed representation. It is the module's code and related data, not the compressed on-disk byte sequence, that become usable in the running kernel.

I do not need to manually decompress the file to use the standard module management commands.

## 7. Reading module metadata with modinfo

### 7.1 Inspect the USB mass storage module

```bash
modinfo usb_storage
```

The command returned a long output. I have selected the relevant fields from the screenshots rather than reproducing hundreds of alias lines and raw signature bytes.

```text
filename:    /lib/modules/6.8.0-163-generic/kernel/drivers/usb/storage/usb-storage.ko.zst
license:     GPL
description: USB Mass Storage driver for Linux
author:      Matthew Dharm
srcversion:  46B08C3E2204C7EA7A010FA
depends:
intree:      Y
name:        usb_storage
vermagic:    6.8.0-163-generic SMP preempt mod_unload modversions aarch64
sig_id:      PKCS#7
signer:      Build time autogenerated kernel key
sig_hashalgo: sha512
```

The original output also included alias patterns, a signing-key identifier, the signature bytes, and four module parameter descriptions.

| Field | Interpretation |
|---|---|
| `filename` | The file from which the metadata was obtained |
| `license` | License declaration embedded in the module |
| `description` | A description of its purpose, when provided by the module |
| `author` | Declared author information |
| `srcversion` | A source-derived identifier produced during the module build |
| `depends` | Other loadable modules recorded as required dependencies |
| `intree` | Whether the module was built in-tree |
| `name` | Internal module name |
| `vermagic` | Kernel release and build compatibility markers |
| Signature-related fields | Information about the module's signature |

The source version is not a kernel release, a semantic driver version, or proof of cryptographic authenticity. It is distinct from the signing information.

`usb-storage` and `usb_storage` represent the module name with different separator conventions. kmod utilities normalize hyphens and underscores in module names.

### 7.2 Inspect the UAS module

I initially entered `modinfor uas`, which returned a command-not-found message. After correcting the spelling, I executed:

```bash
modinfo uas
```

Selected observed fields:

```text
filename:    /lib/modules/6.8.0-163-generic/kernel/drivers/usb/storage/uas.ko.zst
author:      Hans de Goede, Matthew Wilcox and Sarah Sharp
import_ns:   USB_STORAGE
license:     GPL
srcversion:  ED5CC22A93639DE245633CD
depends:     usb-storage
intree:      Y
name:        uas
vermagic:    6.8.0-163-generic SMP preempt mod_unload modversions aarch64
sig_id:      PKCS#7
signer:      Build time autogenerated kernel key
sig_hashalgo: sha512
```

The typo was simply an incorrect command name. The correct command was already available, so there was no reason to install a new package.

The most useful result here is the dependency relationship: `uas` declares `usb-storage` as a dependency. I will return to this in Section 9.

### 7.3 Why modinfo is useful

`lsmod` helps inspect loaded modules. `modinfo` helps inspect available module metadata, including for a module that is not currently loaded.

Running `modinfo` does not load or unload a module, verify its runtime device binding, or demonstrate that it is functioning correctly. It is an inspection tool.

---

## 8. Module aliases and hardware discovery

This was the longest part of my output. The long alias list can easily be mistaken for a list of devices attached to the computer, but that is not what it represents.

A module alias is a matching pattern used to identify devices or other requests for which a module may be relevant. Multiple patterns can allow a driver to support an entire device class and specific hardware variants.

### 8.1 Decode one actual alias

One of the patterns in my `usb_storage` output was:

```text
usb:v*p*d*dc*dsc*dp*ic08isc06ip50in*
```

| Part | Meaning | Value in this pattern |
|---|---|---|
| `usb:` | Bus or device matching family | USB |
| `v` | Vendor ID | Any |
| `p` | Product ID | Any |
| `d` | Device release value | Any |
| `dc` | Device class | Any |
| `dsc` | Device subclass | Any |
| `dp` | Device protocol | Any |
| `ic` | Interface class | `08` — Mass storage |
| `isc` | Interface subclass | `06` — SCSI transparent command set |
| `ip` | Interface protocol | `50` — Bulk-Only Transport |
| `in` | Interface number | Any |

The asterisk is a wildcard. The pattern does not restrict the vendor or product IDs, but it does specify the type of USB interface.

USB devices can expose multiple interfaces. The device-level class and interface-level class are separate fields. That is why the pattern contains both `dc` and `ic`, rather than a single class field.

Another actual pattern from the output was:

```text
usb:v4971p8024d*dc*dsc*dp*ic*isc*ip*in*
```

This pattern constrains the vendor ID to `4971` and product ID to `8024`, while allowing the other fields to vary. I do not need to memorize every vendor or product ID. The important skill is understanding what the pattern represents and how to look up a candidate driver.

The presence of hundreds of alias entries does not mean as many USB devices are connected to the guest. It only indicates matching rules available for the module.

### 8.2 What happens when a device becomes visible to Linux?

```mermaid
flowchart TD
    A["USB device becomes visible to Linux"] --> B["Kernel enumerates the device"]
    B --> C["Device attributes and modalias exposed"]
    C --> D["Device event received by userspace"]
    D --> E["udev / libkmod resolves candidate modules"]
    E --> F["Load required module if needed"]
    F --> G["Kernel registers driver and attempts binding"]
    G --> H["Device initialized if supported"]
```

This is a typical automatic driver discovery path, not a guarantee that hardware will work. A candidate module might already be built in or loaded. A matching device may still fail initialization, lack a required firmware file, or be affected by a device-specific limitation.

### 8.3 USB mass storage and UAS

My UAS module output included patterns with both interface protocol `62` and `50`. One example was:

```text
usb:v*p*d*dc*dsc*dp*ic08isc06ip62in*
```

The two transport protocols studied here are:

| Feature | USB Bulk-Only Transport (BOT) | USB Attached SCSI (UAS) |
|---|---|---|
| Interface protocol code | `0x50` | `0x62` |
| Command handling | Generally more limited command concurrency | Supports multiple outstanding commands |
| Example use | Many USB flash drives and storage bridges | Compatible modern external SSDs and storage bridges |
| Performance | Depends on device, controller, and workload | Can improve throughput and concurrency with compatible hardware |

The alias list alone does not determine which transport will be chosen. Device capabilities, available alternate interfaces, driver matching logic and quirks can affect binding. A USB device using BOT is not necessarily defective, and UAS is not automatically faster in every workload.

I did not connect or benchmark a physical USB drive during this exercise. This comparison is conceptual.

---

## 9. Understanding module dependencies

This is the concept that made the module metadata easier to understand.

A dependency exists when one component needs functionality supplied by another. In ordinary application development, a Python program might require an external package before importing and using its functions. A kernel module can similarly depend on facilities provided by another kernel module.

The analogy is only a starting point: kernel modules use compiled kernel interfaces and have different compatibility and security requirements from Python packages.

### 9.1 Evidence from the earlier lsmod output

In the previous session, I observed:

```text
Module          Size  Used by
uas            32768  0
usb_storage    90112  1 uas
```

The `Used by` column shows that `usb_storage` is referenced by `uas` in that observation.

The metadata inspected today reported:

```text
usb_storage: depends:
uas:         depends: usb-storage
```

Both observations are consistent with the same dependency relationship: UAS uses functionality supplied by USB storage.

```mermaid
flowchart TD
    U["uas: USB Attached SCSI support"] -->|"Requires functionality from"| S["usb_storage: shared USB storage functionality"]
    S --> K["Core Linux kernel"]
```

An empty dependency field in `usb_storage` does not mean its code is self-contained or that it never uses other kernel functionality. It means no other separately loadable module is listed as a dependency in that field.

### 9.2 Dependency resolution and order

If neither module is already available in the running kernel, the required dependency must be satisfied before the dependent module can successfully initialize.

```mermaid
flowchart TD
    R["Request uas"] --> D["Resolve usb_storage dependency"]
    D --> Q{"Dependency already available?"}
    Q -->|"No"| L["Load usb_storage first"]
    Q -->|"Yes"| U["Load uas if not already loaded"]
    L --> U
    U --> V["Kernel can initialize the requested module"]
```

A module management utility such as `modprobe` handles dependency resolution using kmod's module metadata. The kernel itself validates the module being inserted and resolves its required exported symbols.

Dependencies are not the same as which hardware is attached. A loaded module may be retained because another module references it even when no physical device is actively transferring data.

### 9.3 Module symbol namespaces

The UAS metadata contained:

```text
import_ns: USB_STORAGE
```

A symbol is a callable function or another named object made available by the kernel or a module. Kernel components can organize exported symbols into namespaces. A module using namespaced symbols declares its import of the relevant namespace.

Here, UAS declares `USB_STORAGE` because it uses facilities from that part of the kernel's internal interface.

This is not a Kubernetes namespace and does not create a separate process, memory space, or isolated container. It is a mechanism for structuring and checking the kernel's exported programming interfaces.

I do not need to understand kernel C compilation in detail before using this metadata. For now, the important distinction is:

- `depends` tells me about another loadable module required by the module.
- `import_ns` identifies a namespace of exported kernel symbols that the module declares it uses.

### 9.4 Inspect only the dependency field

A useful alternative to reviewing the full `modinfo` output is the field selector, `-F`.

Planned follow-up commands:

```bash
modinfo -F depends uas
modinfo -F depends usb_storage
```

Based on the previously observed full metadata, I expect the first command to show `usb-storage` and the second to have an empty dependency value. I have not yet recorded the results of these shorter commands.

---

## 10. Kernel version compatibility

Both module outputs showed this version magic:

```text
6.8.0-163-generic SMP preempt mod_unload modversions aarch64
```

The term `vermagic` means version magic. It encodes kernel release and certain build configuration markers used in compatibility checking.

| Component | Meaning |
|---|---|
| `6.8.0-163-generic` | Release associated with the kernel build |
| `SMP` | Multiprocessor support in the build |
| `preempt` | Preemption-related configuration marker |
| `mod_unload` | Module unloading support in the kernel build |
| `modversions` | Kernel symbol version checks enabled |
| `aarch64` | 64-bit ARM architecture |

In the first part of Day 01, I verified that my guest has ARM64 architecture and four logical CPUs. The architecture field in the module metadata is consistent with that environment.

Kernel modules must use interfaces compatible with the running kernel. Linux does not provide a universal, stable internal kernel ABI across all releases and builds.

Module symbol versioning provides an additional consistency check for exported interfaces. In compatible builds, the module and kernel must agree on the relevant symbol information, including version checks where enabled. A matching release string alone does not guarantee successful module loading, and exact acceptance depends on the kernel's rules and build configuration.

### Example: a kernel upgrade

Suppose a machine boots into a newer kernel after a software update. An external driver built only for the older release might no longer be available or compatible.

```text
Before update:
    Running kernel A
    Driver built for compatible kernel A
    Driver works

After update:
    Running kernel B
    Driver for kernel B missing or incompatible
    Driver may fail to load
```

This is one reason kernel upgrades and third-party drivers must be tested together. In production, I would investigate the actual kernel logs and installed driver package information instead of assuming that the upgrade alone establishes the root cause.

---

## 11. Module signatures and trust

A kernel module runs inside a highly privileged environment. If untrusted code is allowed into the kernel, its impact can be much greater than an ordinary application error.

The modules inspected today displayed signature-related metadata:

```text
sig_id:       PKCS#7
signer:       Build time autogenerated kernel key
sig_key:      [key identifier present]
sig_hashalgo: sha512
signature:    [signature bytes present]
```

The last two bracketed placeholders indicate that the output contained these values; I have omitted the lengthy hexadecimal data because it is not necessary for understanding the fields.

| Field | Interpretation |
|---|---|
| `sig_id` | Signature format identifier |
| `signer` | Signing identity reported in the metadata |
| `sig_key` | Identifier associated with the signing key |
| `sig_hashalgo` | Hash algorithm involved in the signature |
| `signature` | Cryptographic signature data |

A useful distinction is between **having a signature** and **having a valid, trusted signature accepted by the running kernel**.

```mermaid
flowchart TD
    M["Module file and signature"] --> L["Kernel module loading"]
    L --> V["Check compatibility and applicable signature policy"]
    V --> R{"Checks satisfied?"}
    R -->|"Yes"| I["Continue module initialization"]
    R -->|"No"| E["Reject or handle according to policy"]
```

The kernel's policy can require a valid signature from a trusted key. In configurations that permit certain unsigned or untrusted modules, module loading may instead result in a taint indication. Some invalid signatures or malformed module data may be rejected outright.

The screenshot demonstrates that module signature metadata is present. It does not establish whether Secure Boot is enabled inside the VM, whether every signature is trusted, or whether strict signature enforcement is active.

I did not change signature enforcement or test loading third-party modules. The security model is a foundation for later work on driver management.

---

## 12. Module parameters

At the end of the `modinfo usb_storage` output, I observed four parameter declarations.

| Parameter | Type visible in output | Purpose |
|---|---|---|
| `option_zero_cd` | Unsigned integer | Controls behavior of certain ZeroCD modem devices |
| `swi_tru_install` | Unsigned integer | Controls installation-mode behavior of certain devices |
| `delay_use` | Unsigned integer | Configures the delay before using a newly detected storage device |
| `quirks` | String | Specifies additional device-specific compatibility adjustments |

A module parameter is a configurable input to the module. It allows some behavior to be changed without editing and rebuilding its source code.

`modinfo` shows declared parameter descriptions. It does not necessarily show the values currently used by the running module. Some runtime values may be exposed under `/sys/module/MODULE/parameters/`, depending on the module and its parameter permissions.

Parameters should not be changed merely to experiment on a machine that depends on the affected driver. For this session, I only inspected their existence.

### Why device quirks exist

Real hardware does not always behave exactly as a standard suggests. A driver may need special handling for specific models or firmware versions. A quirk allows the implementation to account for these exceptions.

If a storage device does not initialize or has repeated I/O failures, a quirk may be relevant, but I would need specific evidence before changing such settings.

---

## 13. Module loading tools and lifecycle

Today's practical work concentrated on inspection. Actual loading, unloading and runtime configuration are still pending. The following is a conceptual overview of the tools we introduced.

| Tool | Role | Changes kernel state? |
|---|---|---|
| `lsmod` | List currently loaded modules | No |
| `modinfo` | Read available module metadata | No |
| `modprobe` | Resolve and request module loading, normally including dependencies | Yes, when used to load a module |
| `modprobe --show-depends` | Display the dependency/load plan | No |
| `insmod` | Request insertion of a specified module file | Yes |
| `rmmod` | Request removal of a loaded module | Yes |
| `modprobe -r` | Request module removal, potentially including unused dependencies | Yes |
| `depmod` | Generate installed-module dependency indexes | Changes index files, not directly the running kernel's loaded-module set |

The key difference I want to understand next is that `modprobe` can resolve dependencies and configuration, whereas `insmod` is a lower-level insertion tool that does not perform the same automatic dependency resolution.

A simplified lifecycle is:

1. A request for module functionality occurs, manually or automatically.
2. Module management tools determine the relevant module and its dependencies.
3. Dependencies are loaded if needed.
4. The kernel validates the target module and resolves the relevant symbols.
5. The module initializes, potentially registering a device driver or another kernel facility.
6. The module provides its functionality while loaded.
7. When removal is supported and safe, the module can be unloaded through appropriate management tools.

Loading or unloading modules usually requires elevated privileges. I will begin the next practical exercise with read-only dependency inspection rather than unloading USB storage, the network driver or any potentially active module. An incorrect operation could interrupt storage or network access.

---

## 14. Applications in SRE and AI infrastructure

The concepts above provide useful foundations for production troubleshooting. These are hypothetical incident examples, not incidents I reproduced in my home lab.

### 14.1 A storage device is not recognized

Possible causes include device connection or passthrough issues, an initialization failure, a missing driver, an unsupported device, or configuration problems.

A useful investigation starts with distinguishing device discovery from driver availability and device binding.

```bash
uname -r
lsusb
lsusb -t
lsmod | grep -E '^(uas|usb_storage)'
modinfo usb_storage
modinfo uas
sudo journalctl -k -b
lsblk
```

These illustrative commands provide different evidence:

- `lsusb` identifies visible USB devices.
- `lsusb -t` can expose the USB device tree and interface driver information.
- `lsmod` checks the loaded-module list.
- `modinfo` checks whether module metadata is available and describes compatibility and dependencies.
- Kernel logs may show detection or initialization errors.
- `lsblk` shows block devices recognized by the operating system.

Not every useful command is necessarily installed, and none of these checks alone proves the exact root cause. I would correlate the outputs before proposing a change.

I have not run this complete troubleshooting sequence or attached a test USB storage device in this session.

### 14.2 NVIDIA driver failure after a kernel upgrade

A GPU-enabled server is patched and restarted. After the reboot, an AI application fails to initialize the GPU.

One hypothesis is that a compatible NVIDIA kernel driver is missing for the newly running kernel. Other possibilities include device discovery, driver signing, GPU hardware problems, permission errors and incompatible user-space libraries.

On a supported NVIDIA GPU server, I could begin with:

```bash
uname -r
lspci
modinfo nvidia
lsmod | grep nvidia
dkms status
sudo journalctl -k -b
nvidia-smi
```

The NVIDIA-specific commands require an appropriate GPU system and installed software. DKMS is relevant only on systems that use it for managing external modules. I would not assume these utilities or devices are present in my ARM64 UTM guest.

| Observation | Direction of investigation |
|---|---|
| GPU not visible in PCI device listing | Hardware, VM passthrough, firmware or device discovery |
| `modinfo nvidia` cannot locate the module | Missing driver package or wrong module set for the current kernel |
| Module present but not loaded | Kernel log errors, dependency or signature problems, configuration |
| Kernel driver loaded but GPU tools fail | Device initialization, user-space library or permission problems |
| GPU visible on the node but unavailable to a pod | Container runtime integration, device plugin, resource advertising, or scheduling |

This connects the Linux kernel layer to Kubernetes and AI infrastructure. I should start with the layer where evidence indicates failure instead of assuming every GPU issue is a Kubernetes issue.

### 14.3 A module fails to load because of a dependency

A driver or other module may not initialize if a required exported kernel symbol cannot be resolved. Missing or incompatible dependencies are possible causes.

My initial investigation would establish:

1. The active kernel release.
2. The module file and metadata available for that release.
3. Its dependency information and version magic.
4. Which required modules are currently available or loaded.
5. The specific error reported in kernel logs.

The proper fix depends on the actual cause. I would not force-load an incompatible module or bypass security checks as a normal remediation.

### My takeaway

The ability to troubleshoot kernel module issues depends on understanding several distinct layers:

```text
Physical / virtual hardware
        |
Device discovery
        |
Driver availability
        |
Dependency and compatibility checks
        |
Module loading
        |
Device binding and initialization
        |
Application or container access
```

The Linux tools studied today provide evidence at different points in this chain.

---

## 15. Practical command reference

### Recorded commands

All of the following commands were demonstrated in my terminal screenshots. They inspect information without modifying the running kernel.

```bash
uname -r
ls -lh /lib/modules/
ls -lh /lib/modules/$(uname -r)/
find /lib/modules/$(uname -r)/ -name 'usb-storage.ko*'
modinfo usb_storage
modinfo uas
```

| Command | What I learned |
|---|---|
| `uname -r` | Identify the currently running kernel |
| `ls -lh /lib/modules/` | See the existing release-specific module directories |
| `ls -lh /lib/modules/$(uname -r)/` | Inspect the active kernel's module directory |
| `find ... -name 'usb-storage.ko*'` | Locate the compressed kernel object file |
| `modinfo usb_storage` | Inspect the USB mass storage driver's metadata |
| `modinfo uas` | Inspect UAS metadata and dependency on USB storage |

The values may differ on other Linux systems, even if those systems use the same Ubuntu distribution release.

### Small follow-up from Part 01: virtual file size

Before shutting down the VM after the earlier session, I also executed a previously suggested procfs verification command:

```bash
wc -c /proc/cpuinfo
```

Recorded output:

```text
1396 /proc/cpuinfo
```

This gives the number of bytes actually read from the virtual file during that particular observation. Previously, `ls -lh /proc/cpuinfo` had reported a file size of zero. The difference demonstrates that procfs entries can produce dynamically generated content when read rather than contain ordinary stored file data. The byte count is specific to that observation.

### Planned next commands — no recorded output yet

```bash
modinfo -F depends uas
modinfo -F depends usb_storage
modinfo -F vermagic uas
modinfo -F alias usb_storage | wc -l
modprobe --show-depends uas
lsmod | grep -E '^(uas|usb_storage)'
ls -lh /sys/module/usb_storage/
```

These are the read-only follow-up exercises. The dependency field and version magic are already visible in the full metadata, but the shorter field-selection commands have not been verified in a new screenshot. The alias count is not known yet. The runtime `sysfs` inspection and dependency-resolution plan are also pending.

`wc -l` counts output lines. When combined with the alias field selector, it can provide a useful count of the aliases returned by `modinfo` without printing hundreds of lines.

---

## 16. Progress and next steps

| Subject | Status |
|---|---|
| Meaning of a kernel module | Studied |
| Driver purpose and relation to hardware | Studied |
| Built-in vs loadable components | Studied |
| Installed vs loaded vs in-use modules | Studied |
| Module directory and kernel headers link | Inspected |
| Compressed kernel object files | Located in the VM |
| `modinfo` metadata | Inspected |
| Module aliases and device matching | Explained at introductory level |
| USB storage and UAS | Introduced |
| Module dependencies | Explained using actual metadata |
| Exported symbol namespaces | Introduced |
| Version magic | Inspected and explained |
| Module signature metadata | Inspected; enforcement not tested |
| Module parameters | Inspected; no changes made |
| Actual dependency dry-run and runtime module inspection | Pending |
| Module loading and unloading experiments | Pending |
| User space vs kernel space | Detailed study pending |
| System calls, libraries and shell execution | Detailed study pending |
| Linux boot process | Pending |
| Assessment and interview questions | Deferred |

My immediate next step is to run the two short dependency commands from Section 9.4 and understand how `modprobe` resolves their relationship. I will continue with safe dependency inspection before attempting any actual module loading or removal.

I am keeping Day 01 open because the objective is to understand each concept properly rather than finish the syllabus within a fixed number of sessions. Today's progress is the foundation for understanding device management and kernel-level issues in Linux infrastructure.

## 17. References

### Books

- Brian Ward, [How Linux Works, 3rd Edition](https://nostarch.com/howlinuxworks3/) — Chapter 3, Devices. My primary reading reference for this lesson.
- Brendan Gregg, [Systems Performance, 2nd Edition](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) — supplementary reading for Linux performance and driver-related troubleshooting in later lessons.

### Official documentation and manual pages

- [modinfo(8)](https://man7.org/linux/man-pages/man8/modinfo.8.html)
- [lsmod(8)](https://man7.org/linux/man-pages/man8/lsmod.8.html)
- [modprobe(8)](https://man7.org/linux/man-pages/man8/modprobe.8.html)
- [depmod(8)](https://man7.org/linux/man-pages/man8/depmod.8.html)
- [modules.dep(5)](https://man7.org/linux/man-pages/man5/modules.dep.5.html)
- [Linux Kbuild documentation](https://docs.kernel.org/6.8/kbuild/kbuild.html)
- [Building External Modules](https://docs.kernel.org/6.8/kbuild/modules.html)
- [Linux kernel symbol namespaces](https://docs.kernel.org/6.8/core-api/symbol-namespaces.html)
- [Kernel module signing facility](https://docs.kernel.org/6.8/admin-guide/module-signing.html)
- [Linux v6.8 version magic source](https://github.com/torvalds/linux/blob/v6.8/include/linux/vermagic.h)
- [Linux v6.8 USB alias generation source](https://github.com/torvalds/linux/blob/v6.8/scripts/mod/file2alias.c)
- [Linux v6.8 USB storage protocol constants](https://github.com/torvalds/linux/blob/v6.8/include/linux/usb/storage.h)

The explanations, diagrams, and troubleshooting examples in these notes are original study summaries rather than reproductions of book chapters. The lab outputs are selected observations from my own VM.

---

*End of Day 01 Part 02 — the study of kernel modules is still in progress.*
