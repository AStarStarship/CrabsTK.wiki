# 1 Overview

This document outlines a method to increase performance of integer-to-string (ItoS) conversion using separate strategies for small and larger numbers. For strings of length 5 or more both the least and most significant decimals are simultaneously converted in pairs using out of order execution for the modulo and division instructions while the most significant decimals (MSD) are found using integer addition and subtraction. The algorithm optimizes for string lengths less than 5 using bit shifting and some other minor optimizations to find the string length faster and special inline handlers optimized for the limited range of that number of bits.

## 1.1 Content Table

1.  [Overview](#1-overview)
    1. **Content Table**
    2. [Author](#11-author)
    3. [License](#12-license)
    4. [State of the Art](#13-state-of-the-art)
2.  [Optimizations](#2-optimizations)
    1. [Memory Aligned LUT](#21-memory-aligned-lut)
    2. [Signed and Unsigned Handling](#22-signed-and-unsigned-handling)
    3. [Fastest Size and MSD Search](#23-fastest-size-and-msd-search)
3.  [Script Algorithm](#3-script-algorihm)
    1.  [Benchmarks](#31-benchmarks)
4.  [Conclusion](#4-conclusion)
    1.  [Implications](#41-implications)
    2.  [Future Research](#42-future-research)

## 1.2 Author
* [Cale McCollough](https://calemccollough.github.io) <[cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com)>

## 1.3 License

Copyright 2018 (C) [Cale McCollough](mailto:calemccollough@gmail.com) and contributors. All rights reserved (R).

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License [here](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.


## 1.4 State of the Art

The fastest way to convert from an integer to a string is using modulo 100 arithmetic and a lookup table string of ASCII bytes for numbers 00 through 99.

```C++
static const char kDigits0To99[201] = {
    "00010203040506070809"
    "10111213141516171819"
    "20212223242526272829"
    "30313233343536373839"
    "40414243444546474849"
    "50515253545556575859"
    "60616263646566676869"
    "70717273747576777879"
    "80818283848586878889"
    "90919293949596979899"
};
```

Conceptually we only deal with the unsigned case because signed is just a special case that adds a single ASCII '-' character. We first start by finding the string length using a binary search pattern with base 10 numbers.

```C++
unsigned value = 123;
if (value >= 10000) {
    if (value >= 10000000) {
        if (value >= 1000000000) {
            size = 10;
        } else if (value >= 100000000) {
            size = 9;
        } else {
            size = 8;
        }
    } else {
        if (value >= 1000000) {
            size = 7;
        }
        else if (value >= 100000) {
            size = 6;
        } else {
            size = 5;
        }
    }
} else {
    if (value >= 100) {
        if (value >= 1000) {
            size = 4;
        }
        else {
            size = 3;
        }
    } else {
        if (value >= 10)
            size = 2;
        else
            size = 1;
    }
}
```

The algorithm then follows by a loop that performs modulo 100 arithmetic and another that follows to take care of the remaining value.

```C++
enum { kSize = 16 }
buffer[kSize];
char* cursor = &s[buffer + size - 1];

while(value>=100) {
   int hundreds = value % 100;
   value /= 100;
   *(short*)(cursor - 1) = *(short*)(kDigits0To99 + 2 * hundreds); 
   c -= 2;
}
while(value > 0) {
	*cursor-- = '0' + (value % 10);
	value /= 10;
}
```

# 2 ItoS Optimizations

The proposed optimizations are divided into two classifications: faster handling of small numbers and avoiding modulo and division instructions. For small numbers every optimization matters because the there are less instructions and every additional instruction or slower equivalent adds more of a multiplier effect. For large numbers most of the fine detail optimizations don't matter because the modulo and division instructions take so long the setup time is negligible.

## 2.1 Memory Aligned LUT

x86 CPUs allow for unaligned memory access but it's slow and other CPUs, such as ARM Cortex-M0, do not allow for unaligned memory access. C++ does not guarantee word-alignment of static const strings. An easy solution is to convert the digits 00 through 99 into 16-bit types for 00, 01, .., 99. This consequentially makes the code easier to read and lets the compiler do the bit shift right/left optimization to multiply/divide by 2.

### 2.1.a Big-endian Aligned Lookup Table

```C++
static const uint16_t kDigits00To99[100] = {
    0x3030, 0x3031, 0x3032, 0x3033, 0x3034, 0x3035, 0x3036, 0x3037, 0x3038,
    0x3039, 0x3130, 0x3131, 0x3132, 0x3133, 0x3134, 0x3135, 0x3136, 0x3137,
    0x3138, 0x3139, 0x3230, 0x3231, 0x3232, 0x3233, 0x3234, 0x3235, 0x3236,
    0x3237, 0x3238, 0x3239, 0x3330, 0x3331, 0x3332, 0x3333, 0x3334, 0x3335,
    0x3336, 0x3337, 0x3338, 0x3339, 0x3430, 0x3431, 0x3432, 0x3433, 0x3434,
    0x3435, 0x3436, 0x3437, 0x3438, 0x3439, 0x3530, 0x3531, 0x3532, 0x3533,
    0x3534, 0x3535, 0x3536, 0x3537, 0x3538, 0x3539, 0x3630, 0x3631, 0x3632,
    0x3633, 0x3634, 0x3635, 0x3636, 0x3637, 0x3638, 0x3639, 0x3730, 0x3731,
    0x3732, 0x3733, 0x3734, 0x3735, 0x3736, 0x3737, 0x3738, 0x3739, 0x3830,
    0x3831, 0x3832, 0x3833, 0x3834, 0x3835, 0x3836, 0x3837, 0x3838, 0x3839,
    0x3930, 0x3931, 0x3932, 0x3933, 0x3934, 0x3935, 0x3936, 0x3937, 0x3938,
    0x3939 };
```

## 2.2 Signed and Unsigned Handling

Dealing with signed and unsigned ItoS conversions are virtually identical except for the case of negative numbers. Negative numbers are represented in 2's complement format, which only differs from uncomplemented numbers when negative. Multiplication instructions on Intel systems take at least 3 clock cycles along with loading the -1 value to multiply.  It is faster to complement negative integers by inverting the bits adding one. For instance, -1 in 2's complement is 0x11...1. Inverting the bits gives you zero and adding one gives you one.

In order to avoid paying a penalty for negative signed numbers, a costless function call (FCC) is used. An FCC is where three or less parameters are used because function calls with more than 3 parameters on x86/x64 and more than 4 parameters on ARM get passed using the hardware assisted stack. For this reason the negative handler is inlined and the greater than or equal to zero branch is placed first and the so comparison will cause a direct jump to the unsigned handler rather than a jump to the negative number handler then to the unsigned handler.

```C++
char* Print (uint64_t value, char* text, char* text_end);

/** Prints the signed integer value to the text buffer.
    @param text     The beginning of the buffer to write too.
    @param text_end The end of the buffer.
    @return         A pointer to the delimiter upon success and null upon 
                    failure. */
inline char* Print (int64_t value, char* text, char* text_end) {
    if (value >= 0) {
        return Print ((uint64_t)value, text, text_end);
    } else {
        *text++ = '-';
        return Print (~(uint64_t)value + 1, text, text_end);
    }
}
```

## 2.3 Fast Size and MSD Search

To optimize the search for the size and MSD we must calculate the min and max values of the corresponding string lengths and bit widths. Below is a table of 2^N of the ranges where the string length differs by one and where N is an integer in the range [1, 64]. For grouping purposes there is no length 0 through 1 group so groups start at length 1-2, 2-3,..., 19-20 for a total of 19 groups.

### 2.3.a ItoS Bit Ranges

| #bits |    min   |   max    |    mid   | #bits |    min   |    max   |    mid   |
|:-----:|:--------:|:--------:|:--------:|:-----:|:--------:|:--------:|:--------:|
|    1  | 0.00E+00 | 1.00E+00 | 0.00E+00 |  **17**   | **6.55E+04** | **1.31E+05** |  |
|    2  | 2.00E+00 | 3.00E+00 | 2.00E+00 |  18   | 1.31E+05 | 2.62E+05 | 1.97E+05 |
|    3  | 4.00E+00 | 7.00E+00 | 5.00E+00 |  19   | 2.62E+05 | 5.24E+05 | 3.93E+05 |
|    **4**  | **8.00E+00** | **1.50E+01** |  |  **20**   | **5.24E+05** | **1.05E+06** |  |
|    5  | 1.60E+01 | 3.10E+01 | 2.30E+01 |  21   | 1.05E+06 | 2.10E+06 | 1.57E+06 |
|    6  | 3.20E+01 | 6.30E+01 | 4.70E+01 |  22   | 2.10E+06 | 4.19E+06 | 3.15E+06 |
|    **7**  | **6.40E+01** | **1.27E+02** |  |  23   | 4.19E+06 | 8.39E+06 | 6.29E+06 |
|    8  | 1.28E+02 | 2.55E+02 | 1.91E+02 |  **24**   | **8.39E+06** | **1.68E+07** |  |
|    9  | 2.56E+02 | 5.11E+02 | 3.83E+02 |  25   | 1.68E+07 | 3.36E+07 | 2.52E+07 |
|   **10**  | **5.12E+02** | **1.02E+03** |  |  26   | 3.36E+07 | 6.71E+07 | 5.03E+07 |
|   11  | 1.02E+03 | 2.05E+03 | 1.54E+03 |  **27**   | **6.71E+07** | **1.34E+08** |  |
|   12  | 2.05E+03 | 4.10E+03 | 3.07E+03 |  28   | 1.34E+08 | 2.68E+08 | 2.01E+08 |
|   13  | 4.10E+03 | 8.19E+03 | 6.14E+03 |  29   | 2.68E+08 | 5.37E+08 | 4.03E+08 |
|   **14**  | **8.19E+03** | **1.64E+04** |  |  **30**   | **5.37E+08** | **1.07E+09** |  |
|   15  | 1.64E+04 | 3.28E+04 | 2.46E+04 |  31   | 1.07E+09 | 2.15E+09 | 1.61E+09 |
|   16  | 3.28E+04 | 6.55E+04 | 4.92E+04 |  32   | 2.15E+09 | 4.29E+09 | 3.22E+09 |

 
One very important observation is that most of the string lengths are clustered into groups of 3 or 4 and there is a very limited range of the Most Significant Decimal (MSD) in these groups. Another observation is that on the edge cases where the length changes by one decimal, the MSD of that value will always be a 1.

Benchmark comparisons to the Size LUT Technique to the Most Significant Decimal (MSD) Technique reveal that it is faster to convert a single decimal using a comparator loop but it is faster to convert two decimals using the Modulo 100 LUT. The MSD conversion can be speed up significantly by utilizing the limited range of the MSD in each bit range.

## 2.3.b Partitioning

To find the length of the printed integer it is fastest to use semi-binary partitioning that approximately binary but optimized for small numbers. It is also a lot faster to perform modulo and division using 32-bit numbers. The approach chosen was to partition the table into three quadrants: one for integers with 5 or less decimals, one for 32-bit numbers, and one for 64-bit numbers. The overhead of finding the size of a small number is large compared to the overhead of finding the size of large numbers because the modulo and division instructions take such a long time. For this reason, the order checked is from smallest to biggest.

```C++
/** 00000000000000100100100111110000 <- Example bits
    bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    33222222222211111111110000000000 <- #Bits
    10987654321098765432109876543210
    ||  |  |   |  |  |   |  |  |   |
    |1  0  0   0  0  0   0  0  0   0 <- ItoS length
    |0  9  8   7  6  5   4  3  2   1
    |----------------|-------------|
    |      Upper     |   Lower     | <- Chunk
*/
if (value >> 14) { // Upper chunk.
} else {           // Smallest group and fastest path.
}
```

### 2.3.c Fastest MSD Conversion

We can exploit the property that every group of bits with the same ItoS length is either 3 or 4 to more quickly find the most significant decimal by approximating a closer mean. Below is a table of the value one through seven shifted into bits that correspond to the string lengths 5 through 9 (because lengths 4 or less use special handlers). Zero was excluded from the MSD Offset because if no bits where asserted the length would be one less.

| Length | MSD Offset | Min Value  | Length | MSD Offset | Min Value  |
|:------:|:----------:|:----------:|:------:|:----------:|:----------:|
|   3    |     1      |        128 |   6    |     5      |     655360 |
|   3    |     2      |        256 |   6    |     6      |     786432 |
|   3    |     3      |        384 |   6    |     7      |     917504 |
|   3    |     4      |        512 |   6    |     8      |    1048576 |
|   3    |     5      |        640 |   7    |     1      |    1048576 |
|   3    |     6      |        768 |   7    |     2      |    2097152 |
|   3    |     7      |        896 |   7    |     3      |    3145728 |
|   3    |     8      |       1024 |   7    |     4      |    4194304 |
|   4    |     1      |       1024 |   7    |     5      |    5242880 |
|   4    |     2      |       2048 |   7    |     6      |    6291456 |
|   4    |     3      |       3072 |   7    |     7      |    7340032 |
|   4    |     4      |       4096 |   7    |     8      |    8388608 |
|   4    |     5      |       5120 |   8    |     1      |   16777216 |
|   4    |     6      |       6144 |   8    |     2      |   33554432 |
|   4    |     7      |       7168 |   8    |     3      |   50331648 |
|   4    |     8      |       8192 |   8    |     4      |   67108864 |
|   5    |     1      |      16384 |   8    |     5      |   83886080 |
|   5    |     2      |      32768 |   8    |     6      |  100663296 |
|   5    |     3      |      49152 |   8    |     7      |  117440512 |
|   5    |     4      |      65536 |   8    |     8      |  134217728 |
|   5    |     5      |      81920 |   9    |     1      |  134217728 |
|   5    |     6      |      98304 |   9    |     2      |  268435456 |
|   5    |     7      |     114688 |   9    |     3      |  402653184 |
|   5    |     8      |     131072 |   9    |     4      |  536870912 |
|   6    |     1      |     131072 |   9    |     5      |  671088640 |
|   6    |     2      |     262144 |   9    |     6      |  805306368 |
|   6    |     3      |     393216 |   9    |     7      |  939524096 |
|   6    |     4      |     524288 |   9    |     8      | 1073741824 |

As you can see from the table, there is a pattern that emerges where the first MSD is very close in value to the one plus the integer value we bit shifted. We will use this value to create our comparator value by multiplying the offset by the 3 most significant bits in that string length range bit shifted into the least significant bits. Multiplication will take about 3 clock cycles on an Intel CPU so it's faster than looping through a single additional MSD compare cycle.

#### Case 1: MSD is Known to be 1

Each set of same length integer string bit groups has an edge case where the MSD will always be '1'.

#### Case 2: value >= 100 && value < 1000

When the value is between [100, 1000) it is fastest to convert the MSD first and use the remainder to look up the digits without using modulo.

#### Case 3: value < 100

For cases where value is < 10 it is fastest to add the value to ASCII '0' to convert the final digit. For cases where the final value is < 100 it is fastest to lookup the converted digit pairs.

#### PrintZeros Condition

After removing the MSD if the second most MSD is 0, there is a edge case to deal with. 1/10 of numbers will have a 0 after them along with 1/10 the following digit being 0 and so on, summing up to about a 1.11% chance of occurrence of more than one '0' in a row. It is fastest to deal with this edge case with a special PrintZeros Handler goto label that searches for the length and prints ASCII '0' a given number of times without loading the power of ten. (@see PrintZeros label in the Script Algorithm)

#### String Length Examples

For each example below, each row is an iteration through the algorithm where two LSD and two MSD are converted simultaneously. Only lengths 5 through 9 are handled because lengths 1 through 4 use special handlers.

##### Length 9

Iterations: 2

```
+-----------------------------------+
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
+---+---+---+---+---+---+---+---+---+
|   |   | 3 | 4 | 5 | 6 | 7 |   |   |
+---+---+---+---+---+---+---+---+---+
|   |   |   |   | 5 |   |   |   |   |
+-----------------------------------+
```

##### Length 8

Iterations: 2

```
+-------------------------------+
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
+---|---|---|---|---|---|---|---+
|   |   | 3 | 4 | 5 | 6 |   |   |
+-------------------------------+
```

##### Length 7

Iterations: 1

```
+---------------------------+
| 1 | 2 | 3 | 4 | 5 | 6 | 7 |
+---|---|---|---|---|---|---+
|   |   | 3 | 4 | 5 |   |   |
+---------------------------+
```

##### Length 6

Iterations: 1

```
+-----------------------+
| 1 | 2 | 3 | 4 | 5 | 6 |
+---|---|---|---|---|---+
|   |   | 3 | 4 |   |   |
+-----------------------+
```

##### Length 5

Iterations: 1

```
+-------------------+
| 1 | 2 | 3 | 4 | 5 |
+---|---|---|---|---+
|   |   | 3 |   |   |
+-------------------+
```

---

# 3 Script ItoS Algorithm

Below is the Script ItoS Algorithm with the debug information included so you can watch the algorithm at work. To disable debug information, set either MAJOR_SEAM or MINOR_SEAM to some integer greater than 1.

```C++
/** Kabuki Toolkit
    @version 0.x
    @file    ~/source/crabs/print_itos.cc
    @author  Cale McCollough <cale.mccollough@gmail.com>
    @license Copyright (C) 2017-2018 Cale McCollough <calemccollough@gmail.com>;
             All right reserved (R). Licensed under the Apache License, Version 
             2.0 (the "License"); you may not use this file except in 
             compliance with the License. You may obtain a copy of the License 
             [here](http://www.apache.org/licenses/LICENSE-2.0). Unless 
             required by applicable law or agreed to in writing, software 
             distributed under the License is distributed on an "AS IS" BASIS, 
             WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or 
             implied. See the License for the specific language governing 
             permissions and limitations under the License.
*/

#include <stdafx.h>
#include "print_itos.h"

#define MAJOR_SEAM 1
#define MINOR_SEAM 1

#if MAJOR_SEAM >= 1 && MINOR_SEAM >=1

inline void PrintBinary (uint32_t value) {
    enum { kSize = sizeof (uint32_t) * 8 };

    for (int i = kSize; i > 0; --i) {
        char c = (char)('0' + (value >> (kSize - 1)));
        putchar (c);
        value = value << 1;
    }
}

inline void PrintBinaryTable (uint32_t value) {
    enum { kSize = sizeof (uint32_t) * 8 };

    printf ("\n    ");
    for (int i = kSize; i > 0; --i) {
        char c = (char)('0' + (value >> (kSize - 1)));
        putchar (c);
        value = value << 1;
    }
    printf ("\n    bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
            "\n    33222222222211111111110000000000"
            "\n    10987654321098765432109876543210"
            "\n    ||  |  |   |  |  |   |  |  |   |"
            "\n    |1  0  0   0  0  0   0  0  0   0"
            "\n    |0  9  8   7  6  5   4  3  2   1");
}

inline uint32_t Msd (uint32_t value) {

    static const uint32_t k10ToThe[]{
        1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000,
        1000000000 };
    uint32_t size;
    char c = '?';
    if (value >= k10ToThe[4]) {
        if (value >= k10ToThe[5]) {
            if (value >= k10ToThe[9]) {
                size = 10;
            }
            else if (value >= k10ToThe[8]) {
                size = 9;
            }
            else {
                size = 8;
            }
        }
        else {
            if (value >= k10ToThe[6]) {
                size = 7;
            }
            else if (value >= k10ToThe[5]) {
                size = 6;
            }
            else {
                size = 5;
            }
        }
    }
    else {
        if (value >= k10ToThe[2]) {
            if (value >= k10ToThe[3]) {
                size = 4;
            }
            else {
                size = 3;
            }
        }
        else {
            if (value >= k10ToThe[1]) {
                size = 2;
            }
            else {
                size = 1;
            }
        }
    }
    value /= k10ToThe[size - 2];
    if (value >= 10) {
        return value / 10;
    }
    return value;/*
    printf ("\n\n    value:%u\n    k10ToThe[size - 1] = %u"
            "\n    value %% k10ToThe[size - 1] = %u"
            "\n    value -= value %% k10ToThe[size - 1] = %u\n\n",
            value, k10ToThe[size - 1],
            value % k10ToThe[size - 1],
            value -= value % k10ToThe[size - 1]);
    value -= value % k10ToThe[size - 1];
    printf ("\n    value / k10ToThe[size - 1] = ", value / k10ToThe[size - 1]);
    return value / k10ToThe[size - 1];*/
}

#if MAJOR_SEAM == 1 && MINOR_SEAM == 1
#define PRINTF(format, ...) printf(format, __VA_ARGS__);
#define PUTCHAR(c) putchar(c);
#define PRINT_PRINTED(value, begin, end)\
    sprintf_s (buffer, 24, "%u", value); *(end + 1) = 0;\
    printf ("\n    Printed \"%s\" leaving value:\"%s\":%u",\
            begin, buffer, (uint)strlen (buffer));
#define PRINT_BINARY(value) PrintBinary (value);
#define PRINT_BINARY_TABLE(value) PrintBinaryTable (value);
#else
#define PRINTF(x, ...)
#define PUTCHAR(c)
#define PRINT_PRINTED(value, begin, end)
#define PRINT_BINARY(value)
#define PRINT_BINARY_TABLE(value)
#endif
 
namespace _ {

char* Print (uint32_t value, char* text, char* text_end) {

    // Lookup table for powers of 10.
    static const uint32_t k10ToThe[]{
        1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000,
        1000000000 };

    /** Lookup table of ASCII char pairs for 00, 01, ..., 99.
        To convert this algorithm to big-endian, flip the digit pair bytes. */
    static const uint16_t kDigits00To99[100] = {
        0x3030, 0x3130, 0x3230, 0x3330, 0x3430, 0x3530, 0x3630, 0x3730, 0x3830,
        0x3930, 0x3031, 0x3131, 0x3231, 0x3331, 0x3431, 0x3531, 0x3631, 0x3731,
        0x3831, 0x3931, 0x3032, 0x3132, 0x3232, 0x3332, 0x3432, 0x3532, 0x3632,
        0x3732, 0x3832, 0x3932, 0x3033, 0x3133, 0x3233, 0x3333, 0x3433, 0x3533,
        0x3633, 0x3733, 0x3833, 0x3933, 0x3034, 0x3134, 0x3234, 0x3334, 0x3434,
        0x3534, 0x3634, 0x3734, 0x3834, 0x3934, 0x3035, 0x3135, 0x3235, 0x3335,
        0x3435, 0x3535, 0x3635, 0x3735, 0x3835, 0x3935, 0x3036, 0x3136, 0x3236,
        0x3336, 0x3436, 0x3536, 0x3636, 0x3736, 0x3836, 0x3936, 0x3037, 0x3137,
        0x3237, 0x3337, 0x3437, 0x3537, 0x3637, 0x3737, 0x3837, 0x3937, 0x3038,
        0x3138, 0x3238, 0x3338, 0x3438, 0x3538, 0x3638, 0x3738, 0x3838, 0x3938,
        0x3039, 0x3139, 0x3239, 0x3339, 0x3439, 0x3539, 0x3639, 0x3739, 0x3839,
        0x3939, };

    static const char kMsbShift[] = {
        4,
        7,
        10,
        14,
        17,
        20,
        24,
        27,
        30,
    };

    if (!text) {
        return nullptr;
    }
    if (text >= text_end) {
        return nullptr;
    }

    const uint32_t* power_of_ten;
    uint16_t      * text16;
    char            index;      //< Temp multi-purpose variable.
    uint16_t        digits;     //< 
    uint32_t        comparator,
                    offset;

    #if MAJOR_SEAM == 1 && MINOR_SEAM == 1
    // Write a bunches of xxxxxx to the buffer for debug purposes.
    for (int i = 0; i <= 21; ++i) {
        *(text + i) = 'x';
    }
    *(text + 21) = 0;
    char* begin = text;
    char buffer[256];
    #endif

    if (value >> 14) { // Upper chunk.
        if (value >> 30) {
            PRINTF ("\n    Range [1073741824, 4294967295] length: 10")
            PRINT_BINARY_TABLE (value)
            if (text + 10 >= text_end) {
                return nullptr;
            }
            text_end = text + 9;
            text16 = reinterpret_cast<uint16_t*> (text_end - 1);
            power_of_ten = &k10ToThe[10];
            comparator = *power_of_ten--;
            offset     = *power_of_ten--;
            index = 1 +  (char)(value >> 30);
            comparator = index * offset;
            index += '0';
        }
        else if (value >> 27) {
            PRINTF ("\n    Range [134217728, 1073741823] ")
            power_of_ten = &k10ToThe[9];
            comparator = *power_of_ten--;
            offset     = *power_of_ten--;
            if (value >= comparator) {
                PRINTF ("length:10")
                PRINT_BINARY_TABLE (value)
                if (text + 10 >= text_end) {
                    return nullptr;
                }
                text_end = text + 9;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                *text++ = '1';
                *text++ = '0';
                value -= comparator;
                PRINT_PRINTED (value, begin, text_end)
                offset = *power_of_ten--;
                if (value < offset) goto PrintZeros;
                index = 3 +  (char)(value >> 24);
                comparator = index * offset;
                index += '0';
            }
            else {
                PRINTF ("length:9")
                PRINT_BINARY_TABLE (value)
                if (text + 9 >= text_end) {
                    return nullptr;
                }
                text_end = text + 8;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                index = 1 +  (char)(value >> 27);
                comparator = index * offset;
                index += '0';
            }
        } 
        else if (value >> 24) {
            PRINTF ("\n    Range [16777216, 134217727] ")
            power_of_ten = &k10ToThe[8];
            comparator = *power_of_ten--;
            offset     = *power_of_ten--;
            if (value >= comparator) {
                PRINTF ("length:9")
                PRINT_BINARY_TABLE (value)
                if (text + 9 >= text_end) {
                    return nullptr;
                }
                text_end = text + 8;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                *text++ = '1';
                value -= comparator;
                PRINT_PRINTED (value, begin, text_end)
                if (value < offset) goto PrintZeros;
                comparator = offset << 1; //< comparator = 200000000
                index = '2';
            }
            else {
                PRINTF ("length:8")
                PRINT_BINARY_TABLE (value)
                if (text + 8 >= text_end) {
                    return nullptr;
                }
                text_end = text + 7;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                index = 1 +  (char)(value >> 24);
                comparator = index * offset;
                index += '0';
            }
        }
        else if (value >> 20) {
            PRINTF ("\n    Range [1048576, 16777215] ")
            power_of_ten = &k10ToThe[7];
            comparator = *power_of_ten--;
            offset     = *power_of_ten--;
            if (value >= comparator) {
                PRINTF ("length:8")
                PRINT_BINARY_TABLE (value)
                if (text + 8 >= text_end) {
                    return nullptr;
                }
                text_end = text + 7;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                *text++ = '1';
                PRINT_PRINTED (value, begin, text_end)
                value -= comparator;
                if (value < offset) goto PrintZeros;
                comparator = offset + (offset << 1); //< comparator = 3000000
                index = '3';
            }
            else {
                PRINTF ("length:7")
                PRINT_BINARY_TABLE (value)
                if (text + 7 >= text_end) {
                    return nullptr;
                }
                text_end = text + 6;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                index = 1 +  (char)(value >> 21);
                comparator = index * offset;
                index += '0';
            }
        }
        else if (value >> 17) {
            PRINTF ("\n    Range [131072, 1048575] ")
            power_of_ten = &k10ToThe[6];
            comparator = *power_of_ten--;
            offset     = *power_of_ten--;
            if (value >= comparator) {
                PRINTF ("length:7")
                PRINT_BINARY_TABLE (value)
                if (text + 7 >= text_end) {
                    return nullptr;
                }
                text_end = text + 6;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                *text++ = '1';
                PRINT_PRINTED (value, begin, text_end)
                value -= comparator;
                goto PrintZeros;
            }
            else {
                PRINTF ("length:6")
                PRINT_BINARY_TABLE (value)
                if (text + 6 >= text_end) {
                    return nullptr;
                }
                text_end = text + 5;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                index = 1 +  (char)(value >> 17);
                comparator = index * offset;
                index += '0';
            }
        }
        else { // if (!(value >> 17)) {
            PRINTF ("\n    Range [16384, 131071] ")
            power_of_ten = &k10ToThe[5];
            comparator = *power_of_ten--;
            offset     = *power_of_ten--;
            if (value >= comparator) {
                PRINTF ("length:6")
                PRINT_BINARY_TABLE (value)
                if (text + 6 >= text_end) {
                    return nullptr;
                }
                text_end = text + 5;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                *text++ = '1';
                value -= comparator;
                if (value < offset) goto PrintZeros;
                comparator = offset << 1; //< comparator = 200000
                index = '2';
            }
            else {
                PRINTF ("length:5")
                if (text + 4 >= text_end) {
                    return nullptr;
                }
                text_end = text + 4;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                index = 1 +  (char)(value >> 17);
                comparator = index * offset;
                index += '0';
            }
        }
        // Convert LSD and MSD simultaneously using out of order instructions.
        PRINTF ("\n    comparator:%u offset:%u", comparator, offset)
        while (value >= 1000) {
            PRINTF ("\n\n    Converting first MSD of value:%u", value)
            PRINT_BINARY_TABLE (value)
            digits = value % 100;
            PRINTF ("\n    A.) index:%c comparator:%u offset:%u", index, 
                    comparator, offset)
            while (comparator < value) {
                comparator += offset;
                if (comparator < offset) {
                    PRINTF ("\n    Unsigned wrap around.")
                    comparator -= offset;
                    break;
                }
                ++index;
                PRINTF ("\n    index:%c comparator:%u", index, comparator)
            }
            while (comparator > value) {
                comparator -= offset;
                --index;
                PRINTF ("\n    index:%c comparator:%u", index, comparator)
            }
            *text++ = index;
            value -= comparator;
            PRINT_PRINTED (value, begin, text_end)
            // @todo Tweak the following parameter order to boost performance.
            value /= 100;
            power_of_ten -= 2;
            offset = *power_of_ten--;
            *text16-- = kDigits00To99[digits];
            PRINT_PRINTED (value, begin, text_end)
            PRINTF ("\n    new offset:%u", offset)
            if (value < offset) {
                PRINTF ("\n    A.) Found:0")
                *text++ = '0';
                offset = *power_of_ten--;
                PRINT_PRINTED (value, begin, text_end)
                if (value < offset) {
                    PrintZeros:
                    PRINTF ("\n    PrintZeros value:%u\n    Zeros:", value)
                    if (value == 0) {
                        index = (char)(reinterpret_cast<char*> (text16 + 1) - text);
                        PRINTF ("\n   Printing %u zeros", (uint)index)
                        while (index-- > 0) {
                            *text++ = '0';
                        }
                        return text_end + 1;
                    }
                    do {
                        PUTCHAR ('0')
                        *text++ = '0';
                        PRINT_PRINTED (value, begin, text_end)
                        offset = *power_of_ten--;
                    } while (value < offset);
                    while (value >= 1000) {
                        index = value % 100;
                        *text16-- = kDigits00To99[index];
                        value /= 100;
                    }
                    if (value >= 100) {
                        index = (char)(value >> 8);
                        offset = 100;
                        comparator = index * offset;
                        while (comparator < value) {
                            comparator += offset;
                            ++index;
                        }
                        while (comparator > value) {
                            comparator -= offset;
                            --index;
                        }
                        *text = index + '0';
                        value -= comparator;
                        *text16 = kDigits00To99[value];
                        PRINT_PRINTED (0, begin, text_end)
                        return text_end + 1;
                    }
                    if (value >= 10) {
                        *text16 = kDigits00To99[value];
                        PRINT_PRINTED (0, begin, text_end)
                        return text_end + 1;
                    }
                    text = reinterpret_cast<char*> (text16) + 1;
                    *text = '0' + (char)value;
                    PRINT_PRINTED (0, begin, text_end)
                    return text_end + 1;
                }
            }
            else {
                if (value < 1000) break;
                index = (char)(reinterpret_cast<char*>(text_end) - text) - 1;
                PRINTF ("\n\n    Converting second MSD of value:%u length:%u", value,
                        (uint)index)
                PRINT_BINARY_TABLE (value)
                index =  kMsbShift[index - 2];
                PRINTF ("\n    Shifting value >> %u bits to equal %u", (uint)index,
                        (uint)(value >> index))
                index = 1 + (value >> index);
                comparator = offset * index;
                index += '0';
                PRINTF ("\n    B.) index:%c comparator:%u offset:%u", index, 
                        comparator, offset)
                while (comparator < value) {
                    comparator += offset;
                    if (comparator < offset) {
                        PRINTF ("\n    Unsigned wrap around.")
                        comparator -= offset;
                        break;
                    }
                    ++index;
                    PRINTF ("\n    index:%c comparator:%u", index, comparator)
                }
                while (comparator > value) {
                    comparator -= offset;
                    --index;
                    PRINTF ("\n    index:%c comparator:%u", index, comparator)
                }
                value  -= comparator;
                *text++ = index;
                offset  = *power_of_ten--;
                PRINTF ("\n    offset:%u digits:%u", offset, (uint)digits)
                PRINT_PRINTED (value, begin, text_end)
                if (value < offset) goto PrintZeros;
            }
            EndOfLoop:
            index = (char)(reinterpret_cast<char*>(text_end) - text) - 1;
            PRINTF ("\n\n    Setting up next MSD conversion value:%u length:%u",
                    value, (uint)index)
            PRINT_BINARY_TABLE (value)
            index =  kMsbShift[index - 2];
            PRINTF ("\n    Shifting value >> %u bits to equal %u", (uint)index,
                    (uint)(value >> index))
            index = 1 +  (value >> index);
            comparator = offset * index;
            index += '0';
            if (value < 1000) break;
        }
        index = (char)(reinterpret_cast<char*>(text16 + 1) - text);
        PRINTF ("\n    %u middle digits left with value:%u", 
                (uint32_t)index, value)
        if (index == 4) {
            index = value % 100;
            *text16-- = kDigits00To99[index];
            *text16 = kDigits00To99[value / 100];
            return text_end + 1;
        }
        else if (index == 3) {
            index = 1 + (char)(value >> 7);
            PRINTF ("\n    Shifting value >> 7 bits to equal %u", (uint)(value >> 7) - 1)
            offset = 100;
            comparator = index * offset;
            while (comparator < value) {
                comparator += offset;
                if (comparator < offset) {
                    comparator -= offset;
                    break;
                }
                ++index;
                PRINTF ("\n    comparator:%u", comparator)
            }
            while (comparator > value) {
                comparator -= offset;
                --index;
                PRINTF ("\n    comparator:%u", comparator)
            }
            *text++ = index + '0';
            value -= comparator;
            *text16 = kDigits00To99[value];
            PRINT_PRINTED (value, begin, text_end)
            return text_end + 1;
        }
        else if (index == 2) {
            *text16 = kDigits00To99[value];
            PRINT_PRINTED (value, begin, text_end)
            return text_end + 1;
        }
        else if (index == 1) {
            *text = '0' + (char)value;
            PRINT_PRINTED (value, begin, text_end)
            return text_end + 1;
        }
        return text_end + 1;
    }
    else {
        if (value >> 10) {
            PRINTF ("\n    Range:[1024, 16383] ")
            power_of_ten = &k10ToThe[4];
            comparator = *power_of_ten--;
            offset     = *power_of_ten--;
            if (value >= comparator) {
                PRINTF ("length:5")
                PRINT_BINARY_TABLE (value)
                if (text + 5 >= text_end) {
                    return nullptr;
                }
                text_end = text + 4;
                *text++ = '1';
                value -= comparator;
                PRINT_PRINTED (value, begin, text_end)
                if (value < offset) {
                    PRINTF ("\n    E.) Found:0")
                    *text++ = '0';
                    if (value < 10) {
                        *text = '0';
                        *(text + 1) = '0';
                        *(text + 2) = '0' + value;
                        PRINT_PRINTED (value, begin, text_end)
                        return text_end + 3;
                    }
                    text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                    *text16 = kDigits00To99[value];
                    PRINT_PRINTED (value, begin, text_end)
                    return text_end + 1;
                }
                index = '3';
                comparator = offset + (offset << 1);
                PRINTF ("\n    comparator:%u offset:%u", comparator, offset)
            }
            else {
                PRINTF ("length:4")
                PRINT_BINARY_TABLE (value)
                if (text + 4 >= text_end) {
                    return nullptr;
                }
                text_end = text + 3;
                index = 1 +  (char)(value >> 10);
                comparator = index * offset;
                index += '0';
                PRINTF ("\n    comparator:%u offset:%u index:%c", comparator, offset, index)
            }
            digits = value % 100;
            PRINTF ("\n    c.) index:%c comparator:%u offset:%u", index, 
                    comparator, offset)
            while (comparator < value) {
                comparator += offset;
                ++index;
                PRINTF ("\n    index:%c comparator:%u", index, comparator)
            }
            while (comparator > value) {
                comparator -= offset;
                --index;
                PRINTF ("\n    index:%c comparator:%u", index, comparator)
            }
            *text++ = index;
            value -= comparator;
            PRINT_PRINTED (value, begin, text_end)
            offset = 100;
            text16 = reinterpret_cast<uint16_t*> (text_end - 1);
            if (value < offset) {
                PRINTF ("\n    C.) Found:0")
                *text++ = '0';
                *text16 = kDigits00To99[value];
                PRINT_PRINTED (value, begin, text_end)
                return text_end + 1;
            }
            index = (char)(value >> 7);
            comparator = index * offset;
            index += '0';
            PRINTF ("\n    D.) index:%c comparator:%u offset:%u", index, 
                    comparator, offset)
            while (comparator < value) {
                comparator += offset;
                ++index;
                PRINTF ("\n    index:%c comparator:%u", index, comparator)
            }
            while (comparator > value) {
                comparator -= offset;
                --index;
                PRINTF ("\n    index:%c comparator:%u", index, comparator)
            }
            *text++ = index;
            value -= comparator;
            PRINT_PRINTED (value, begin, text_end)
            #if MEMORY_ALIGNMENT_REQUIRED
            if (text && 0x1) {
                digits = kDigits00To99[index];
                *(text + 2) = (char)digits;
                *(text + 3) = (char)(digits >> 8);
                return text_end + 1;
            }
            #endif
            digits = kDigits00To99[value];
            *text16 = digits;
            PRINT_PRINTED (digits, begin, text_end)
            return text_end + 1;
        }
        else if (value >> 7) {
            PRINTF ("\n    Range [128, 1023] ")
            comparator = k10ToThe[3];
            if (value >= comparator) {
                PRINTF ("length:4")
                PRINT_BINARY_TABLE (value)
                if (text + 4 >= text_end) {
                    return nullptr;
                }
                *text = '1';
                *(text + 1) = '0';
                PRINT_PRINTED (value, begin, text_end)
                value -= comparator;
                text16 = reinterpret_cast<uint16_t*> (text + 2);
                *text16 = kDigits00To99[value];
                PRINT_PRINTED (value, begin, text_end)
                return text + 4;
            }
            else {
                PRINTF ("length:3")
                PRINT_BINARY_TABLE (value)
                if (text + 3 >= text_end) {
                    return nullptr;
                }
                index = value >> 7;
                offset = 100;
                comparator = index * offset;
                while (comparator < value) {
                    comparator += offset;
                    ++index;
                }
                while (comparator > value) {
                    comparator -= offset;
                    --index;
                }
                value -= comparator;
                *text = '0' + index;
                digits = kDigits00To99[value];
                #if MEMORY_ALIGNMENT_REQUIRED
                *(text + 1) = (char)digits;
                *(text + 2) = (char)(digits >> 8);
                PRINT_PRINTED (value, begin, text_end)
                #else
                *reinterpret_cast<uint16_t*> (text + 1) = digits;
                #endif
                PRINT_PRINTED (value, begin, text_end)
                return text + 3;
            }
        }
        else if (value >> 4) {
            PRINTF ("\n    Range [16, 127] ")
            if (value >= 100) {
                PRINTF ("Length 3")
                PRINT_BINARY_TABLE (value)
                if (text + 3 >= text_end) {
                    return nullptr;
                }
                *text = '1';
                digits = kDigits00To99[value - 100];
                #if MEMORY_ALIGNMENT_REQUIRED
                *(text + 1) = (char)digits;
                *(text + 2) = (char)(digits >> 8);
                #else
                *reinterpret_cast<uint16_t*> (text + 1) = digits;
                #endif
                PRINT_PRINTED (value, begin, text_end)
                return text + 3;
            }
            else {
                PRINTF ("Length 2 |")
                if (text + 2 >= text_end) {
                    return nullptr;
                }
                digits = kDigits00To99[value];
                #if MEMORY_ALIGNMENT_REQUIRED
                *(text + 1) = (char)digits;
                *(text + 2) = (char)(digits >> 8);
                #else
                *reinterpret_cast<uint16_t*> (text) = digits;
                #endif
                PRINT_PRINTED (value, begin, text_end)
                return text + 2;
            }
        }
        else { //if (!(value >> 4)) {
            PRINTF ("\n    Range [0, 15] ")
            if (value >= 10) {
                PRINTF ("Length 2")
                PRINT_BINARY_TABLE (value)
                if (text + 2 >= text_end) {
                    return nullptr;
                }
                text_end  = text;
                *text       = '1';
                *(text + 1) = '0' + (char)(value - 10);
                return text + 2;
            }
            PRINTF ("Length 1")
            PRINT_BINARY_TABLE (value)
            if (text + 1 >= text_end) {
                return nullptr;
            }
            *text = '0' + (char)value;
            PRINT_PRINTED (value, begin, text_end)
            return text + 1;
        }
    }
    return nullptr;
}

}       //< namespace _
#undef  PRINTF
#undef  PRINT_PRINTED
#endif  //< MAJOR_SEAM >= 1 && MINOR_SEAM >= 1
```

---

# 4.1 Benchmarks

This is out of date... I'm about to benchmark the new AND tested simultaneous LSD/MSD algorithm!

The benchmarks consist of a time delta for each number of bits 1-64 and three sets of data. The first is a mix of writing to aligned memory and unaligned memory, followed by the same tests for each bit for both aligned and unaligned memory.

![Script vs Size LUT Benchmarks](https://github.com/kabuki-starship/kabuki-toolkit/wiki/itos_benchmark.png)

For detailed benchmark values, please visit [https://goo.gl/xaj2si](https://goo.gl/xaj2si). For the benchmark code, please visit [https://goo.gl/DBAooi](https://goo.gl/DBAooi).

---

# 4 Conclusion

This is out of date... I'm about to benchmark the new AND tested simultaneous LSD/MSD algorithm!

The Script ItoS Algorithm is a lot faster than the Size LUT, on average about 50% faster with up to to 340%+ faster for small numbers and down to about 10% faster for large numbers on average. One the small numbers, every CPU instruction counts so all described optimizations stack up to a very large performance increase that because negligible after a a modulo instructions, but the LUD MSD First Technique has proven that it is faster due to the limited range needing to be searched.

The overall size of Script ItoS Algorithm is very large, making it not suitable for some embedded purposes. For embedded systems ROM size is often more important and the modulo 10 technique may be preferred. For most computers the Script ItoS Algorithm is a superior algorithm to the Size LUT in both terms of performance and portability. The only task the needs to happen to port from little endian to big endian is to flip the chars around in the LUT. Additionally the algorithm intrinsically supports safe memory writing by repurposing the end of buffer pointer.

## 4.1 Implications

While ItoS isn't a primary CPU task for most client-side apps it is a major CPU burden for many servers and it is very common to convert large JSON dictionaries and XML objects to text for serialization. Anyone who has had to sit there while a large JSON or XML object is being transceived knows how much time this can take, along with the fact that most of the numbers converted will be smaller. This savings for web servers and data centers could possibly be in millions of dollars in reduced power and the battery time saved on embedded systems can be significant. The Script ItoS Algorithm has applications in the following fields:

* JSON/XML/OSC/Data serialization.
* Compilers.
* Database software.
* Web browsers.
* Internet protocols and routers.
* High-performance real-time systems.
* Battery powered systems.
* General purpose computing.

## 4.2 Future Research

The Script ItoS Algorithm was invented for Searle's Chinese Room, Interprocess, and Telemetry (SCRIPT) Protocol (Script), a software-defined networking protocol and Interprocess LISP programming language. You may find the SCRIPT Specification online at [https://github.com/kabuki-starship/script/wiki/SCRIPT-Specification-RFC](https://github.com/kabuki-starship/script/wiki/SCRIPT-Specification-RFC). Script is part of Kabuki Toolkit (KT), a modern cross-platform software and firmware toolkit with Embedded-C++1x Kabuki VM for making intelligent connected technologies with Script. KT may be found online at [https://github.com/kabuki-starship/kabuki-toolkit](https://github.com/kabuki-starship/kabuki-toolkit).

Future research will be applying the Script ItoS Algorithm to the GrisuX algorithms to speed up the conversion of floating-point numbers to strings.
