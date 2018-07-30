# 1 Overview

This document outlines a method to increase the performance of integer-to-string (ItoS) conversion using three methods. Small numbers are optimized by speeding up conversion of signed to unsigned values and faster search for the converted string length and MSD using bit shifting. Large numbers are optimized by dividing large numbers into groups of 4 or less and performing modulo 100 and modulo 10000 arithmetic manually. Optimization performs best when the number of digits is a multiple of 8. As a consequence division by 100 may be performed in parallel on superscalar CPUs. The algorithm presented is in 32-bit precision using modulo 100 logic but the same algorithm applies to 64-bit integers and also to modulo 10 logic by performing manual modulo 10 on the two-digit values using the same technique described.

Traditionally algorithms to convert integers to the text have been called itoa algorithms, which is an acronym for Integer-to-ASCII. Itoa, however, is not an adequate definition for this class of algorithms because the algorithm works identically for Unicode. Integer-to-String is the correct terminology.

## 1.1 Content Table

1.  [Overview](#1-overview)
    1. **Content Table**
    2. [Author](#11-author)
    3. [License](#12-license)
    4. [State of the Art](#13-state-of-the-art)
2.  [Optimizations](#2-optimizations)
    1. [Memory Aligned LUT](#21-memory-aligned-lut)
    2. [Signed and Unsigned Handling](#22-signed-and-unsigned-handling)
    3. [MSD Conversion](#23-msd-conversion)
3.  [Script ItoS Algorithm](#3-script-itos-algorihm)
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
enum { kSize = 16 };
buffer[kSize];
char* cursor = buffer + size - 1;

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

The proposed optimizations are divided into two classifications: faster handling of small numbers and avoiding modulo and division instructions. For small numbers, every optimization matters because the there are fewer instructions and every additional instruction or slower equivalent adds more of a multiplier effect. For large numbers, most of the fine detail optimizations don't matter because the modulo and division instructions take so long the setup time is negligible.

## 2.1 Memory Aligned LUT

x86 CPUs allow for unaligned memory access but it's slow for older CPUs and other CPUs, such as ARM Cortex-M0, do not allow for unaligned memory access. C++ does not guarantee word-alignment of static const strings. An easy solution is to convert the digits 00 through 99 into 16-bit types for 00, 01, .., 99. This consequentially makes the code easier to read and lets the compiler do the bit shift right/left optimization to multiply/divide by 2.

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

In order to avoid paying a penalty for negative signed numbers, a costless function call (FCC) is used. An FCC is where three or fewer parameters are used because function calls with more than 3 parameters on x86/x64 and more than 4 parameters on ARM get passed using the hardware-assisted stack. For this reason, the negative handler is inlined and the greater than or equal to zero branches is placed first and the so comparison will cause a direct jump to the unsigned handler rather than a jump to the negative number handler than to the unsigned handler.

```C++
char* Print (uint32_t value, char* text, char* text_end);

/** Prints the signed integer value to the given buffer.
@return A pointer to the delimiter upon success and null upon failure.
@param begin The beginning of the buffer to write too.
@param end   The end of the buffer.*/
inline char* Print (char* begin, char* end, int32_t value) {
    if (value >= 0)
        return Print (begin, end, (uint32_t)value);
    *begin++ = '-';
    return Print (begin, end, ~(uint32_t)value + 1,);
}
```

## 2.3 Fast Size Search

To optimize the search for the size we must calculate the min and max values of the corresponding string lengths and bit widths. Below is a table of 2^N of the ranges where the string length differs by one and where N is an integer in the range [1, 32]. For grouping purposes, there is no length 0 through 1 group so groups start at length 1-2, 2-3,..., 9-10 for a total of 10 groups.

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

One very important observation is that most of the string lengths are clustered into groups of 3 or 4. Another observation is that on the edge cases where the length changes by one decimal, the MSD of that value will always be a 1. We can use this property to more quickly convert the MSD when you are searching for the converted number string length.

## 2.3.b Partitioning

In order to convert the integer, you need to search for the length. Numbers length 1 and 2 may quickly be converted without any division. For these numbers, the overhead of the function call is a much higher ratio so it really speeds up the algorithm to have those lengths be the fastest paths. For large numbers with lots of division instructions, it doesn't matter if there is an extra nested if statement so the largest numbers need to be the highest nested level. For these reasons sizes where searched for in groups of 3 digits in the root, 3 digits in the first nested if level, and 2 digits in the next level for lengths 7 and 8 and two more digits in the last nested level (@note this will change to groups of 3, 3 and 4.

### 2.3.c MSD Conversion

There are two fast MSD conversion techniques used in the Script ItoS Algorithm. The first MSD conversion occurs when the MSD of the bit ranges from Section 2.3.a is a 1. This process is further optimized by choosing the path with the smallest range as the nested if statement.

The second conversion optimization is to convert the values in pairs of 4 or less and to use 16-bit division, multiplication, and subtraction rather than slot 32-bit modulo and division. Conversion of groups of 4 digits starts by dividing the four decimal pair by 100 to calculate the two MSD. This value is then multiplied by 100 and subtracted from the original value to make the 2 least significant digits. To split the number into groups of four the same manual modulo math is used by dividing the number by 10,000 then performing the manual modulo 100 on both groups.

Dividing into pairs of four allows for about 1/3 of the division instructions to be skipped. The algorithm works fastest for numbers with 8 digits and works flawlessly with any number of bits. For strings length 5 this is an edge case where the same number of division instructions are used in as are used in the Mod100 Algorithm.

```C++
uint32_t value = 12345678
         scalar = 10000;
uint16_t digits1and2,
         digits3and4,
         digits5and6;
         digits7and8;

digits5and6 = (uint16_t)(value / scalar);
digits1and2 = value - scalar * digits5and6;
digits7and8 = digits5and6 / 100;
digits3and4 = digits1and2 / 100;
digits5and6 -= 100 * digits7and8;
digits1and2 -= 100 * digits3and4;
*reinterpret_cast<uint16_t*> (text + 6) = kDigits00To99[digits1and2];
*reinterpret_cast<uint16_t*> (text + 4) = kDigits00To99[digits3and4];
*reinterpret_cast<uint16_t*> (text + 2) = kDigits00To99[digits5and6];
*reinterpret_cast<uint16_t*> (text    ) = kDigits00To99[digits7and8];
```

Lets contrast that with an unrolled modulo 100 loop and count the division and modulo instructions.

```C++
uint32_t value = 12345678;
*reinterpret_cast<uint16_t*> (text + 6) = kDigits00To99[value % 100];
value /= 100;
*reinterpret_cast<uint16_t*> (text + 4) = kDigits00To99[value % 100];
value /= 100;
*reinterpret_cast<uint16_t*> (text + 2) = kDigits00To99[value % 100];
value /= 100;
*reinterpret_cast<uint16_t*> (text    ) = kDigits00To99[value / 100];
```

In the unrolled modulo loop can count 3 modulo instructions and 4 divisions. In the Script ItoS algorithm we count a grand total of 3, yes count them 3, division instructions. We essentially are only performing the three modulo instructions.

## Manual Modulo 10 Logic

In order to eliminate the kDigits00To99 LUT, all one must do is perform manual modulo 10 on the two-digit values.

```C++
template<typename Char>
inline Char* PrintTwoDigits (Char* cursor, uintptr_t value) {
  Char msd = ((Char)value) / 10,
       lsd = ((Char)value) - msd * 10;
  *cursor++ = '0' + msd;
  *cursor++ = '0' + lsd;
  return cursor;  
}
```

---

# 3 Script ItoS Algorithm

Below is the Script ItoS Algorithm with the debug information included so you can watch the algorithm at work. To disable debug information, set either MAJOR_SEAM or MINOR_SEAM to some integer greater than 1. For detailed information about the Page-Major-Minor Seam (PMMS) unit testing system works, **@see** [https://github.com/kabuki-starship/script-and-kabuki-toolkit-cookbook/blob/master/01-overview.md](https://github.com/kabuki-starship/script-and-kabuki-toolkit-cookbook/blob/master/01-overview.md).

```C++
/* Kabuki Toolkit
@version 0.x
@file    $kabuki-toolkit/kabuki/crabs/tinteger.h
@author  Cale McCollough <cale.mccollough@gmail.com>
@license Copyright (C) 2018 Cale McCollough <calemccollough.github.io>;
All right reserved (R). Licensed under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance with the License.
You may obtain a copy of the License at www.apache.org/licenses/LICENSE-2.0.
Unless required by applicable law or agreed to in writing, software distributed
under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
CONDITIONS OF ANY KIND, either express or implied. See the License for the
specific language governing permissions and limitations under the License. */

#include <stdafx.h>
#include "print_itos.h"

#define MAJOR_SEAM 1 //< Set this to 0 to print debug information.
#define MINOR_SEAM 0 //< @see https://github.com/kabuki-starship/kabuki-toolkit

#if MAJOR_SEAM >= 0 && MINOR_SEAM >= 0
#if MAJOR_SEAM == 0 && MINOR_SEAM == 0
inline void PrintBinary(uint32_t value) {
  enum { kSize = sizeof(uint32_t) * 8 };

  std::cout << "\n    ";
  for (int i = kSize; i > 0; --i) {
    char c = (char)('0' + (value >> (kSize - 1)));
    std::cout << c;
    value = value << 1;
  }
}

inline void PrintBinaryTable(uint32_t value) {
  enum { kSize = sizeof(uint32_t) * 8 };

  std::cout << "\n    ";
  for (int i = kSize; i > 0; --i) {
    char c = (char)('0' + (value >> (kSize - 1)));
    std::cout << c;
    value = value << 1;
  }
  std::cout << "\n    bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"
               "\n    33222222222211111111110000000000"
               "\n    10987654321098765432109876543210"
               "\n    ||  |  |   |  |  |   |  |  |   |"
               "\n    |1  0  0   0  0  0   0  0  0   0"
               "\n    |0  9  8   7  6  5   4  3  2   1";
}
#define PRINTF(format, ...) printf(format, __VA_ARGS__);
#define PUTCHAR(c) putchar(c);
#define PRINT_PRINTED\
    sprintf_s (buffer, 24, "%u", value); *text_end = 0;\
    printf ("\n    Printed \"%s\" leaving value:\"%s\":%u",\
            begin, buffer, (uint)strlen (buffer));
#define PRINT_BINARY PrintBinary (value);
#define PRINT_BINARY_TABLE PrintBinaryTable (value);
#else
#define PRINTF(x, ...)
#define PUTCHAR(c)
#define PRINT_PRINTED
#define PRINT_BINARY
#define PRINT_BINARY_TABLE
#endif
 
namespace _ {

char* Print (uint32_t value, char* text, char* text_end) {

    // Lookup table for powers of 10.
    static const uint32_t k10ToThe[]{
        1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000,
        1000000000, ~(uint32_t)0 };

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

    static const char kMsbShift[] = { 4, 7, 11, 14, 17, 21, 24, 27, 30, };

    if (!text) {
        return nullptr;
    }
    if (text >= text_end) {
        return nullptr;
    }

    uint16_t* text16;
    char      digit;
    uint32_t  scalar;
    uint16_t  digits1and2,
              digits3and4,
              digits5and6,
              digits7and8;
    uint32_t  comparator;

    #if MAJOR_SEAM == 1 && MINOR_SEAM == 1
    // Write a bunches of xxxxxx to the buffer for debug purposes.
    for (int i = 0; i <= 21; ++i) {
        *(text + i) = 'x';
    }
    *(text + 21) = 0;
    char* begin = text;
    char buffer[256];
    #endif

    if (value < 10) {
        PRINTF ("\n    Range:[0, 9] length:1 ")
        if (text + 1 >= text_end) {
            return nullptr;
        }
        *text++ = '0' + (char)value;
        PRINT_PRINTED
        return text;
    }
    if (value < 100) {
        PRINTF ("\n    Range:[10, 99] length:2 ")
        if (text + 2 >= text_end) {
            return nullptr;
        }
        *reinterpret_cast<uint16_t*> (text) = kDigits00To99[value];
        PRINT_PRINTED
        return text + 2;
    }
    if (value >> 14) {
        if (value >> 27) {
            if (value >> 30) {
                PRINTF ("\n    Range:[1073741824, 4294967295] length:10")
                Print10:
                if (text + 10 >= text_end) {
                    return nullptr;
                }
                comparator = 100000000;
                digits1and2 = (uint16_t)(value / comparator);
                PRINTF ("\n    digits1and2:%u", digits1and2)
                value -= digits1and2 * comparator;
                *reinterpret_cast<uint16_t*> (text) = kDigits00To99[digits1and2];
                PRINT_PRINTED
                text += 2;
                goto Print8;
            }
            else {
                comparator = 1000000000;
                if (value >= comparator) {
                    PRINTF ("\n    Range:[100000000, 1073741823] length:10")
                    goto Print10;
                }
                PRINTF ("\n    Range:[134217727, 999999999] length:9")
                if (text + 9 >= text_end) {
                    return nullptr;
                }
                comparator = 100000000;
                digit = (char)(value / comparator);
                *text++ = digit + '0';
                PRINT_PRINTED
                value -= comparator * digit;
                goto Print8;
            }
        }
        else if (value >> 24) {
            comparator = k10ToThe[8];
            if (value >= comparator) {
                PRINTF ("\n    Range:[100000000, 134217728] length:9")
                if (text + 9 >= text_end) {
                    return nullptr;
                }
                *text++ = '1';
                PRINT_PRINTED
                value -= comparator;
            }
            PRINTF ("\n    Range:[16777216, 9999999] length:8")
            if (text + 8 >= text_end) {
                return nullptr;
            }
            Print8:
            PRINTF ("\n    Print8:")
            scalar = 10000;
            digits5and6 = (uint16_t)(value / scalar);
            digits1and2 = value - scalar * digits5and6;
            digits7and8 = digits5and6 / 100;
            digits3and4 = digits1and2 / 100;
            digits5and6 -= 100 * digits7and8;
            digits1and2 -= 100 * digits3and4;
            *reinterpret_cast<uint16_t*> (text + 6) = 
                kDigits00To99[digits1and2];
            PRINT_PRINTED
            *reinterpret_cast<uint16_t*> (text + 4) = 
                kDigits00To99[digits3and4];
            PRINT_PRINTED
            *reinterpret_cast<uint16_t*> (text + 2) = 
                kDigits00To99[digits5and6];
            PRINT_PRINTED
            *reinterpret_cast<uint16_t*> (text) = 
                kDigits00To99[digits7and8];
            PRINT_PRINTED
            return text + 8;
        }
        else if (value >> 20) {
            comparator = 10000000;
            if (value >= comparator) {
                PRINTF ("\n    Range:[10000000, 16777215] length:8")
                if (text + 8 >= text_end) {
                    return nullptr;
                }
                *text++ = '1';
                PRINT_PRINTED
                value -= comparator;
            }
            else {
                PRINTF ("\n    Range:[1048576, 9999999] length:7")
                if (text + 7 >= text_end) {
                    return nullptr;
                }
            }
            scalar = 10000;
            digits5and6 = (uint16_t)(value / scalar);
            digits1and2 = value - scalar * digits5and6;
            digits7and8 = digits5and6 / 100;
            digits3and4 = digits1and2 / 100;
            digits5and6 -= 100 * digits7and8;
            digits1and2 -= 100 * digits3and4;;
            *reinterpret_cast<uint16_t*> (text + 5) = 
                kDigits00To99[digits1and2];
            PRINT_PRINTED
            *reinterpret_cast<uint16_t*> (text + 3) = 
                kDigits00To99[digits3and4];
            PRINT_PRINTED
            *reinterpret_cast<uint16_t*> (text + 1) = 
                kDigits00To99[digits5and6];
            PRINT_PRINTED
            *text = (char)digits7and8 + '0';
            return text + 7;
        }
        else if (value >> 17) {
            comparator = 1000000;
            if (value >= comparator) {
                PRINTF ("\n    Range:[100000, 1048575] length:7")
                if (text + 7 >= text_end) {
                    return nullptr;
                }
                *text++ = '1';
                PRINT_PRINTED
                value -= comparator;
            }
            else {
                PRINTF ("\n    Range:[131072, 999999] length:6")
                if (text + 6 >= text_end) {
                    return nullptr;
                }
            }
            Print6:
            scalar = 10000;
            digits5and6 = (uint16_t)(value / scalar);
            digits1and2 = value - scalar * digits5and6;
            digits7and8 = digits5and6 / 100;
            digits3and4 = digits1and2 / 100;
            digits5and6 -= 100 * digits7and8;
            digits1and2 -= 100 * digits3and4;
            text16 = reinterpret_cast<uint16_t*> (text + 6);
            *reinterpret_cast<uint16_t*> (text + 4) = kDigits00To99[digits1and2];
            PRINT_PRINTED
            *reinterpret_cast<uint16_t*> (text + 2) = kDigits00To99[digits3and4];
            PRINT_PRINTED
            *reinterpret_cast<uint16_t*> (text    ) = kDigits00To99[digits5and6];
            PRINT_PRINTED
            return text + 6;
        }
        else { // (value >> 14)
            if (value >= 100000) {
                PRINTF ("\n    Range:[65536, 131071] length:6")
                goto Print6;
            }
            PRINTF ("\n    Range:[10000, 65535] length:5")
            if (text + 5 >= text_end) {
                return nullptr;
            }
            digits5and6 = 10000;
            digit = (uint8_t)(value / digits5and6);
            value -= digits5and6 * digit;
            *text = digit + '0';
            PRINT_PRINTED
            digits1and2 = (uint16_t)value;
            digits5and6 = 100;
            digits3and4 = digits1and2 / digits5and6;
            digits1and2 -= digits3and4 * digits5and6;
            *reinterpret_cast<uint16_t*> (text + 1) = 
                kDigits00To99[digits3and4];
            PRINT_PRINTED
                PRINTF ("\n    digits1and2:%u", digits1and2)
            *reinterpret_cast<uint16_t*> (text + 3) = 
                kDigits00To99[digits1and2];
            PRINT_PRINTED
            return text + 5;
        }
    }
    digits1and2 = (uint16_t)value;
    if (value >> 10) {
        digits5and6 = 10000;
        if (digits1and2 >= digits5and6) {
            if (text + 5 >= text_end) {
                return nullptr;
            }
            PRINTF ("\n    Range:[10000, 16383] length:5")
            *text++ = '1';
            PRINT_PRINTED
            digits1and2 -= digits5and6;

        }
        else {
            PRINTF ("\n    Range:[1024, 9999] length:4")
            if (text + 4 >= text_end) {
                return nullptr;
            }
        }
        digits5and6 = 100;
        digits3and4 = digits1and2 / digits5and6;
        digits1and2 -= digits3and4 * digits5and6;
        *reinterpret_cast<uint16_t*> (text    ) = kDigits00To99[digits3and4];
        PRINT_PRINTED
        *reinterpret_cast<uint16_t*> (text + 2) = kDigits00To99[digits1and2];
        PRINT_PRINTED
        return text + 4;
    }
    else {
        if (text + 4 >= text_end) {
            return nullptr;
        }
        digits3and4 = 1000;
        if (digits1and2 >= digits3and4) {
            PRINTF ("\n    Range:[1000, 1023] length:4")
            digits1and2 -= digits3and4;
            text16 = reinterpret_cast<uint16_t*> (text + 2);
            *text16-- = kDigits00To99[digits1and2];
            PRINT_PRINTED
            *text16 = (((uint16_t)'1') | (((uint16_t)'0') << 8));
            PRINT_PRINTED
            return text + 4;
        }
        PRINTF ("\n    Range:[100, 999] length:3")
        digits1and2 = (uint16_t)value;
        digits3and4 = 100;
        digit = (char)(digits1and2 / digits3and4);
        digits1and2 -= digit * digits3and4;
        *text = digit + '0';
        PRINT_PRINTED
        *reinterpret_cast<uint16_t*> (text + 1) = kDigits00To99[digits1and2];
        PRINT_PRINTED
        return text + 3;
    }
}

}       //< namespace _
#undef  PRINTF
#undef  PRINT_PRINTED
#endif  //< MAJOR_SEAM >= 1 && MINOR_SEAM >= 1
```

---

# 4.1 Benchmarks

The benchmarks consist of a time delta for each number of bits 1-32 and three sets of data. Benchmark excludes sprintf because it takes so long it squishes the benchmark too much to see the fastest algorithms.

![Mod 100 LUT vs Script ItoS Benchmarks Per Bit Count](https://github.com/kabuki-starship/kabuki-toolkit/wiki/script_itos_benchmark.jpg)

![Mod 100 LUT vs Script ItoS Benchmarks Per Digit Count](https://github.com/kabuki-starship/kabuki-toolkit/wiki/script_itos_benchmark_per_digit_count.jpg)

For detailed benchmark values, please visit [https://goo.gl/xaj2si](https://goo.gl/xaj2si). For the benchmark code, please visit [https://goo.gl/DBAooi](https://goo.gl/DBAooi) and for benchmark methodology please read our article Benchmarking Software in C++ at [https://goo.gl/i7NFJf](https://goo.gl/i7NFJf).

---

# 4 Conclusion

The Script ItoS Algorithm is a lot faster than the Modulo 10 and Modulo 100 techniques; on average about twice as fast for numbers less than 5 digits, a respectable 12% faster for 5 digits, and back up to about 30% to 39% faster for more than 6 digits. The Mod10 algorithm is faster than the Mod100 for 4 or fewer digits but the Modulo 100 performs better for large numbers; the Script ItoS Algorithm, however, has the useful property that it outperforms both algorithms for both small and large numbers and when averaged out is still faster for integers strings of length 5. This performance though is entirely dependent on the range used in practice. The benchmarks per bit count and decimal count reveal different characteristics.
 
The raw benchmark of integers with 8 digits (i.e. the fastest case) is 39% tested in isolation without size search). When tested in isolation without any conditional statements the algorithm performs 40% faster, so with 8 digits only a small fraction of time is spent searching for the printed integer size. The number of bits benchmark is good at showing edge cases where the number of digits changes and may be more accurate, but in reality won't be because the maximum number will rarely be an even power of 2 so performance will be more similar to the next bit down. You have to take both the per-bit-count and per-digit-count benchmarks into account to get the full picture.

One fascinating point to note about the benchmark is where the Modulo 10 and Modulo 100 LUT algorithms converge from 14 bits to 18 bits. This range corresponds to max integer-to-string length of 5. This is where in the Script ItoS algorithm there is a single MSD and a group of four digits to convert that adds up to the same number of divisions as the Mod100. The algorithms performances then diverge when the length greater than 5. This is why testing the algorithm per bit count is more revealing of the algorithm's performance as opposed to per number of digits.

The overall size of the Script ItoS Algorithm is larger due to the special cases, making it not suitable for some embedded purposes. For embedded systems ROM size is often more important and the Modulo 10 technique may be preferred.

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

Future benchmarks will include SIMD optimizations and some minor tweaks to the algorithm and a mod 10 version of the algorithm. There is a small amount of jitter in the benchmark results and the next benchmark iteration will include a better benchmark convergence algorithm that exits after convergence to a specified error threshold. The Script ItoS optimizations are currently being applied to the world's fastest floating-point-to-string (FPToS) algorithm, Grisu, and a new paper will be posted soon.

The Script ItoS Algorithm was invented for the Chinese Room Abstract Stack Machine (Crabs), which is defined in Searle's Chinese Room, Interprocess, and Telemetry (SCRIPT) Specification, or Script for short, that can be found online at [https://github.com/kabuki-starship/script/wiki/SCRIPT-Specification-RFC](https://github.com/kabuki-starship/script/wiki/SCRIPT-Specification-RFC). Script is part of Kabuki Toolkit (KT), a modern cross-platform Embedded-C++1x Firmware-to-Software Development Kit (F2SDK) and Kabuki VM for making intelligent connected technologies with Script. KT may be found online at [https://github.com/kabuki-starship/kabuki-toolkit](https://github.com/kabuki-starship/kabuki-toolkit).
