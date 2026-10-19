Read the section **Traps and Syscalls** before reading this one.

## Interrupt handling
By now we know how traps are received and processed by the machine and that interrupts are a kind of trap.

Interrupts are handled specifically by the `devintr` function in `trap.c`:

```c
int devintr(void) {
    const enum Interrupt cause = get_interrupt();

    switch (cause) {
        case TIMER_INTERRUPT:
            return 2; // usertrap will handle
        case KEY_DOWN:
            intr_keydown();
            return 1;
        case KEY_UP:
            intr_keyup();
            return 1;
        case NO_INTERRUPT:
        case DISPLAY_REFRESH:
        default:
            printk(KERNEL_MSG "Unrecognized interrupt %u\n\r", cause);
    }
    return 0;
}
```

Here, we read the source of the interrupt from the status register and switch on it.

The emulator currently only issues 4 interrupts:
- The timer is issued periodically. The frequency is currently fixed by the emulator
- Keydown and keyup interrupts register key presses and key releases, respectively. The hardware places the scancode in a register in IO memory.
- The display refresh is issued when the emulator is in graphical mode, which the kernel does not currently support.

On a timer interrupt, we return a special value so that `usertrap()` knows to yield the process. **This is the most important part of the entire kernel**. The timer interrupt and subsequent call to `yield()` allow the kernel to regain control and perform necessary management. 

## The terminal
The terminal emulates a VGA mode 7 console. It is 80 columns by 25 rows, with characters that are 9x14 pixels. It supports the typical 16 colors.

For more information, consult [wikipedia](https://en.wikipedia.org/wiki/VGA_text_mode).

The hardware reads from a buffer at the start of IO memory, whose address can be accessed with the `VGA_MEMORY` macro. It is a linear array in which each entry consists of two bytes: the upper byte contains color information, and the lower byte holds the ASCII code for the character.

To write a key to the terminal, the function `term_putentryat()` places the two-byte VGA entry at the corresponding location in the buffer. This is then read by the hardware and rendered. To calculate the index in the buffer for a given `(x,y)` coordinate, we do `const size_t index = y * VGA_WIDTH + x`, where `VGA_WIDTH` is 80. 

The function `vga_entry` in `vga.h` takes a character and VGA color entry (combination of foreground, background) and returns the corresponding two-byte value to write to the buffer.

## Example: following a key press
To understand how a key press ends up on the screen, let’s follow it from start to finish.

When the user presses a key, the hardware issues an interrupt. We follow the same path we’ve seen before:
1. exception vector
2. `usertrap` 
3. `devintr`
4. `intr_keydown`

Inside `intr_keydown`:
```c
static void intr_keydown(void) {
    // Read character from register
    const uint8_t scancode = read_key_register();

    // Shift
    if (scancode == 225 || scancode == 229) {
        keyboard_state.shift = 1;
        return;
    }
    // Caps lock
    if (scancode == 57) {
        keyboard_state.caps = !keyboard_state.caps;
        return;
    }
    // Control
    if (scancode == 224 || scancode == 228) {
        keyboard_state.control = 1;
        return;
    }

    uint8_t c = key_from_scancode(scancode);

    // Control characters
    if (keyboard_state.control) {
        c &= 0x1f;
    }

    // Send to terminal
    term_intr(c);
}
```

Here, we read the scancode from the key register. This is one byte in IO memory at `0xFFFFFA00`. If the key is shift, capslock, or control, we update the keyboard state (the terminal code will read this state later).

Otherwise, we convert the scancode to a key with the function `key_from_scancode` provided by `keyboard.s`, and convert it to the corresponding control code if control is being held (note: handling key *releases* as well as presses lets us know when a key is being held).

Finally, we send this character to the terminal with `term_intr`:

```c
void term_intr(uint8_t c) {
    // Apply modifiers
    if (keyboard_state.shift) {
        c = shift(c);
    }
    if (keyboard_state.caps || keyboard_state.shift) {
        if (c >= 0x61 && c <= 0x7a) {
            c -= 0x20;
        }
    }

    switch (c) {
        case C('P'):    // debug stuff
            procdump();
            break;
        case C('U'):    // Kills the line
            while (cons.e != cons.w &&
                cons.buf[(cons.e - 1) % INPUT_BUF_SIZE] != '\n') {
                cons.e--;
                term_putchar('\b');
            }
            break;
        case C('['):    // Escape
            kernel_terminate(0);
            break;
        case C('H'):    // Backspace
        case '\x7f':    // Delete
            if (cons.e != cons.w) {
                cons.e--;
                term_putchar('\b');
            }
            break;
        default:
            // if character is not zero and there is space in buffer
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
            break;
    }

}
```

We first apply any modifiers (shift or caps lock), then switch on the character. This code also handles the input buffer, which we can ignore. If the character was backspace, we send that character to `term_putchar`, which catches it and performs the necessary erasure.

If it’s a normal, printable character, we finally call `term_putchar` to echo it to the screen.