## File/Code Structure
The yeast kernel source files are organized as follows:

| File       | Description                                        | Implementation      |
| ---------- | -------------------------------------------------- | ------------------- |
| boot.s     | First code to execute on boot and exception vector | boot.s              |
| cpu.h      | Low-level CPU and Coprocessor 0 interface          | cpu.s               |
| kalloc.h   | Physical memory allocator                          | kalloc.c            |
| keyboard.h | Keyboard interface                                 | keyboard.s          |
| main.h     | Kernel entry-point                                 | main.c              |
| printk.h   | Kernel-level terminal output                       | printk.c            |
| proc.h     | Processes and scheduling                           | proc.c              |
| syscall.h  | System calls                                       | syscall.c           |
| trap.h     | Traps (exceptions, syscalls, interrupts)           | trap.c, trap_pure.s |
| tty.h      | Terminal management                                | tty.c               |
| vga.h      | VGA Mode 7 definitions                             | (header-only)       |
| vm.h       | Virtual memory and paging                          | vm.c, vm_pure.s     |

All user-level code is in `user/`.

## CPU organization and modes
yeast is built on MIPS. In addition to the main processor, a MIPS CPU has a set of registers in a component called Coprocessor 0. These contain most of the information relevant to us as writers of a kernel. They can be accessed via functions in `cpu.h` and directly in MIPS with the `mtc0` and `mfc0` instructions.

The registers (used by yeast) are:
- 0: `Index` (index in the TLB)
- 2: `EntryLo0` (even-numbered page in the TLB)
- 3: `EntryLo1` (odd-numbered page in the TLB)
- 10: `EntryHi` (virtual page number for two consecutive virtual pages, as well as the ID (called *ASID*) of the currently scheduled process)
- 12: `Status` (various CPU status flags)
- 13: `Cause` (contains information on the cause of a trap or source of an interrupt)
- 14: `EPC` (exception program counter)

The status register tells us, among other things, the CPU mode, whether interrupts are enabled, and whether the CPU is currently handling an exception (EXC_LEVEL or EXL)

The CPU runs in one of two modes. In `USER` mode, the CPU is running user-level code and has limited privileges. In `KERNEL` mode, the CPU is running kernel-level code and has full privilege. Note that during a system call, the CPU is in *kernel* mode. Indeed, syscalls are how user-level processes request “access” to higher-privilege resources.

MIPS is a 32-bit system. All addresses and registers are 32 bits, or 8 hex digits.

## Memory layout
The memory layout used by yeast and MIPSEmulator deviates from the standard MIPS memory layout and from that of a typical kernel. In this text, when I describe memory as being *mapped*, I mean there is a difference between the *virtual* address and *physical* address of that memory (see Virtual Memory and Paging); this memory must be *translated*. Unmapped memory refers to memory whose virtual address is the same as its physical address: no translation occurs.

The entire address space is not simulated by the emulator. In kernel memory, addresses 0x80000000 → 0x9FFFFFFF, as well as 0xFFFF0000 → 0xFFFFFFFF, are simulated. In user memory, addresses 0x00001000 → 0x003FFFFF are simulated. Trying to access memory outside these ranges will cause an exception or a panic.

In yeast, all of kernel memory is unmapped. Unlike in other operating systems, the kernel code and data remain in physical memory at the same location at all times.

All negative addresses (that is, with the top bit set, or a hex representation greater than or equal to 0x80000000) belong to the kernel and are unmapped. User code is not allowed to access these addresses, except for the last 0x10000 bytes (16 pages) from 0xFFFF0000 to 0xFFFFFFFF, which are reserved for MMIO and are accessible by user code.

All non-negative addresses (that is, with the top bit low) are user-level memory and are mapped. 

These addresses **cannot be accessed directly** as physical memory, as they always go through translation. To that end, the emulator provides *aliased* access to user memory at the addresses 0x8F0010000 → 0x8F3FFFFF. When it sees an address in this range, the emulator subtracts 0x8F000000 from it before performing the memory operation. This allows the kernel to bypass address translation and read and write directly to physical memory. See it in use in `kalloc()` in `kalloc.c`.

The layout of kernel memory is provided:
![kmem layout](https://github.com/pclava/yeast/blob/main/docs/kernel_mem_layout.png)

Virtual user memory is divided as:
- 0x00400000 : user text
- 0x10010000 : user data
- 0x10400000 : user heap
- 0x7ffffffc : user stack (grows down)

## Representation in code
The file `cpu.h` provides the means of interacting with the CPU registers, and represents the current CPU state in a `cpu` structure:
```c
struct cpu {
    struct context context; // Scheduler context
    struct proc *proc;      // Currently running proc
};
```
This keeps track of the *scheduler* context and a pointer to the currently running process (see Processes).

`memlayout.h` provides definitions of the memory layout described above.

## Example: following yeast from boot to the first process
When the emulator starts, it begins execution at the first instruction in kernel text, which is in `boot.s`. This code performs the minimal amount of initialization required before starting the kernel:
```s
.globl _entry
_entry:
    # Initialize kernel stack pointer
    li  $sp, 0x9ffffffc

    # Jump to start routine
    jal start
```

It calls `start()`, a function in `main.h`, which itself calls `kernel_main()`. This function initializes the kernel and the first process:

```c
static void kernel_main(void)
{
    // SYSTEM INITIALIZATION
    term_init();
    kinit();
    procinit();

    int_on(); // Enable interrupts, but they won't come through until userret because EXL is on

    // Initialize first process
    first_proc();

    // Enable terminal press echo
    term_echo(1);

    // Jump to scheduler
    scheduler();
}
```

It performs some initialization and initializes the first process by jumping to `first_proc()` in `proc.c`.

```c
void first_proc(void) {

    // Find an open process, and assign its PID
    struct proc *p = pfind();
    if (p == NULL) return; // TODO

    // Allocate trapframe
    p->trapframe = (struct trapframe *)(kalloc() + UMEM_ALIASDIFF);
    if (p->trapframe == NULL) {
        return; // TODO: could fail
    }

    // Initialize context
    memset(&p->context, 0, sizeof(struct context));
    p->context.ra = (uint32_t)forkret;              // Set context return to forkret, so we end up there on first scheduling
    p->context.sp = KSTACK0-((p->PID+1)*PAGE_SIZE);  // Allocate a page of kernel stack

    // Initialize trapframe
    memset(p->trapframe, 0, sizeof(struct trapframe));

    // Prepare for run
    p->state = RUNNABLE;
}
```

In `first_proc()`, we find an open slot in the process table (this will always be slot 0), allocate a trapframe for the process in a free frame of physical memory, and initialize the process context. Here, notice that we set the context’s return address `$ra` to a function `forkret`. Remember this for later. We also set the kernel stack pointer, before marking the process *runnable* and returning.

Back in `kernel_main()`, we enable terminal echoing and jump to the scheduler in `proc.c`.

Inside the scheduler:
```c
void scheduler() {
    while (1) {
        for (struct proc *p = proctable; p < &proctable[NPROC]; p++) {
            if (p->state == RUNNABLE) {
                switch_to(p);
            }
        }
    }
}
```

We iterate through the process table, looking for the first runnable process. At this point, there is only one runnable process, process 0, which we just initialized. It calls `switch_to()` on this process.

Inside `switch_to()`, we prepare to switch to the process:
```c
void switch_to(struct proc *p) {
    // This code occurs in the scheduler context

    // Register trapframe
    register_trapframe(p->trapframe);

    // Set current process ID and register process with CPU
    set_asid(p->PID);
    cpu.proc = p;

    // Make running
    p->state = RUNNING;

    // Switch
    swtch(&cpu.context, &p->context);

    // When process switches back to kernel (say, on yield() or sleep()), we end up here
}
```

Here, we register the process trapframe, set the ASID in EntryHi, tell the CPU which process it is, mark the process *running*, and switch to its context. `swtch()` is discussed in more detail later, but for now just know that it jumps to the return address of the new context. Earlier, we set this to `forkret`, so we jump there:

```c
void forkret(void) {

    struct proc *p = getproc();
    if (p->PID == 0) {
        exec(0);
    }

    prepare_return();
    userret();
}
```

Here, if the process is the first, we need to call `exec()` to load its contents. Any other process will already have been called with `exec()`. THIS IS A TEMPORARY SOLUTION UNTIL I IMPLEMENT THE FILE SYSTEM. Note that `exec` sets the program counter in the trapframe to the first instruction in user text.

Once the code is loaded, we can prepare the user-space return by jumping to `prepare_return()` in `trap.c`, which does a small amount of work before calling `prepare_return_pure()` in `trap_pure.s`

```c
void prepare_return(void) {
    struct proc *p = getproc();
    p->trapframe->kernel_sp = KSTACK0-((p->PID+1)*PAGE_SIZE);
    prepare_return_pure();
}
```

Namely, it resets the kernel stack pointer to the start of this process’s kernel stack, resetting the context.

In `prepare_return_pure()`, we set the CPU mode to user, set `EXL` on if it was turned off, load the trapframe, and put the program counter in `EPC`.

In `userret()` in `trap_pure.s`, we reload the trapframe and call `eret`, which lowers `EXL` and sets the program counter to the value in `EPC`, which `exec()` set as the first instruction in user space.

We are now running the first user process.