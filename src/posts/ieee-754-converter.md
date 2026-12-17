---
title: How computers store negative numbers and decimals
subtitle: I built the 0s and 1s of a float by hand, step by step, in C
date: 2026-10-19
kind: project
tags: [c, ieee 754, binary, beginner friendly]
---

In binary there's no minus sign and no decimal point, only 0s and 1s. So how does a computer store `-5`, or `-6.75`? I wrote a C program that does it the same way computers do, one bit at a time, so I could see every step.

I built this while studying computer systems at Vancouver Island University.

I'll use **4 bits** in the examples to keep them short. My program uses 32, but the ideas are the same.

## Idea 1: use the first bit as the sign (sign-magnitude)

The simplest idea: the first bit means **+ or −**, and the rest is the number.

```
 5  →  0 101
-5  →  1 101
```

Easy to read, but it has problems. There are **two zeros** (`0000` is +0 and `1000` is −0), and normal adding gives the wrong answer for negative numbers.

## Idea 2: two's complement (what computers really use)

To make `-5`, take `5`, **flip every bit**, then **add 1**:

```
 5           →  0101
flip bits    →  1010
add 1        →  1011   = -5
```

Why bother? Because now **normal adding just works**:

```
  0101   ( 5)
+ 1011   (-5)
------
 10000   → keep only 4 bits → 0000 = 0  ✔️
```

The computer doesn't need special rules for negative numbers. That's why every modern CPU uses it.

My code does exactly those two steps, flip then add 1:

```c
void twos_complement(char* number) {
    ones_complement(number);     // step 1: flip every bit (0 → 1, 1 → 0)

    char carry = '1';            // step 2: add 1, starting from the right
    for (int i = strlen(number) - 1; i >= 0 && carry == '1'; i--) {
        number[i] = one_bit_add(number[i], '0', carry, &carry);
    }
}
```

The loop stops as soon as there's nothing left to carry, just like adding by hand.

## Idea 3: biased-127

Another trick: add **127** to the number before storing it, so it's never negative.

```
 5   → 5 + 127 = 132  → 10000100
-5   → -5 + 127 = 122 → 01111010
```

This looks strange on its own, but floats use it for one of their parts. Keep reading.

## Decimals: a float is scientific notation in binary

You've seen scientific notation in science class: `6750 = 6.75 × 10³`.

A **float** does the same thing in binary. It stores three pieces in 32 bits:

```
[ sign: 1 bit ][ exponent: 8 bits ][ fraction: 23 bits ]
```

Here's `-6.75`, step by step:

1. **Convert to binary:** `6` is `110`, and `.75` is `.11`, so `6.75` = `110.11`
2. **Slide the point** until only one `1` is in front of it: `110.11` = `1.1011 × 2²` (the point moved 2 places left)
3. **Exponent:** `2`, stored with biased-127 (Idea 3!): `2 + 127 = 129` = `10000001`
4. **Fraction:** the digits after the point: `1011000…`. The `1` in front is always there, so it isn't stored, which saves a bit.
5. **Sign:** negative, so `1`

```
1  10000001  10110000000000000000000   = -6.75
```

Step 2, sliding the point, was the hardest part to code. I called it `normalize()`:

```c
if (first_one < int_length) {
    // the number is 1 or bigger: slide the point LEFT, exponent goes UP
    *exponent += int_length - 1 - first_one;
} else {
    // the number is smaller than 1: slide the point RIGHT, exponent goes DOWN
    *exponent -= first_one + 1;
}
```

## Did I get it right?

I compared my program's output with what a real computer produces:

| Number | My program | Real computer |
|---|---|---|
| `-6.75` | `11000000110110000000000000000000` | exactly the same ✔️ |
| `0.15625` | `00111110001000000000000000000000` | exactly the same ✔️ |
| `10.1` | ends in `…1001` | ends in `…1010` |

`10.1` is off by **one bit at the very end**. Here's why. In binary, `0.1` goes on forever (`0.000110011001100…`), so after 23 bits something has to give.

- **My program cuts it off**, like turning `2.67` into `2.6`
- **A real computer rounds it**, like turning `2.67` into `2.7`


