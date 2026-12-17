---
title: How a computer does maths with only 0s and 1s
subtitle: Adding, subtracting, multiplying and dividing binary numbers like a CPU, in C
date: 2026-11-01
kind: project
tags: [c, computer architecture, binary, beginner friendly]
---

When you type `5 * 3`, a tiny part of the processor called the **ALU** (arithmetic logic unit) works it out using only 0s and 1s. I wanted to know how, so I wrote a C program that does adding, subtracting, multiplying and dividing **on binary strings, bit by bit**, the way the chip does, instead of letting C's `+`, `-`, `*` or `/` do the work.

I built this while studying computer systems at Vancouver Island University.

My program uses 32 bits. In the examples I'll use **4 bits** so they're short.

## Adding: just like on paper

Binary addition works like the addition you learned in school. Add each column from right to left, and **carry** when it gets too big. In binary, `1 + 1 = 10`, so you write `0` and carry `1`.

```
   carry:  1 1
           0 0 1 1    (3)
         + 0 0 0 1    (1)
         ---------
           0 1 0 0    (4)  ✔️
```

My code does exactly this, one column at a time, passing the carry along to the next column.

## Overflow: when the answer doesn't fit

With 4 bits, the biggest positive number is `0111` (7). What's `7 + 1`?

```
   0111  (7)
 + 0001  (1)
 ------
   1000  → but in two's complement this means -8 😬
```

It's like a car's odometer rolling over from 99999 back to 00000. The answer **doesn't fit**, and that's called **overflow**.

The way to catch it is simple: **if you add two positives and get a negative, or two negatives and get a positive, it overflowed.** Two positives can never make a negative. In code, the first bit is the sign:

```c
// both numbers have the same sign, but the answer has the other sign
if ((number1[0] == number2[0]) && result[0] != number1[0]) {
    free(result);
    return NULL;   // overflow: report it instead of giving a wrong answer
}
```

## Subtracting: add the negative

Here's a neat trick: **`a − b` is the same as `a + (−b)`**. To make a number negative you flip its bits and add 1 (that's two's complement). So subtracting needs no new code at all: negate, then add.

## Multiplying: Booth's algorithm

Multiplying on paper is really **adding and shifting**. You multiply by each digit, move one place left, and add everything up. Computers do the same.

**Booth's algorithm** adds one clever shortcut. Say you're multiplying by `7`, which is `0111` in binary. Normally that's 3 additions, one for each `1`. But `7` is also `8 − 1`, so you can do **one subtraction and one addition** instead. For long runs of 1s, that saves a lot of work.

The algorithm uses four "registers", little storage boxes:

- **M**, the first number
- **Q**, the second number
- **A**, where the answer is built up (starts at 0)
- **Q₋₁**, one extra bit (starts at 0)

Every round it looks at **two bits**, the last bit of Q and Q₋₁, and decides:

| The two bits | What to do |
|---|---|
| `1` then `0` | A = A − M (a run of 1s starts) |
| `0` then `1` | A = A + M (a run of 1s ends) |
| same | nothing |

Then it shifts everything one place right. After 32 rounds, A and Q together hold the answer.

```c
for (int count = 0; count < n; count++) {
    if (qregister[n - 1] == '1' && q_1[0] == '0') {        // "10": subtract M
        char* temp = subtract_twos_complement(aregister, mregister);
        if (temp != NULL) { free(aregister); aregister = temp; }
    }
    else if (qregister[n - 1] == '0' && q_1[0] == '1') {   // "01": add M
        char* temp = add_twos_complement(aregister, mregister);
        if (temp != NULL) { free(aregister); aregister = temp; }
    }
    group_arithmetic_shift_right(aregister, qregister, q_1, n);   // shift everything right
}
```

## Dividing: long division, with "undo"

Binary division works like the long division you did in school. Each round, the program **tries** to subtract:

- if the result is still positive, it fits: keep it, and write `1` in the answer
- if it went negative, it didn't fit: **undo** the subtraction (this is called *restoring*), and write `0`

It divides the numbers as if they were positive, then fixes the signs at the end, like you would by hand: positive ÷ negative = negative.

## Results

| Sum | My program |
|---|---|
| `12 + 30` | `42` |
| `2147483647 + 1` | overflow caught ✔️ |
| `5 − 9` | `-4` |
| `-7 × 3` | `-21` |
| `-17 ÷ 5` | `-3` remainder `-2` |
| `17 ÷ 0` | refused ✔️ |

## A bug I found while writing this

I tested a big multiplication, `-46341 × 46341`. The right answer is **−2,147,488,281**, but my program said **2,147,479,015**. Wrong number, wrong sign!

I checked it step by step. My **Booth's algorithm was actually correct**: the binary answer was perfect. The bug was in the very last step, turning the binary back into a normal number.

That helper works out the answer in a big 64-bit box (`long long`), then hands it back in a smaller 32-bit box (`int`):

```c
int signed_binary_to_integer(const char* number) {
    long long result = 0;     // big box: 64 bits
    ...
    return (int)result;       // squeezed into a small box: 32 bits
}
```
