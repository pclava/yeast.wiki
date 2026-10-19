## The trap hardware
When a trap occurs in MIPS, the cause register is populated with the trap cause, and in the case of an interrupt, with its source as well. In addition, EPC is set to the contents of the program counter when the interrupt arrived, and vaddr is set to the virtual address that caused the exception in the case of a memory exception. The PC is set by the hardware to the exception vector. In yeast and MIPSEmulator, a pointer to the exception vector must be the first word in kernel data, so the hardware knows where to go (this is done in `boot.s`).

The exception vector is a routine, defined in `boot.s`, that takes care of handing control to the kernel to handle the trap. It can go down two different paths depending on which mode the trap occurred in: `usertrap()` or `kerneltrap()`, both defined in `trap.c`.

> Note from the emulator: in a real computer, interrupts could happen at any time, and would usually happen *during* the execution of an instruction. To make everyone’s life easier, the emulator issues any pending interrupts immediately after an instruction is executed, and before the next instruction. Since the emulator bumps the PC immediately after executing an instruction, when an interrupt is processed, the PC has already been bumped, so no special care is needed to handle interrupted instructions.

## The three kinds of traps
This text uses *trap* to describe three events which follow the same basic mechanism:
- **Interrupts** are device-driven signals to the CPU. The most common interrupt is the timer interrupt, which occurs periodically. The key-down interrupt registers key presses. Interrupts are discussed in more detail later.
- **Exceptions** are caused by faulty instructions. These include illegal writes and stores, arithmetic overflow, and TLB exceptions. The latter are discussed in the section "Virtual Memory and Paging".
- **System calls** or **syscalls** are issued by a `syscall` instruction and are used by user code to request services from the kernel that require higher privileges, such as file input/output.

All three of these follow the same path until the kernel code distinguishes them in `usertrap()` or `kerneltrap()`. The different causes are described in `trap.h`.

Let’s examine `usertrap()`:
```c
void usertrap(void) {

    // Get cause
    const enum ExcCode cause = get_cause();

    // Get trapframe (so we can bump the PC if needed)
    struct trapframe *trapframe = get_trapframe();

    int kind = 0;

    // Check cause
    if (cause == SYSCALL) {
        // Syscall
        trapframe->pc += 4;
        int_on();
        syscall();
    }
    else if (cause == INTERRUPT) {
        // Interrupt
        kind = devintr();
    }
    else {
	    // Exception (bump PC, unless it's a TLB exception)
        switch (cause) {
            case TLB_MOD:
                tlb_mod();
                break;
            case TLBS_MISS:
                tlb_store_miss();
                break;
            case TLBL_MISS:
                tlb_load_miss();
                break;
            default:
                // deal with exception (preferably don't panic)
                trapframe->pc += 4;
                panic("unhandled exception");
        }
    }

    // Was a timer interrupt
    if (kind == 2) {
        // yield
        yield();
        // once control is handed back to the user, we end up here!
    }

    prepare_return();
    userret();

}
```

This is the code that determines the cause of the trap and performs different operations as a result. `get_cause()` returns the result of the exception code bits in the cause register. If it is a syscall, we call the `syscall()` function; if it is an interrupt, we call `devintr()`; and if it’s an exception, the kernel currently panics unless it’s a TLB exception. 

## Syscalls
In MIPS, system calls are distinguished by the value in `$v0`, and the arguments are read from the registers `$a0-$a3`. In this sense, they work similarly to normal functions. In fact, to the user code, a syscall should *look* exactly like an ordinary function. The wrapper functions in `usys.s` take care of this abstraction.

Let’s follow a syscall, say `sbrk()`. System calls are traps, so we will follow the same path any trap takes until `usertrap()` sees that it’s a syscall and calls `syscall()`, defined in `syscall.c`:

```c
void syscall() {
    struct trapframe *trapframe = get_trapframe();

    const uint32_t num = trapframe->v0;

    if (num > 0 && num <= SYSDOMAIN && syscalls[num]) {
        trapframe->v0 = syscalls[num]();
    } else {
	    // Failure
        trapframe->v0 = -1;
    }
}
```

The first thing we need to do is read `$v0` to determine what syscall to perform. Note that we can’t read directly from `$v0`, because the CPU registers at this point belong to the kernel. Instead, we fetch them from the trapframe. If the number in `$v0` is a valid syscall, we get the associated function from the syscall table, and place the return value of that function in `$v0`. Let’s look at the syscall table:

```c
// In syscall.h:
...
#define SYS_SBRK 9
...

static uint32_t (*syscalls[])(void) = {
    ...
    [SYS_sbrk]          = sys_sbrk,
    ...
};
```

In our case, the user wanted to perform an `sbrk` syscall, meaning we will end up in `sys_sbrk()` after this:

```c
static uint32_t sys_sbrk(void) {
    size_t n = (size_t) argraw(0);

    struct proc *p = getproc();

    if (n % 4 != 0) n += 4 - (n % 4); // Round up to nearest multiple
    if ((size_t) p->pbrk + n >= HEAPLIM) {
        // Can't allocate
        panic("out of heap space");
    }

    p->pbrk = p->pbrk + n;
    return (uint32_t) p->pbrk;
}
```

Here, we make use of the `argraw(n)` function, which returns the value of the n’th argument register (in the trapframe, of course). `sbrk` only takes one argument, the number of bytes.

At this point, we execute whatever code the syscall requires. For `sbrk`, this is raising the program’s `pbrk`.

Once that’s done, we need to return a value. This is represented as a `uint32_t` as it will be placed in `$v0`. `sbrk` returns the new `pbrk`.

## Writing a new syscall
With this framework, adding a new syscall to yeast is easy:
1. Assign the syscall a number, and add its definition to `syscall.h`. The format should be `SYS_[name]` for the identifier. If it is the largest syscall number in the list, update `SYSDOMAIN` (so the compiler knows how big to make the syscall table)
2. In `syscall.c`, write the associated function with the name `sys_[name]`. Inside, extract any needed arguments with `argraw(n)`, write the code for whatever the syscall should do, and return a value as a `uint32_t`.
3. Add the function to the syscall table
4. Declare the user-level wrapper function in `user/defs.h` and define it in `usys.s`.
