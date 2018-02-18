# 1 Overview

This paper outlines a method to increase performance of integer-to-string (ItoS) algorithm using the Look Up-Down(LUD) Technique. The LUD Technique uses a table of min and max values and corresponding string lengths, bit shifting, pointer arithmetic, and aligned memory access using a Flywheel design pattern that exploits the I-Cache and D-Cache by minimizing locality of reference. The algorithm works using inline special handlers for small numbers with statistically minimalized branching statements, and four flywheel goto handlers for converting the Most Significant Decimal (MSD) in special cases in order to ensure memory-aligned access and skip the final modulo 100 instruction.

## 1.1 Content Table

1.  [Overview](#1-overview)
    1. **Content Table**
    2. [Author](#11-author)
    3. [License](#12-license)
    4. [State of the Art](#13-state-of-the-art)
2.  [Optimizations](#2-optimizations)
    1. [ItoS Ranges](#21-itos-ranges)
    2. [Costless Function Calls](#22-costless-function-calls)
    3. [Signed and Unsigned Handling](#23-signed-and-unsigned-handling)
    4. [Partitioning](#24-partitioning)
    5. [Memory Alignment](#25-memory-alignment)
3.  [Script ItoS Algorithm](#3-script-itos-algorithm)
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

### 1.4.a Observations

The first thing to notice in the State of the Art Algorithm is that it is not portable. It uses a possibly faster 16-bit number copying (i.e. the short) which assumes you have a CPU that support unaligned memory access. Second is the number of nested if statements used to determine the length of the string. The third thing to notice is that the comparisons are done using numbers that must be read from ROM. Fifth to notice is that an additional expensive module operation loop is used after the main module loop for odd-length strings.

# 2 ItoS Optimizations

Some characteristics of an optimized CPU algorithm that apply to converting integers to strings are:

* Minimizes the number of branching statements.
* Minimizes the use of multiplication, division, and modulo except for bit-shifting equivalents.
* Minimizes the reading and writing to and from memory.
* Aligned memory access.
* Faster equivalent CPU instructions used.
* Utilizes locality of reference flywheel design pattern.
* Algorithm portable to processors with different bit-depths and endianness.
* Algorithm works with any programming language using C.

The proposed optimizations include are:

1. Replace most comparing to decimals with bit-shifting and comparing to zero to quickly convert the MSD.
2. Provide fast mechanism for error handling and string delimiter.
3. Ensure word-aligned memory reading and writing using edge cases.
4. Break 64-bit space up into 3 quadrants and handle strings of length 5 with faster Algorithm.
5. Combine shared functionality using Flywheel design pattern and Costless function calls.
6. Speed up final conversion by aligning memory to eliminate one modulo instruction.
7. Arrange edge case handlers to according to statistical probability of traversal.
8. Minimize cost of converting small numbers.

## 2.1 ItoS Ranges

The first step in the optimization process is to determine the min, max, and mean values and their corresponding string lengths. Below is a table of the ranges of 2^N starting at zero, where N is an integer in the range [1, 64]. In order to decipher the string length, add one to the exponent. For example, +00 is a string length of 1 and +19 is a string length of 20.

| #bits |    min   |    max   |   mean   | #bits |    min   |    max   |   mean   |   
|:-----:|:--------:|:--------:|:--------:|:-----:|:--------:|:--------:|:--------:|   
|    1  | 0.00E+00 | 1.00E+00 | 5.00E-01 |   33  | 4.29E+09 | 8.59E+09 | 6.44E+09 |   
|    2  | 2.00E+00 | 3.00E+00 | 2.50E+00 |   34  | 8.59E+09 | 1.72E+10 | 1.29E+10 |   
|    3  | 4.00E+00 | 7.00E+00 | 5.50E+00 |   35  | 1.72E+10 | 3.44E+10 | 2.58E+10 |   
|    4  | 8.00E+00 | 1.50E+01 | 1.15E+01 |   36  | 3.44E+10 | 6.87E+10 | 5.15E+10 |   
|    5  | 1.60E+01 | 3.10E+01 | 2.35E+01 |   37  | 6.87E+10 | 1.37E+11 | 1.03E+11 |   
|    6  | 3.20E+01 | 6.30E+01 | 4.75E+01 |   38  | 1.37E+11 | 2.75E+11 | 2.06E+11 |   
|    7  | 6.40E+01 | 1.27E+02 | 9.55E+01 |   39  | 2.75E+11 | 5.50E+11 | 4.12E+11 |   
|    8  | 1.28E+02 | 2.55E+02 | 1.92E+02 |   40  | 5.50E+11 | 1.10E+12 | 8.25E+11 |   
|    9  | 2.56E+02 | 5.11E+02 | 3.84E+02 |   41  | 1.10E+12 | 2.20E+12 | 1.65E+12 |   
|   10  | 5.12E+02 | 1.02E+03 | 7.68E+02 |   42  | 2.20E+12 | 4.40E+12 | 3.30E+12 |   
|   11  | 1.02E+03 | 2.05E+03 | 1.54E+03 |   43  | 4.40E+12 | 8.80E+12 | 6.60E+12 |   
|   12  | 2.05E+03 | 4.10E+03 | 3.07E+03 |   44  | 8.80E+12 | 1.76E+13 | 1.32E+13 |   
|   13  | 4.10E+03 | 8.19E+03 | 6.14E+03 |   45  | 1.76E+13 | 3.52E+13 | 2.64E+13 |   
|   14  | 8.19E+03 | 1.64E+04 | 1.23E+04 |   46  | 3.52E+13 | 7.04E+13 | 5.28E+13 |   
|   15  | 1.64E+04 | 3.28E+04 | 2.46E+04 |   47  | 7.04E+13 | 1.41E+14 | 1.06E+14 |   
|   16  | 3.28E+04 | 6.55E+04 | 4.92E+04 |   48  | 1.41E+14 | 2.81E+14 | 2.11E+14 |   
|   17  | 6.55E+04 | 1.31E+05 | 9.83E+04 |   49  | 2.81E+14 | 5.63E+14 | 4.22E+14 |   
|   18  | 1.31E+05 | 2.62E+05 | 1.97E+05 |   50  | 5.63E+14 | 1.13E+15 | 8.44E+14 |   
|   19  | 2.62E+05 | 5.24E+05 | 3.93E+05 |   51  | 1.13E+15 | 2.25E+15 | 1.69E+15 |   
|   20  | 5.24E+05 | 1.05E+06 | 7.86E+05 |   52  | 2.25E+15 | 4.50E+15 | 3.38E+15 |   
|   21  | 1.05E+06 | 2.10E+06 | 1.57E+06 |   53  | 4.50E+15 | 9.01E+15 | 6.76E+15 |   
|   22  | 2.10E+06 | 4.19E+06 | 3.15E+06 |   54  | 9.01E+15 | 1.80E+16 | 1.35E+16 |   
|   23  | 4.19E+06 | 8.39E+06 | 6.29E+06 |   55  | 1.80E+16 | 3.60E+16 | 2.70E+16 |   
|   24  | 8.39E+06 | 1.68E+07 | 1.26E+07 |   56  | 3.60E+16 | 7.21E+16 | 5.40E+16 |   
|   25  | 1.68E+07 | 3.36E+07 | 2.52E+07 |   57  | 7.21E+16 | 1.44E+17 | 1.08E+17 |   
|   26  | 3.36E+07 | 6.71E+07 | 5.03E+07 |   58  | 1.44E+17 | 2.88E+17 | 2.16E+17 |   
|   27  | 6.71E+07 | 1.34E+08 | 1.01E+08 |   59  | 2.88E+17 | 5.76E+17 | 4.32E+17 |   
|   28  | 1.34E+08 | 2.68E+08 | 2.01E+08 |   60  | 5.76E+17 | 1.15E+18 | 8.65E+17 |   
|   29  | 2.68E+08 | 5.37E+08 | 4.03E+08 |   61  | 1.15E+18 | 2.31E+18 | 1.73E+18 |   
|   30  | 5.37E+08 | 1.07E+09 | 8.05E+08 |   62  | 2.31E+18 | 4.61E+18 | 3.46E+18 |   
|   31  | 1.07E+09 | 2.15E+09 | 1.61E+09 |   63  | 4.61E+18 | 9.22E+18 | 6.92E+18 |   
|   32  | 2.15E+09 | 4.29E+09 | 3.22E+09 |   64  | 9.22E+18 | 1.84E+19 | 1.38E+19 |

One very important observation to make is that there is a very limited range of the Most Significant Decimal (MSD). Another observation is that most of the string lengths are clustered into groups of 3 or 4. Another observation is that on the edge cases where the length changes by one decimal, the MSD of that value will always be a 1.

2.1.a ItoS Lengths

It may be easier to see string lengths and the optimizations when string lengths are put into groups of 16.

```
+-----------------------------------------------------------------------+
|  bit    1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  | 
|  min    1   1   1   1   2   2   2   3   3   3   4   4   4   4   5   5  | 
|  max    1   1   1   2   2   2   3   3   3   4   4   4   4   5   5   5  | 
+------------------------------------------------------------------------+
|  bit   17  18  19  20  21  22  23  24  25  26  27  28  29  30  31  32  | 
|  min    5   6   6   6   7   7   7   7   8   8   8   9   9   9  10  10  | 
|  max    6   6   6   7   7   7   7   8   8   8   9   9   9  10  10  10  | 
+------------------------------------------------------------------------+
|  bit   33  34  35  36  37  38  39  40  41  42  43  44  45  46  47  48  | 
|  min   10  10  11  11  11  12  12  12  13  13  13  13  14  14  14  15  | 
|  max   10  11  11  11  12  12  12  13  13  13  13  14  14  14  15  15  | 
+------------------------------------------------------------------------+  
|  bit   49  50  51  52  53  54  55  56  57  58  59  60  61  62  63  64  |
|  min   15  15  16  16  16  16  17  17  17  18  18  18  19  19  19  19  |  
|  max   15  16  16  16  16  17  17  17  18  18  18  19  19  19  19  20  |
+------------------------------------------------------------------------+
```

Some observations include that the string lengths are clustered into groups of 3 and 4 and that every other cycle the min value is the first edge case. Another observation is that the for each cluster, there are cases where the min and max string length differ by one character.

## 2.2 Signed and Unsigned Handling

Dealing with signed and unsigned ItoS conversions are virtually identical except for the case of negative numbers. Negative numbers are represented in 2's complement format, which only differs from uncomplemented numbers when negative. Multiplication instructions on Intel systems take at least 3 clock cycles along with loading the -1 value to multiply.  It is faster to uncomplement negative integers by inverting the bits adding one. For instance, -1 in 2's complement is 0x11...1. Inverting the bits gives you zero and adding one gives you one.

```C++
char* PrintFast (uint64_t value, char* text, char* text_end) {
    // @see Section 5.
}

/** Prints the signed integer value to the text buffer.
    @param text     The beginning of the buffer to write too.
    @param text_end The end of the buffer.
    @return         A pointer to the delimiter upon success and null upon 
                    failure. */
inline char* Print (int64_t value, char* text, char* text_end) {
    if (value >= 0) {
        return PrintFast ((uint64_t)value, text, text_end);
    } else {
        *text++ = '-';
        return PrintFast (~(uint64_t)value + 1, text, text_end);
    }
}
```

## 2.3 Costless Calls

One cheap and easy secret to code optimizations is that you must keep the number of parameters down to 3 or less for x86 and 4 or less for ARM. These are called the Costless Parameters because they don't cost anything. Costless function calls may be used to create Flywheel function calls (FFC). The secret to creating FFC is that you must keep the parameters you wish to keep in the same type and order and you must not have to save and restore any registers. This can be verified by inspecting the precompiled assembly. You may change the values so long as you don't push or pop. If you wish to remove a parameter it must be at the end of the parameter list to avoid requiring a compiler optimization with proprietary behavior because the C calling convention specifically puts parameters in stack order.

Flywheel function calls require minimized locality of reference. The cost of Flywheel function calls are the same as an if statement if you're only jumping on the I-cache page and an extra instruction for the previous and next page, but if the target cache page isn't hot it's a huge hit to get from DDR. Luckily when C and C++ compiler compiles code, it compiles it onto a stack of instructions that gets added to with each C function that gets compiled, though this behavior cannot be guaranteed it can be assured by placing the static const lookup table as a local constant inside of the ItoS function. All you have to do is place the signed function described in Section 4.1 right before the unsigned function.

Another design choice to note is the use of passing in the end of the buffer pointer, as described in Section 4.1, rather than the buffer size. The benefit of passing the end of the buffer in is that quite often you may be able to use a single-cycle offset or bit-shift operation to pass the size parameter as opposed to forcing developers to write it to a variable that may get pushed and popped on and off the stack. This doesn't matter with large numbers but will impact the performance of converting small numbers.

## 2.4 Partitioning

When searching through known values in a binary pattern, it may be faster to clump multiple if statements in the same nested level rather than nesting them. This may be referred to as Binary to Non-Binary (B2NB) Partitioning because of how the algorithm first starts in a binary pattern but then deviates to another pattern that isn't binary. The approach chosen was to partition the table into three quadrants with two nested levels and to use custom cases for strings with 7 bits or less, or values 0 through 127. The means the transition points should be biased around approximately (7 + 19 = 26) and (7 + 19 = 45). Bit 28 is centered around a cluster in Table 2.4 so the next highest up is chosen which is 30. The second pivot point is around 47 because bit 45 is again clustered in the middle of a group. The pivot values of 20 and 40 have been chosen because they provide each branch with a maximum of 7 comparisons.

The last optimization in this section is the order of comparison, which the order may be switched to optimize for converting numbers -127 through 127 or [-(2^N)-1, -128] U [128, 2^N-1]. The overhead of finding the size is small compared to the overhead of converting smaller numbers. For this reason, the order checked is from biggest to smallest using a right shift.

```C++

/** bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    6666555555555544444444443333333333222222222211111111110000000000
    3210987654321098765432109876543210987654321098765432109876543210
    |  |  |  |   |  |  |   |  |  |   |  |  |   |  |  |   |  |  |   |
    2  1  1  1   1  1  1   1  1  1   1  0  0   0  0  0   0  0  0   0
    0  9  8  7   6  5  4   3  2  1   0  9  8   7  6  5   4  3  2   1
    |-------------------------|----------------|-------------------|
    |     Upper Chunk         |  Middle Chunk  |    Lower Chunk    |
*/
if (value >> 34) {        // Largest group.
} else if (value >> 17) { // Middle group
} else {                  // Smallest group and fastest path.
}
```

## 2.5 Memory Alignment

x86 CPUs allow for unaligned memory access but it's slow and other CPUs, such as ARM Cortex-M0, do not allow for unaligned memory access.

### 4.1.a Memory-aligned Reads

The first piece of low hanging free fruit is reading from the lookup table. C++ does not guarantee word-alignment of static const strings. An easy solution is to convert the digits 00 through 99 into 16-bit types for 00, 01, .., 99. This consequentially makes the code easier to read and lets the compiler do the bit shift right/left optimization to multiply/divide by 2.

#### Big-endian Aligned Lookup Table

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

### 2.5.b Memory Alignment of Even and Odd Length Strings

The final missing piece is memory aligning before entering the modulo 100 while loop. This process may be optimized by noting the minimum and maximum values for each string length. It may be easier to see by reorganizing Table 2.1 to show the ranges of the edge cases in the same base.

| #bits |    min   |    max   | #bits |    min   |    max   |
|:-----:|:--------:|:--------:|:-----:|:--------:|:--------:|
|    4  | 8.00E+00 | 15.0E+00 |   37  | 6.87E+10 | 13.7E+10 |
|    7  | 6.40E+01 | 12.7E+01 |   40  | 5.50E+11 | 11.0E+11 |
|   10  | 5.12E+02 | 10.2E+02 |   44  | 8.80E+12 | 17.6E+12 |
|   14  | 8.19E+03 | 16.4E+03 |   47  | 7.04E+13 | 14.1E+13 |
|   17  | 6.55E+04 | 13.1E+04 |   50  | 5.63E+14 | 11.3E+14 |
|   20  | 5.24E+05 | 10.5E+05 |   54  | 9.01E+15 | 18.0E+15 |
|   24  | 8.39E+06 | 16.8E+06 |   57  | 7.21E+16 | 14.4E+16 |
|   27  | 6.71E+07 | 13.4E+07 |   60  | 5.76E+17 | 11.5E+17 |
|   30  | 5.37E+08 | 10.7E+08 |   64  | 9.22E+18 | 18.4E+18 |
|   34  | 8.59E+09 | 17.2E+09 |       |          |          |

The nice thing about the numbers in this chart is that all of the edge cases have ranges of 5-9 for the min group and 10 through 18 for the max group. Another nice thing is that we can quickly in our heads calculate the statistical chance of that branch occurring from the Table 4.1.d to minimize branching; simply put the half with less values in the nested if statement. The benefit of this method is that it will always take less than 50% of the time required, and in some cases take no calculations or very few loop iterations to find the MSD. This method requires four goto labels for loops, PrintEvenUp, PrintEvenDown, PrintOddUp, and PrintOddDown. For example, both the PrintEvenDown and PrintOddDown functions starts at ASCII index '9' and counts down. Similarly PrintEvenUp and PrintOddUp start at ASCII '1' and count up.

---

## 3 Script ItoS Algorithm

```C++
/** Prints the signed integer value to the text buffer.
    @param text     The beginning of the buffer to write too.
    @param text_end The end of the buffer.
    @return         A pointer to the delimiter upon success and null upon 
                    failure. */
char* PrintFast (uint64_t value, char* text, char* text_end) {
    // Lookup table for powers of 10.
    static const uint64_t k10ToThe[20]{
        1, 10, 100, 1000, 10000, 100000, 1000000, 10000000, 100000000,
        1000000000, 10000000000, 100000000000, 1000000000000, 10000000000000,
        100000000000000, 1000000000000000, 10000000000000000,
        100000000000000000, 1000000000000000000, 10000000000000000000, };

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
    
    if (!text) {
        return nullptr;
    }
    if (text > text_end) {
        return nullptr;
    }
    
    uint16_t  * text16;
    char        index;
    uint16_t    digits;
    uint64_t    comparator,
                offset;

    if (value >> 34) {
        if (value >> 60) {
            comparator = k10ToThe[19];
            if (value < comparator) {
                if (text + 19 > text_end) {
                    return nullptr;
                }
                text_end = text + 18;
                goto PrintOddDown;
            }
            if (text + 20 > text_end) {
                return nullptr;
            }
            *text++ = '1';
            value -= comparator;
            // Length:19
            text_end = text + 18;
            goto PrintOddUp;
        }
        else if (value >> 57) {
            comparator = k10ToThe[18];
            if (value >= comparator) {
                if (text + 20 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                text_end = text + 17;
                goto PrintEvenUp;
            }
            if (text + 18 > text_end) {
                return nullptr;
            }
            text_end = text + 17;
            goto PrintEvenDown;
        }
        else if (value >> 54) {
            comparator = k10ToThe[17];
            if (value >= comparator) {
                if (text + 19 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                text_end = text + 16;
                goto PrintOddUp;
            }
            text_end = text + 16;
            goto PrintOddDown;
        }
        else if (value >> 50) {
            comparator = k10ToThe[16];
            if (value < comparator) {
                text_end = text + 15;
                goto PrintEvenDown;
            }
            if (text + 17 > text_end) {
                return nullptr;
            }
            *text++ = '1';
            value -= comparator;
            text_end = text + 15;
            goto PrintEvenUp;
        }
        else if (value >> 47) {
            comparator = k10ToThe[15];
            if (value >= comparator) {
                if (text + 17 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                text_end = text + 14;
                goto PrintOddUp;
            }
            if (text + 16 > text_end) {
                return nullptr;
            }
            text_end = text + 14;
            goto PrintOddDown;
        }
        else if (value >> 44) {
            comparator = k10ToThe[14];
            if (value < comparator) {
                if (text + 14 > text_end) {
                    return nullptr;
                }
                text_end = text + 13;
                goto PrintEvenDown;
            }
            if (text + 15 > text_end) {
                return nullptr;
            }
            *text++ = '1';
            value -= comparator;
            // Length:14
            text_end = text + 13;
            goto PrintEvenUp;
        }
        else if (value >> 40) {
            comparator = k10ToThe[13];
            if (value < comparator) {
                if (text + 13 > text_end) {
                    return nullptr;
                }
                text_end = text + 12;
                goto PrintOddDown;
            }
            if (text + 14 > text_end) {
                return nullptr;
            }
            *text++ = '1';
            value -= comparator;
            text_end = text + 12;
            goto PrintOddUp;
        }
        else if (value >> 37) {
            comparator = k10ToThe[12];
            if (value >= comparator) {
                if (text + 14 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                text_end = text + 11;
                goto PrintEvenUp;
            }
            if (text + 13 > text_end) {
                return nullptr;
            }
            text_end = text + 11;
            goto PrintEvenDown;
        }
        else {
            comparator = k10ToThe[11];
            if (value < comparator) {
                text_end = text + 10;
                goto PrintOddDown;
            }
            if (text + 13 > text_end) {
                return nullptr;
            }
            *text++ = '1';
            value -= comparator;
            text_end = text + 10;
            goto PrintOddUp;
        }
    }
    if (value >> 17) {
        if (value >> 30) {
            comparator = k10ToThe[10];
            if (value < comparator) {
                if (text + 10 > text_end) {
                    return nullptr;
                }
                text_end = text + 9;
                goto PrintEvenDown;
            }
            if (text + 11 > text_end) {
                return nullptr;
            }
            *text++ = '1';
            value -= comparator;
            text_end = text + 9;
            goto PrintEvenUp;
        }
        else if (value >> 27) {
            comparator = k10ToThe[9];
            if (value < comparator) {
                if (text + 8 > text_end) {
                    return nullptr;
                }
                text_end = text + 8;
                goto PrintOddDown;
            }
            if (text + 11 > text_end) {
                return nullptr;
            }
            *text++ = '1';
            value -= comparator;
            text_end = text + 8;
            goto PrintOddUp;
        } 
        else if (value >> 24) {
            comparator = k10ToThe[8];
            if (value < comparator) {
                if (text + 8 > text_end) {
                    return nullptr;
                }
                text_end = text + 7;
                goto PrintEvenDown;
            }
            if (text + 9 > text_end) {
                return nullptr;
            }
            *text++ = '1';
            value -= comparator;
            text_end = text + 7;
            goto PrintEvenUp;
        }
        else if (value >> 20) {
            comparator = k10ToThe[7];
            if (value < comparator) {
                if (text + 8 > text_end) {
                    return nullptr;
                }
                text_end = text + 6;
                goto PrintOddDown;
            }
            if (text + 8 > text_end) {
                return nullptr;
            }
            *text++ = '1';
            value -= comparator;
            text_end = text + 6;
            goto PrintOddUp;
        }
        else {
            comparator = k10ToThe[6];
            if (value >= comparator) {
                if (text + 9 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                text_end = text + 5;
                PrintEvenUp:
                if (text && 0x1) {
                    offset = text_end - text;
                    comparator = k10ToThe[offset];
                    if (value < comparator) {
                        *text = '0';
                    }
                    else {
                        index = '1';
                        offset = comparator;
                        comparator = comparator << 1;
                        while (comparator < value) {
                            comparator += offset;
                            ++index;
                        }
                        if (value == comparator) {
                            *text = index + 1;
                        }
                        else {
                            *text = index;
                            comparator -= offset;
                        }
                        value -= comparator;
                    }

                    index = value % 10;
                    *text_end = '0' + index;
                    value /= 10;
                    text16 = reinterpret_cast<uint16_t*> (text_end - 2);
                }
                else {
                    text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                }
                offset = (text_end - text) >> 1;
                while (--offset > 0) {
                    index = value % 100;
                    *text16-- = kDigits00To99[index];
                    value /= 100;
                }
                *text16 = kDigits00To99[value];
                return text_end + 1;
            }
            if (text + 6 > text_end) {
                return nullptr;
            }
            text_end = text + 5;
            PrintEvenDown:
            if (text && 0x1) {
                index = '9';
                offset = text_end - text;
                comparator = k10ToThe[offset + 1];
                offset = k10ToThe[offset];
                comparator -= offset;

                while (value < comparator) {
                    comparator -= offset;
                    --index;
                }
                value  -= comparator;
                *text++ = index;

                index = value % 10;
                *text_end = '0' + index;
                value /= 10;

                text16 = reinterpret_cast<uint16_t*> (text_end - 2);
            }
            else {
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
            }
            offset = (text_end - text) >> 1;
            while (--offset > 0) {
                index = value % 100;
                value /= 100;
                *text16-- = kDigits00To99[index];
            }
            *text16 = kDigits00To99[value];
            return text_end + 1;
        }
    }
    else {
        if (value >> 14) {
            comparator = k10ToThe[5];
            if (value >= comparator) {
                if (text + 6 > text_end) {
                    return nullptr;
                }
                value -= comparator;
                *text++ = '1';
                text_end = text + 4;

                PrintOddUp:
                if (text && 0x1) {
                    offset = text_end - text;
                    comparator = k10ToThe[offset];
                    if (value < comparator) {
                        *text = '0';
                    } else {
                        offset = comparator;
                        comparator += offset;
                        index = '1';
                        while (comparator < value) {
                            comparator += offset;
                            ++index;
                        }
                        if (value == comparator) {
                            *text = index + 1;
                        }
                        else {
                            comparator -= offset;
                            *text = index;
                        }
                        value -= comparator;
                    }
                    text16 = reinterpret_cast<uint16_t*> (text_end - 1);
                }
                else {
                    index = value % 10;
                    *text_end = '0' + index;
                    value /= 10;
                    text16 = reinterpret_cast<uint16_t*> (text_end - 2);
                }
                offset = ((text_end - text) >> 1);
                while (--offset > 0) {
                    index = value % 100;
                    *text16-- = kDigits00To99[index];
                    value /= 100;
                }
                *text16 = kDigits00To99[value];
                return text_end + 1;
            }
            if (text + 5 > text_end) {
                return nullptr;
            }
            text_end = text + 4;

            PrintOddDown:
            if (text && 0x1) {
                offset = text_end - text;
                comparator = k10ToThe[offset + 1];
                offset = k10ToThe[offset];
                comparator -= offset;
                index = '9';
                while (value < comparator) {
                    comparator -= offset;
                    --index;
                }
                *text++ = index;
                value -= comparator;
                text16 = reinterpret_cast<uint16_t*> (text_end - 1);
            }
            else {
                index = value % 10;
                value /= 10;
                *text_end = '0' + index;
                text16 = reinterpret_cast<uint16_t*> (text_end - 2);
            }
            offset = (text_end - text) >> 1;
            while (offset-- > 0) {
                index = value % 100;
                *text16-- = kDigits00To99[index];
                value /= 100;
            }
            *text16 = kDigits00To99[value];
            return text_end + 1;
        }
        else if (value >> 10) {
            comparator = k10ToThe[4];
            if (value >= comparator) {
                if (text + 4 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
            }
            else {
                if (text + 4 > text_end) {
                    return nullptr;
                }
            }
            text_end = text + 3;
            index = value % 100;
            value /= 100;
            if (text && 0x1) {
                digits = kDigits00To99[value];
                *(text    ) = (char)digits;
                *(text + 1) = (char)(digits >> 8);
                digits = kDigits00To99[index];
                *(text + 2) = (char)digits;
                *(text + 3) = (char)(digits >> 8);
                return text_end + 1;
            }
            text16 = reinterpret_cast<uint16_t*> (text_end - 1);
            *(text16    ) = kDigits00To99[index];
            *(text16 - 1) = kDigits00To99[value];
            return text_end + 1;
        }
        else if (value >> 7) {
            comparator = k10ToThe[3];
            if (value >= comparator) {
                if (text + 5 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
            } else {
                if (text + 5 > text_end) {
                    return nullptr;
                }
            }
            index = value % 10;
            value /= 10;
            value = kDigits00To99[value];
            *(text    ) = (char)value;
            *(text + 1) = (char)(value >> 8);
            *(text + 2) = '0' + index;
            return text + 3;
        }
        else if (value >> 4) {
            if (value >= 100) {
                if (text + 4 > text_end) {
                    return nullptr;
                }
                *text = '1';
                value = kDigits00To99[value - 100];
                *(text + 1) = (char)value;
                *(text + 2) = (char)(value >> 8);
                return text + 3;
            }
            if (text + 2 > text_end) {
                return nullptr;
            }
            value = kDigits00To99[value];
            *(text    ) = (char)value;
            *(text + 1) = (char)(value >> 8);
            return text + 2;
        }
        else {
            if (value >= 10) {
                if (text + 3 > text_end) {
                    return nullptr;
                }
                text_end  = text;
                *text       = '1';
                *(text + 1) = '0' + (char)(value - 10);
                return text + 2;
            }
            if (text + 2 > text_end) {
                return nullptr;
            }
            *text = '0' + (char)value;
            return text + 1;
        }
    }
    return nullptr;
}
```

---

# 4.1 Benchmarks

The benchmarks consist of a time delta for each number of bits 1-64 and three sets of data. The first is a mix of writing to aligned memory and unaligned memory, followed by the same tests for each bit for both aligned and unaligned memory.

![Script vs Size LUT Benchmarks](https://github.com/kabuki-starship/kabuki-toolkit/wiki/itos_benchmark.png)

For detailed benchmark values, please visit [https://goo.gl/xaj2si](https://goo.gl/xaj2si). For the benchmark code, please visit [https://goo.gl/DBAooi](https://goo.gl/DBAooi).

---

# 4 Conclusion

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

The algorithm has not been tweaked yet but some planned optimizations are as follows:

* Write in CPU word-sized and aligned increments.
* Rearrange order to test different branching configurations for very small numbers.
* Try to optimize some of the paths. and even out the spikes.
* Reduce code size.
* SSE Optimizations
* Speeding up conversion of floating-point numbers to strings using the Grisu algorithms.