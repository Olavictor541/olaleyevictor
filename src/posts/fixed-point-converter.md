---
title: Storing decimals in binary
subtitle: A C program that turns decimal numbers into 0s and 1s, and back, without using floats
date: 2026-09-27
kind: project
tags: [c, binary, number systems, beginner friendly]
---

Computers only understand **0s and 1s**. So how does a computer store a number like `3.75`? I built a small C program to find out. It turns decimal numbers into binary, and binary back into decimal.

I built this while studying computer systems at Vancouver Island University.

## Binary in 30 seconds

In normal (decimal) numbers, each place is worth 10 times the one to its right: ones, tens, hundreds.

In **binary**, each place is worth **2 times** the one to its right:

```
place value:   8   4   2   1
binary:        0   1   1   0    → 4 + 2 = 6
```

After the point, it keeps halving: **½, ¼, ⅛…**

```
place value:   2   1  .  ½   ¼
binary:        1   1  .  1   1    → 2 + 1 + ½ + ¼ = 3.75
```

So `3.75` in binary is `11.11`.

## What "fixed-point" means

My program stores every number in **32 boxes** (bits):

- the first **16 boxes** hold the whole number part
- the last **16 boxes** hold the part after the point

The point is always in the middle, in the same place, which is why it's called **fixed-point**.

| Decimal | Whole part (16 bits) | Fraction part (16 bits) | Back to decimal |
|---|---|---|---|
| `3.75` | `0000000000000011` | `1100000000000000` | `3.75000` |
| `0.5` | `0000000000000000` | `1000000000000000` | `0.50000` |
| `255.125` | `0000000011111111` | `0010000000000000` | `255.12500` |
| `10.1` | `0000000000001010` | `0001100110011001` | `10.09999` 🤔 |

Look at that last row. I'll explain it at the end.

## My one rule: no `float`

C has a type called `float` for decimal numbers. But a `float` is already a slightly rounded version of the number. Using it to work out the binary would be like measuring with a ruler that's a tiny bit off: the mistakes sneak into your answer.

So my program uses **only whole numbers (integers)** to do the maths.

## Step 1: the whole part, divide by 2

To turn a whole number into binary, keep dividing by 2 and write down the **remainders**. Example with `6`:

```
6 ÷ 2 = 3  remainder 0
3 ÷ 2 = 1  remainder 1
1 ÷ 2 = 0  remainder 1
```

Read the remainders from the bottom up: `110`. That's 6. ✔️

My code does this, filling the boxes from right to left:

```c
for (int i = word_size - 1; i >= 0; i--) {
    quotient = total / 2;       // divide by 2
    remainder = total % 2;      // the remainder is the next bit (0 or 1)

    arr[i] = remainder + '0';   // store it as the character '0' or '1'
    total = quotient;

    if (i == 0 && total > 0) {  // all 16 boxes are full, but there's still more number left
        free(arr);              // the number is too big to fit, so give up safely
        return NULL;
    }
}
```

That last `if` is a safety check. If the number is too big for 16 boxes, the program says "this doesn't fit" instead of quietly giving a wrong answer.

## Step 2: the fraction part, multiply by 2

For the part after the point, you do the opposite: **multiply by 2**. If the result reaches 1 or more, the next bit is `1` and you take the 1 away. Otherwise the bit is `0`.

Example with `.75`:

```
0.75 × 2 = 1.5   → bit 1  (keep 0.5)
0.5  × 2 = 1.0   → bit 1  (keep 0)    done
```

So `.75` = `.11` in binary. ✔️

But `0.75` is a decimal number, and I said no floats! The trick: write `.75` as a fraction of two whole numbers, **75 out of 100**. Then "is it 1 or more?" becomes "is the top number at least 100?":

```
75 × 2 = 150   → 150 ≥ 100, so bit 1   (150 − 100 = 50)
50 × 2 = 100   → 100 ≥ 100, so bit 1   (100 − 100 = 0)   done
```

Same answer, using only whole numbers:

```c
unsigned long numerator = strtoul(number, NULL, 10);   // "75" becomes the number 75
unsigned long denominator = 1;
for (int i = 0; i < len; i++) denominator *= 10;        // 2 digits, so 100

while (numerator > 0 && i < FIXED_POINT_PART_MAX_DIGITS) {
    numerator *= 2;                       // multiply by 2
    if (numerator >= denominator) {       // did it reach "1 or more"?
        temp[i++] = '1';
        numerator -= denominator;         // take the 1 away
    } else {
        temp[i++] = '0';
    }
}
```

## Borrowing memory

Each answer is a new piece of text, so the program **borrows memory** for it with `malloc`. Borrowed memory has to be **given back** with `free`, or the program slowly uses up more and more memory. That's called a **memory leak**. My functions free every temporary piece they make before finishing.

## So why is 10.1 not 10.1?

Try writing `1/3` as a decimal: `0.33333…` forever. You have to stop somewhere, so it's never exactly right.

`0.1` has the same problem **in binary**: it's `0.0001100110011…` forever. My program only has 16 boxes for the fraction, so it stops, and what's left is just a tiny bit less than `0.1`. That's why it comes back as `0.09999`.

It's not a mistake in my code. **Every computer has this problem**. It's the same reason that in many programming languages, `0.1 + 0.2` gives `0.30000000000000004`.

