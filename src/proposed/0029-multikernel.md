<!--
  SPDX-License-Identifier: MIT or CC-BY-SA-4.0
  Copyright 2024 seL4 Project a Series of LF Projects, LLC.
  Copyright Rust Language Community

  Based on the Rust RFC template at <https://github.com/rust-lang/rfcs>
-->

# RFC-29: Multikernel

- Author: Julia Vassiliki (Trustworthy Systems)
- Proposed: 2026-11-30

## Summary

seL4 has supported multicore systems via the 'SMP' variant of the kernel for many years, an unverified configuration which uses a Big Kernel Lock (BKL). However, the 'SMP' variant is unlikely to be verified in future, and poses various scaling and performance issues, even at low core counts (see [slides 28 onwards of 'TS R&D Update – Sep'26'](https://sel4.systems/Summit/2026/slides/trustworthy-systems.pdf)). The alternative is the 'multikernel' variant ([from Barrelfish, SOSP'09](https://barrelfish.org/publications/barrelfish_sosp09.pdf)), which instead relies on a share-nothing design with message passing between kernels. This has the possibility of [being verified](https://sel4.org/Summit/2024/slides/multikernel-roadmap.pdf), though it poses its own challenges -- many of which are around verification feasibility, as we want it to be correct.

## Motivation

There are now several prototype implementations of the multikernel; there is the one from [Trustworthy Systems](https://github.com/au-ts/multikernel-manifest), one from [Kent McLeod](https://github.com/kent-mcleod/camkes-vm-examples-manifest/tree/kent/multicore3), one from Neutrality, and one from Kry10/KOS which take different decisions in the design space. The goal of this RFC is to settle down the big design choices, and to choose which problems we want and/or need to solve.

seL4 verification imposes a no-shared-memory requirement on instances of the kernel. This means that kernels cannot directly communicate with each other, and so we need alternative mechanisms for deciding how to partition hardware state and resources across cores. Userspace, however, is allowed to share memory across cores using 'Device' instead of 'Normal' untypeds.


## Guide-level explanation

*This section has been omitted as we have not come to a decision yet, and the intent of this RFC is to outline our choices for further discussion.*

## Reference-level explanation

*This section has been omitted as we have not come to a decision yet, and the intent of this RFC is to outline our choices for further discussion.*

## Drawbacks

The major drawback of the shared-nothing design is that thread migration cannot just "work", as each kernel instance knows nothing about other kernel's TCB and Page Table objects, and there is no way to just "move" these. In SMP seL4, these are a single `TCB_SetAffinity` call. In addition, invocations on endpoints can no longer happen, so passive/shared servers must be reimplemented. Similarly, cross-core fault handling or VMExit-handling is not possible, although these could be considered poor designs as they stall cores excessively in the current implementation.

## Rationale and alternatives

We reasonably assume that CPU onlining/offlining is out of scope for now. It is not implemented for the SMP variant of seL4, although there are prototype implementations, we assume that cores only boot once and do not go offline.

What follows is a discussion about different kernel state which must be consistent across cores. Generally, there are four options, with trust placed in different locations.

* Kernel build time
* Kernel boot time
* Kernel run time (i.e. SMP-kernel); this is likely not possible, but would be the most flexible.
* Userspace run time (i.e. CapDL init time / resource manager)

### Interrupt Affinity

Broadly speaking, multicore CPUs have a global interrupt controller (ARM: GIC Distributor, x86: IO-APIC, RISC-V: APLIC) and a local (per core) interrupt controller (ARM: GIC Redistributor/GIC CPU Interface, x86: Local APIC/x2APIC, RISC-V: TODO). The global controller receives pin-based IRQs from hardware-peripherals, and MSIs/LPIs (x86, ARM). The affinity (destination) of which core's local interrupt controller receives the IRQ is global state typically configured by the kernel. Local interrupt controllers can have additional interrupts (e.g. PPI/SGI on ARM) that are core-local; for timers. On ARM, SGIs (software-generated interrupts) are core-local state communicated between redistributors and do not have global state. (TODO: x86 IPIs; ARM already implemented seL4).

We need to:

* Only write to the global controller from one core at a time
* Configure which core an IRQ goes to
* Initialise the IRQ controller(s)

Options:

* Build time
    * This was implemented in Kent's multikernel for CAmkES
    * Each kernel instance is built with a set of IRQs for which it configures the affinity and enables them.
    * The `IRQControl` cap rejects giving out `IRQHandler` caps for IRQs not assigned to the current kernel
    * Downside: not possible to do IRQ steering for performance, need a build-per-core. Static systems only.
    * Upside: can do lots of static checks to make sure IRQs are not shared or misused, etc.

* Boot time
    * Basically equivalent to build time, except this one is passed in via a runtime boot interface.
    * Downside: still not dynamic
    * Upside: can re-use a singular build of the kernel, is "simpler" as only in the unverified (this makes it easier but worse assurance) boot code. More suitable for Microkit than build time.

* Run time
    * This was implemented in Trustworthy Systems's multikernel (experimentally), for ARM
        * relying on assumptions about ARM interrupt controller behaviour
        * specifically, that it is not invalid to configure the local interrupt controller to handle an interrupt not assigned to it in the global one (TODO: is this ever not the case?)
    * The code for issuing an `IRQHandler` is changed so that it does not touch the global controller, only the local one.
    * Instead, there is a designated "primary" kernel who is able to configure the target core of each interrupt at runtime. This is also the kernel who initialises the global controller.
    * Upside: dynamic :), allows for arbitrary IRQ steering
    * Downside: more complicated design, arch-specific?, allows for useless IRQ Handler caps to be created

* Userland run time
    * "Just write an init task that doesn't issue multiple IRQ Handlers on different cores"
    * Upside: easy to implement (nothing to implement)
    * Downside: very much not safe. Possibly OK "just" for the capDL initialiser.

### Hardware Address Space (AS) / Virtual Machine (VM) IDs

On AArch64, HW ASIDs are not shared between cores (by default CnP control bit is not set); when there are L2 TLBs the originating core is stored. It appears that the VMIDs do not have this guarantee, so these might shared across cores. We also need to make sure that any TLB invalidations by ASIDs are core-local and do not propagate. seL4 also has SW ASIDs (IDs for the VSpace) that depending on the architecture either correspond 1:1 with the HW ASID / VMID, or go via a [round-robin kernel data structure that maps SW ASIDs -> HW ASIDs](https://github.com/seL4/seL4/issues/1730) which is not controllable.

On RISC-V, the ASID is core-local (TODO: check).
On x86, TODO: check PCIDs.

This is one of the harder problems, as this is global state that is shared between all cores (except for certain architectures, such as EL1 AArch64).

Options:

* Build time
    * Number and what ASIDs given to each code baked into the build
    * Upside: none, really, we still have to modify runtime verified code to support a new allocation policy for ASIDs
    * Downside: does not work for Microkit, static, etc

* Boot time
    * We again have kernel policy with verified code for ASID allocation, so we need to touch that.
    * We'd pass in set of ASIDs allowed to use via kernel arguments
    * Upside: it does work for Microkit, at least.
    * Downside: static systems only, and even more new code


* Run time
    * Part of the reason for https://github.com/seL4/seL4/issues/1857
    * New capability support for giving out sub-asid caps to manage ranges
    * Still relies on initialiser/system controller to do everything correctly (?)
    * Who manages cross-core ASID invalidations if we rework this?
    * I don't think we can do the primary core idea here either, as we can't know when another core has finished using ASIDs


* Userland run time
    * Not possible right now, as we need userland control over ASIDs
    * See PR: https://github.com/seL4/seL4/issues/1730
    * How do we do cross-core ASID modifications? Always (performance?). Sometimes (when is it safe to not? - need to when we move ASIDs between cores)


### Memory (RAM, Device, & Kernel-Reserved)

seL4 knows about 3 kinds of memory:

* "Normal" memory, which can be used to create any kernel object. In a multikernel setup, since the kernel must distrust other cores, this cannot be shared between cores.
* "Device" memory, which can only be used to create frames for userland. This can be shared across cores, but can't be used to create kernel objects (e.g. page tables). The kernel never writes to this, which makes untyped cleanup require a bit more thought as it is not zeroed by the kernel and might leak information.
  All non-normal and non-reserved memory is exposed as device memory.
* "Reserved" memory. This includes memory such as other cores' normal memory (it must not be exposed to other cores) and other kernel's memory and devices (don't write to other kernels).

For SMP/unicore: On x86, this is derived at runtime from Multiboot information from the loader. On ARM and RISC-V, this is currently derived at build time from the Device trees.

Options:

* Build time
    * Build one copy of seL4 per core, with a different set of memory in the DTS that doesn't overlap, and reserve other kernels
    * This is what Kent's implementation did
    * Downsides: doesn't work on x86, doesn't work for Microkit.
    * Upsides: doesn't require modifying any of the kernel C code

* Boot time
    * Implemented in the Trustworthy Systems demonstration (https://github.com/seL4/seL4/pull/1745 pre-RFC)
    * Arguments passed at boot time to seL4 describing RAM, reserved, and kernel regions, replacing the previous arrays generated at build time by kernel scripts
    * Possibly also useful for a "Generic" platform that works arbitrarily at build time
    * This is basically what x86 already does with multiboot2 information.
    * Various different ways to do this (custom structure, DTB parsing, etc etc) but consider this out of scope for now
    * Upside: works for Microkit, is sort of already the x86 model
    * Downside: more unverified boot code

* Kernel run time / Userland run time
    * This essentially entails creating/removing untyped caps cross core
    * Places a lot of trust in userland.
    * Probably issues with the capability model if we can magic up resources out of thin air
    * No way to guarantee new resources aren't re-using
    * Might be possible to kind of have some slightly safer scheme where one kernel keeps track of everything and can issue it, but it can't know things actually done as they should be.

### IOMMU

TODO: Quoting from mailing list, I don't know anything.
Could someone else please fill in what details are regarding on global/core-local state here?

> *   IOMMU
>     *   Don't share tables
>     *   Page tables are same as for MMU
>     *   For non-coherent IOMMU kernel needs to do cache clean/invalidate
>         *   Kernel sees all events that need invalidation

> *   Hardware sometimes forces synchronization in the kernel
>     *   e.g. IOMMU TLB invalidation
>         *   Both Arm and x86 implement queues to do this
>         *   Work on verified queues: CleanQ (https://doi.org/10.48550/ARXIV.1911.08773)
>     *   Proofcraft is preparing concurrency reasoning support for these kinds of things

### Else

Some other parts to consider:

* Who starts secondary cores?
    * Status quo: the loader
    * In theory, we could do this from userland in a sort of dynamic-onlining of seL4.

## Prior art

NIL?

## Unresolved questions

- We need to decide on the specific choices outlined here, and fill in the explanation.
- The exact details of the implementations are left unspecified, for future RFCs.
