## Processes and their representation in code
Everything related to processes is handled in `proc.h` and `proc.c`. A process is represented by the `proc` structure:
```c
struct proc {
    unsigned char PID;              
    struct context context;         
    struct trapframe *trapframe;    
    volatile enum procstate state;  
    void *chan;                     
    void *pbrk;                     
    unsigned char parent;           
    unsigned int pages;            
};
```

The most important things here are the `PID`, `context`, `trapframe`, and `state`.

The process ID, or PID, is a unique identifier for the process.

The **trapframe** is the entire set of CPU registers. We must save *all* of them, including the program counter, because we want the kernel to be transparent to the process: from a user program’s perspective, it should seem to have complete control over the CPU, memory, files, and I/O for the entirety of its execution. Since the kernel can take over at any point, we need to save and restore the trapframe every time we enter and leave the kernel. Trapframes are stored in a free frame of physical memory, as in `first_proc()`:

```c
p->trapframe = (struct trapframe *)(kalloc() + UMEM_ALIASDIFF);
```

The **state** tells us what the process is currently doing. `RUNNABLE` means the process is waiting to be run, `SLEEPING` means the process is waiting for an event, and `RUNNING` means the process is currently running.

The **context** represents the associated kernel thread. More on contexts in the next section.

Process structures are stored in a fixed-length table, defined in `proc.h` as `proctable`. It has 64 slots by default. A process’s ID is defined by its index in the process table.

## Context switches
In a context, we store the caller-saved registers in addition to `$ra` and `$sp`, with `$sp` pointing to the kernel stack. The context can be thought of as representing a state or thread of the kernel. A context is born when we enter the trap and is destroyed upon leaving it, often being paused in between.

We only save the caller-saved registers because we are moving between discrete functions in kernel space, much like normal user code only saves caller-saved registers when moving between functions. Does the kernel need its own trapframe? Since there’s only one kernel space, it’s easier to push the registers to the stack if a trap comes in, which `_kerexc` does when a trap occurs in kernel space (`boot.s`).

Each process gets its own context, and we have an additional context for the scheduler (saved in `cpu`). Each context gets a page in the kernel stack, starting at `KSTACK0 - (PID+1)*PAGE_SIZE`. The scheduler gets the first page, and each process gets a page under that based on its ID.

Context switching is the process of switching kernel threads, which is necessary to separate processes from each other and the scheduler. Crucial to this process is the `swtch()` function, defined in `cpu.s`, and it’s worth taking the time to think about this:

```asm
# void swtch(struct context *old, struct context *new);
.globl swtch
swtch:
    # Save old context callee-saved registers
    sw      $ra, 0($a0)
    sw      $sp, 4($a0)
    sw      $fp, 8($a0)
    sw      $gp, 12($a0)
    sw      $s0, 16($a0)
    sw      $s1, 20($a0)
    sw      $s2, 24($a0)
    sw      $s3, 28($a0)
    sw      $s4, 32($a0)
    sw      $s5, 36($a0)
    sw      $s6, 40($a0)
    sw      $s7, 44($a0)

    # Load new context callee-saved registers
    lw      $ra, 0($a1)
    lw      $sp, 4($a1)
    lw      $fp, 8($a1)
    lw      $gp, 12($a1)
    lw      $s0, 16($a1)
    lw      $s1, 20($a1)
    lw      $s2, 24($a1)
    lw      $s3, 28($a1)
    lw      $s4, 32($a1)
    lw      $s5, 36($a1)
    lw      $s6, 40($a1)
    lw      $s7, 44($a1)

    # Return to where new context was supposed to return after swtch()
    jr      $ra
```

`swtch` takes as arguments the old context and the new context. It straightforwardly saves the appropriate registers and loads them from the new context. Notably, it loads a new `$ra`. Because of this, `swtch` will not return to the thread that just called it. Instead, it will return to where the new thread last called `swtch` itself. We won’t return to the old thread’s `swtch` until `swtch` is called again.

In this sense, we can see how `swtch` pauses a context. 

How do we switch between processes? A switch can only happen in one of two cases: a call to `sleep()` or a timer interrupt.

## Sleep and wakeup
Let’s look at the code for `sleep()` in `proc.c` to see how context switching works:
```c
void sleep(void *chan) {
    struct proc *p = getproc();
    p->state = SLEEPING;
    p->chan = chan;
    sched(p);
}

void sched(struct proc *p) {
    swtch(&p->context, &cpu.context);
}
```

It’s meaningful to discuss in which context specific kernel functions occur. In the case of `sleep` and `sched`, we are in the *process context*. When we switch to the scheduler context (`cpu.context`), we will resume the scheduler from where it left off (discussed below). When the scheduler schedules our process again (after the process has been woken up with `wakeup()`, we will resume right after the call to `swtch()` in `sched()`.
Notice that from our context’s point of view, `swtch` did nothing.

`sleep` and `wakeup` work using “channels”. A channel is any arbitrary number, but is typically a pointer to an object the two threads share. In `wakeup`, we wake up any process sleeping on the given channel:

```c
void wakeup(const void *chan) {
    // Loop through process table waking up any sleeping process
    for (struct proc *p = proctable; p < &proctable[NPROC]; p++) {
        if (p->state == SLEEPING && p->chan == chan) {
            p->state = RUNNABLE;
        }
    }
}
```

For an example of how sleep is used, consult `term_read()` and `term_intr()` in `tty.c`: when we try to `read()` from the terminal, we read until we see a newline, but we first need to `sleep()` until we receive input. We sleep on the `&cons` channel because `term_intr()`, the function that will wake us up, also has access to this struct:

```c
int term_read(uint8_t *dst, int32_t n) {
    const uint32_t target = n;

    while (n > 0) {
        // Wait until write pointer has advanced (int handler has written something)
        while (cons.r == cons.w) {
            sleep(&cons);
        }

        const char c = cons.buf[cons.r++ % INPUT_BUF_SIZE]; // Read char and increment read ptr

        *dst++ = c;

        dst++;
        --n;

        if (c == '\n') {
            // Finished
            break;
        }
    }
    return (int32_t) target-n;
}
```

When we call `sleep`, we pause the context (the one handling the process’s syscall) and put the process to sleep. We will end up back in the scheduler context, wherever it last called `swtch`. 

Eventually, a newline will come in, or a key will come in that fills the input buffer, and `term_intr` will call `wakeup()`:

```c
// part of term_intr()
...
if (c != 0 && cons.e - cons.r < INPUT_BUF_SIZE) {
	// Echo to user
	if (echo) term_putchar((char) c);

	// Store in buffer
	cons.buf[cons.e++ % INPUT_BUF_SIZE] = (char) c;
	
	if (c == '\n' && echo) term_putchar('\r'); // Also send carriage return
	
	// If newline or no more buffer space, "write" the entry
	if (c == '\n' || c == C('D') || cons.e - cons.r == INPUT_BUF_SIZE) {
	    cons.w = cons.e;
	    wakeup(&cons);
    }
}
...
```

Now, the waiting process will be marked `RUNNABLE` and will eventually be scheduled. When this happens, we end up - as always - wherever this context last called `swtch`. In this case, that’s the `sched` call inside `sleep`. Notice that we don’t immediately enter the user code of this process! We then return from `sleep` and process the incoming data, as expected. Once the syscall completes, we return to `usertrap`, where we finally return from the trap back to user code.

## Scheduling
Scheduling is the practice of selecting a new process to run on the CPU and switching to it.

After the kernel initializes, it jumps to `scheduler()` in `proc.c`. This is an infinite loop, and the scheduler context will never leave this loop:

```c
void scheduler() {
    while (1) {
        int found = 0;
        for (struct proc *p = proctable; p < &proctable[NPROC]; p++) {
            if (p->state == RUNNABLE) {
                switch_to(p);
                found = 1;
            }
        }
        if (!found) {
            asm volatile ("wait");
        }
    }
}
```

The scheduler follows a **round-robin** algorithm (this function is where you would implement a different scheduling algorithm). In this algorithm, we switch processes on every timer interrupt (or whenever the current process sleeps). The scheduler finds the next runnable process and calls `switch_to()`:

```c
void sched(struct proc *p) {
    swtch(&p->context, &cpu.context);
}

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
    sched(p);

    // When process switches back to kernel (say, on yield() or sleep()), we end up here
}
```

The scheduler context is paused at this call to `swtch` and will resume there.