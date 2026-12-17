---
title: Sorting numbers in assembly language
subtitle: Merge sort written in ARM64 assembly, the language closest to the processor
date: 2026-12-16
kind: project
tags: [assembly, arm64, recursion, beginner friendly]
---

Most code is written in languages like Python or C++. Underneath, the processor only understands very small, simple instructions like "add these two numbers" or "copy this value". Writing those instructions directly is called **assembly language**.

I wrote **merge sort**, a way of sorting numbers, in **ARM64 assembly**, the kind used by phones and newer Macs.

I built this while studying computer systems at Vancouver Island University.

```
Input:   38 27 43 3 9 82 10 -5 27 0
Sorted:  -5 0 3 9 10 27 27 38 43 82
```

## How merge sort works (with cards)

Imagine sorting a shuffled pile of cards:

1. **Split** the pile in half, then split each half again, until every pile has just **one card**. A single card is already sorted!
2. **Merge** piles back together, two at a time. Look at the top card of each pile, take the **smaller** one, and repeat until both piles are empty.

```
[38 27 43 3]
[38 27] [43 3]          split
[38] [27] [43] [3]      split until single cards
[27 38] [3 43]          merge pairs
[3 27 38 43]            merge again, sorted ✔️
```

A function that calls **itself** (like splitting a pile, then splitting the halves) is called **recursive**.

## What's different in assembly

In C++, you write `int mid = (low + high) / 2;` and the compiler handles everything for you. In assembly there are **no variables**. You get:

- **Registers**: about 31 tiny storage boxes inside the processor, named `x0`, `x1`, `x2`, … `x30`
- **Memory**: the much bigger storage outside the processor

There are also rules about which box is used for what. For example, a function's inputs go in `x0`, `x1`, `x2` and so on. My `merge_sort` gets:

- `x0`, where the numbers are in memory
- `x1`, the first position (`low`)
- `x2`, the last position (`high`)

## The hard part: remembering where to go back to

When a function calls another function, the processor writes down **where to come back to** in a register called `lr` (the "link register").

Merge sort calls **itself**. Each new call writes over `lr`, so the earlier "come back here" note is lost, and the program wouldn't know where to return to.

The fix is to save the note before calling. Programs keep a **stack**: a pile of saved notes, like a stack of plates. You put things on top, and take them off the top later.

```asm
merge_sort:
    cmp   x1, x2              // is low >= high? (only one number)
    b.ge  base_case           // if yes, it's already sorted, so stop

    stp   fp, lr, [sp, #-16]! // save "where to go back to" on the stack
    mov   fp, sp

    sub   sp, sp, #32         // make room on the stack
    str   x0, [sp]            // save where the numbers are
    stp   x1, x2, [sp, #8]    // save low and high
    str   x19, [sp, #24]      // save x19 before I use it

    add   x19, x1, x2         // mid = low + high
    asr   x19, x19, #1        // ...divided by 2 (shifting right by 1 halves a number)
```

Then the function calls itself on the **left half**, calls itself on the **right half**, and finally calls `merge` to join them. At the end, it takes its saved notes back off the stack and returns.

Why keep `mid` in `x19`? Because of another rule: registers `x19` to `x28` are **guaranteed to still hold your value after a function call**. Other registers might get overwritten.

## Making space for the merge

Merging needs a little scratch space to build the sorted pile. I made room for it on the stack. ARM64 has one strict rule here: **the stack must always move in steps of 16 bytes**. So I round the size up to the next multiple of 16.

Each number takes 4 bytes. For 10 numbers that's 40 bytes, and the next multiple of 16 is **48**:

```asm
add   x10, x10, #15     // 40 + 15 = 55
lsr   x10, x10, #4      // 55 ÷ 16 = 3   (dropping the remainder)
lsl   x10, x10, #4      // 3 × 16  = 48  ✔️
sub   sp, sp, x10       // make 48 bytes of room on the stack
```

`lsr` and `lsl` shift bits right and left. Shifting by 4 places is the same as dividing or multiplying by 16, but much faster.

## Finding the number at position i

In C++, `array[3]` just works. In assembly you work out **where it is in memory** yourself. Each number is 4 bytes, so position 3 is **3 × 4 = 12 bytes** after the start:

```asm
ldr  w16, [x0, x11, lsl #2]   // load the number at position x11
```

This means: start at `x0` (where the numbers begin), add `x11 × 4` (`lsl #2` multiplies by 4), and load the number found there.

## Testing

I ran it on random numbers, numbers already in order, numbers in reverse order, and numbers with lots of repeats and negatives. Every list came out correctly sorted.
