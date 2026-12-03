# HyveMind

`HyveMind` is a bare-metal x86-64 hypervisor using Intel's Virtual Machine Extensions that is capable of running multiple Linux kernel guests concurrently.

To run `HyveMind` with debug output enabled:

```
make qemu_run_hdd_uefi QUIET=1 DEBUG_BUILD=1
```

### Currently working on:

- Improving vCPU scheduling

### Completed features:

- Bitmap page-frame allocator
- Power-of-two freelist heap allocator
- 4-level paging
- Basic support for per-CPU variables
- Spinlock implementation
    - Support for recording locking-related debug information
- GDT / IDT / TSS setup
- xAPIC/x2APIC support
    - Determining the APIC timer frequency
    - IPI support
    - Operating in virtual wire mode
- i8259 PIC-based external interrupt handling infrastructure
- UART driver for serial output
    - Coloring via ANSI escape sequences for different log levels
- Timer infrastructure
    - Determining the TSC frequency from CPU-provided information or by calibrating against the HPET
    - Support for one-shot and periodic timers
    - Dynamic addition and removal of timers
    - Per-CPU heap for managing software timers
- Basic vCPU scheduling
    - Per-CPU task queue
    - Idle task that is scheduled when no vCPU is runnable
- Specification and configuration of guest VMs via a config file
- Supporting data structures (i.e., intrusive linked list, vector, and radix tree)

*Virtualization features:*

- Verification of a CPU's VMX capabilities (e.g., VMX and EPT support) and entering / leaving VMX operation
- Validation of guest virtualization policies
- Creation and initialization of VMCS areas
- VM-entry and VM-exit handlers
- Virtualization of guest physical memory via Extended Page Tables (EPT)
- Virtualization of local APIC accesses
- Virtualization of external interrupts
    - i8259 PIC virtualization
    - Injecting pending IRQs based on vCPU interruptibility state and using interrupt-window exiting
- Basic i8254 PIT virtualization
- PIO device passthrough (e.g., serial devices)
- Support for directly booting and running `bzImage` kernels via the 32-bit Linux x86 boot protocol
