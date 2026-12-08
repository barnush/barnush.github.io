---
layout: post
title: "Zero It Out!"
---

## Leaving things behind
When a program starts, a lot of code runs before yours does. The kernel sets up the initial stack, and then the dynamic linker and the C runtime startup code run functions that use it. All of that code **leaves** values behind on the **stack**, and your code later reuses the same memory.

If you are familiar with assembly (I recommend learning it, because it teaches you a lot about how computers work), you might know the register **rsp**. This is the stack pointer register. It points to the top of the stack, which is the lowest address currently in use.

![The rsp register and the stack]({{ '/assets/images/s08-i01.webp' | relative_url }})

## What is a stack
Imagine it as a horizontal line, with lower addresses on the left and higher addresses on the right. It works a bit backwards: if we move "left", we extend the stack, and if we move "right", we shrink it again.
As you can see, to extend the stack with new values we actually have to decrement rsp. Let's say I want my program to reserve 128 bytes of stack space. I subtract 128 from **rsp**.

![Reserving 128 bytes on the stack]({{ '/assets/images/s08-i02.webp' | relative_url }})

Now I have the bytes [rsp + 0] through [rsp + 127] **(127 because we start counting at 0, so 0 through 127 is 128 bytes)**.

## THEY LEFT SOME VALUES AFTER THE PARTY!
If you look through your reserved stack space, you might find random "undefined" values, such as -182138.00 or 2831. This is because the stack **never clears itself**. The stack pointer just moves to wherever it needs to be. When a function returns, it moves rsp back to where it was when the function was called, but the bytes it wrote at the lower addresses are still there, **unchanged**, until something overwrites them.

This is why you must initialize a variable before you read it. In C, you can zero an array when you declare it:

```c
#include <stdio.h>

int main() {
    int numbers[10] = {0};

    return 0;
}
```

This way, every byte our array needs is set to zero. The compiler figures out how.
In this case it has to clear 40 bytes, because we store 10 numbers and each one is 4 bytes: on x86-64 Linux, an int is 32 bits (4 bytes).

## Can you see what other programs store?
No. Each process has its own virtual memory and its own stack, and the kernel gives a new process zeroed memory, so you will never find another program's leftovers in your stack. What you can see is what earlier code in **your own** process left behind: the startup code, library functions, and your own functions that already returned. Understanding exactly what ends up there is a "complex" topic. I recommend learning C and assembly to get a better picture, because it could fill a whole book. It involves calling conventions, callers and callees, callee-saved registers, rip, and more.

## Good to know
Whenever you call a function, the **rip** register comes into play. It holds the address of the next instruction the CPU will execute. Let's say we call a function from a shared library. In assembly:

```nasm
call library_function

mov rsi, rax
mov rdi, 1
mov rdx, 256
mov rax, 1
syscall
```

Let's say library_function returns a pointer in rax, and we can read 256 bytes from it. We copy that pointer into rsi first, because the next lines overwrite rax with the syscall number (1 is write, and rdi = 1 means stdout).

When the CPU executes call, it **pushes the address of the next instruction onto the stack** and then jumps to the function.

When the function finishes, it executes **ret**, which pops that address off the stack and puts it into **rip**. This is how the CPU gets back to the caller and continues executing its instructions. It also means that whatever the function does with rsp, it has to restore it before ret, so that ret pops the caller's return address and not something else.
