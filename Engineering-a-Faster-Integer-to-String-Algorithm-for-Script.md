# 1 Overview

This paper outlines a method to increase performance of integer-to-string (ItoS) algorithm using a table of min and max values and corresponding string lengths, bit shifting, pointer arithmetic.

## 1.1 Content Table

1.  [Overview](#1-overview)
    1. **Content Table**
    2. [State of the Art](#12-state-of-the-art)
2.  [Observations](#2-observations)
    1. [ItoS Ranges](#21-itos-ranges)
    2. [ItoS Lengths](#22-itos-lengths)
    3. [State of the Art Algorithm](#23-state-of-the-art-algorithm)
3.  [Optimizations](#3-optimizations)
    1. [Costless Function Calls](#31-costless-function-calls)
    2. [Signed and Unsigned Handling](#32-signed-and-unsigned-handling)
    3. [Partitioning](#33-partitioning)
    4. [Fast Memory-aligned Unrolled Loop](#34-fast-memory-aligned-unrolled-loop)
4.  [Benchmarks](#4-benchmarks)
5.  [Conclusion](#5-conclusion)

## 1.2 State of the Art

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

Algorithm then follows by a loop that performs modulo 100 arithmetic and another that follows to take care of the remaining value.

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

---

# 2 Observations

The first step in the optimization process is to determine the min and max values and their corresponding string lengths. In order to To decipher the string length, add one to the exponent. For example +00 is a string length of 1 and +19 is a string length of 20. The second 

# 2.1 ItoS Ranges

| #bits |    min   |    max   | #bits |    min   |    max   |
|:-----:|:--------:|:--------:|:-----:|:--------:|:--------:|
|    1  | 0.00E+00 | 1.00E+00 |   33  | 4.29E+09 | 8.59E+09 |
|    2  | 2.00E+00 | 3.00E+00 |   34  | 8.59E+09 | 1.72E+10 |
|    3  | 4.00E+00 | 7.00E+00 |   35  | 1.72E+10 | 3.44E+10 |
|    4  | 8.00E+00 | 1.50E+01 |   36  | 3.44E+10 | 6.87E+10 |
|    5  | 1.60E+01 | 3.10E+01 |   37  | 6.87E+10 | 1.37E+11 |
|    6  | 3.20E+01 | 6.30E+01 |   38  | 1.37E+11 | 2.75E+11 |
|    7  | 6.40E+01 | 1.27E+02 |   39  | 2.75E+11 | 5.50E+11 |
|    8  | 1.28E+02 | 2.55E+02 |   40  | 5.50E+11 | 1.10E+12 |
|    9  | 2.56E+02 | 5.11E+02 |   41  | 1.10E+12 | 2.20E+12 |
|   10  | 5.12E+02 | 1.02E+03 |   42  | 2.20E+12 | 4.40E+12 |
|   11  | 1.02E+03 | 2.05E+03 |   43  | 4.40E+12 | 8.80E+12 |
|   12  | 2.05E+03 | 4.10E+03 |   44  | 8.80E+12 | 1.76E+13 |
|   13  | 4.10E+03 | 8.19E+03 |   45  | 1.76E+13 | 3.52E+13 |
|   14  | 8.19E+03 | 1.64E+04 |   46  | 3.52E+13 | 7.04E+13 |
|   15  | 1.64E+04 | 3.28E+04 |   47  | 7.04E+13 | 1.41E+14 |
|   16  | 3.28E+04 | 6.55E+04 |   48  | 1.41E+14 | 2.81E+14 |
|   17  | 6.55E+04 | 1.31E+05 |   49  | 2.81E+14 | 5.63E+14 |
|   18  | 1.31E+05 | 2.62E+05 |   50  | 5.63E+14 | 1.13E+15 |
|   19  | 2.62E+05 | 5.24E+05 |   51  | 1.13E+15 | 2.25E+15 |
|   20  | 5.24E+05 | 1.05E+06 |   52  | 2.25E+15 | 4.50E+15 |
|   21  | 1.05E+06 | 2.10E+06 |   53  | 4.50E+15 | 9.01E+15 |
|   22  | 2.10E+06 | 4.19E+06 |   54  | 9.01E+15 | 1.80E+16 |
|   23  | 4.19E+06 | 8.39E+06 |   55  | 1.80E+16 | 3.60E+16 |
|   24  | 8.39E+06 | 1.68E+07 |   56  | 3.60E+16 | 7.21E+16 |
|   25  | 1.68E+07 | 3.36E+07 |   57  | 7.21E+16 | 1.44E+17 |
|   26  | 3.36E+07 | 6.71E+07 |   58  | 1.44E+17 | 2.88E+17 |
|   27  | 6.71E+07 | 1.34E+08 |   59  | 2.88E+17 | 5.76E+17 |
|   28  | 1.34E+08 | 2.68E+08 |   60  | 5.76E+17 | 1.15E+18 |
|   29  | 2.68E+08 | 5.37E+08 |   61  | 1.15E+18 | 2.31E+18 |
|   30  | 5.37E+08 | 1.07E+09 |   62  | 2.31E+18 | 4.61E+18 |
|   31  | 1.07E+09 | 2.15E+09 |   63  | 4.61E+18 | 9.22E+18 |
|   32  | 2.15E+09 | 4.29E+09 |   64  | 9.22E+18 | 1.84E+19 |

## 2.2 ItoS Lengths

It may be easier to see string lengths and the optimizations when string lengths are put into group of 16.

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

Some observations include that the string lengths are clustered into groups of 3 and 4 and that the every other cycle the min value is the first edge case and the . Another observation is that the for each cluster, there are cases where the min and max string length differ by one character.

## 2.3 State of the Art Algorithm

The first thing to notice in the State of the Art Algorithm previous described is that it is not portable. It uses a possibly faster 16-bit number copying (i.e. the short) which assumes you have a CPU that support unaligned memory access. Second is the number of nested if statements used to determine the length of the string. Third thing to notice is that the comparisons are done using numbers that must be read from ROM. Fifth to notice is that an additional expensive module operation loop is used after the main module loop. Sixth is that there is only one algorithm with a single unsigned typed.


## 2.4 Optimal Algorithm Characteristics

Some characteristics of an optimized CPU algorithm are:

* Minimizes the number of branching statements.
* Minimizes the use of multiplication, division and modulo except for bit-shifting equivalents.
* Minimizes the reading and writing to and from memory.
* Aligned memory access.
* Faster equivalent CPU instructions be used.
* Utilizes locality of reference flywheel design pattern.
* Algorithm portable to processors with different bit-depths and endianness.
* Algorithm works with any programming language using C.

---

# 4 ItoS Optimizations

Optimizations for 16-bit systems are different than 32-bit systems. Any 16-bit system is going to be memory constrained and will probably not use modulo 100 arithmetic, but will instead use modulo. For this reason the proposed optimizations are for both 32-bit and 64-bit CPUs. The proposed optimizations include are:

1. Provide fast mechanism for error handling and string delimiter.
2. Replace comparing to decimals with bit-shifting and comparing to zero.
3. Ensuring word-aligned memory reading and writing using edge cases.
4. Break 64-bit space up into 3 quadrants and handle strings of length 5 with faster Algorithm.
6. Combine signed and unsigned algorithm using Flywheel function call.
5. Unroll modulo 100 loop with a Flywheel pattern using goto statements and repurposes end of buffer pointer to speed up final conversion for both aligned and unaligned conversion.

The optimization techniques used throughout this section are called the Flywheel Design Pattern.

## 4.1 Costless Calls

One cheap and easy secret to code optimizations is that you must keep the number of parameters down to 3 or less for x86 and 4 or less for ARM. These are called the Costless Parameters because they don't cost anything. Costless function calls may be used to create Flywheel function calls are that you must keep the parameters you wish to keep in the same type and order. If you may change the values so long as you don't push or pop, you must also have the requirement of not having to restore any registers from the function call. If you wish to remove a parameter it must be at the end of the parameter list to avoid requiring a compiler optimization with proprietary behavior.

Flywheel function calls require minimzed locality of reference. The cost of a Flywheel function call the same as an if statement if you're only jumping on the I-cache page and an extra instruction for the previous and next page, but if the target cache page isn't hot it's a huge hit to get from DDR. Luckily when C and C++ compiler compiles code, it compiles it onto a stack of instructions that gets added to with each C function that gets compiled, though this behavior is not guaranteed but an optimizer can make the code contiguous. All you have to do is place the signed function right before the unsigned function as described in Section 4.2.

## 4.2 Signed and Unsigned Handling

Dealing with signed and unsigned ItoS conversions are virtually identical except for the case of negative numbers. Negative numbers are represented in 2's compliment format, which only differs from uncomplement numbers when negative. Multiplication instructions on Intel systems take at least 3 clock cycles along with loading the -1 value to multiply.  It is faster to uncomplement negative integers by inverting the bits and subtracting one. Given this task only needs to happen to negative numbers, we've already setup the required overhead for function call. There are two primary causes of overhead to function calls, parameter order, locality of reference (i.e. how close the code is in memory), and the cost of determining when to branch.

To work with signed numbers there are two options: the first is to use two functions, one for unsigned algorithm described above and a specialized function for signed values that detects the sign bit, inverts the value, and passes the absolute value to the unsigned function using an inline function.

```C++
char* Print (uint64_t value, char* text, char* text_end);

char* Print (int64_t value, char* text, char* text_end) {
    if (text >= text_end) {
        return nullptr
    }
    if (value < 0) {
        *text++ = '-';
        value = ~value + 1;
        return Print ((uint64_t)value, text, text_end);
    }
    return Print ((uint64_t)value, text, text_end);
}
```

Another design choice to note is the use of passing the end of the buffer in, which you shall every time. The benefit of passing the end of the buffer in is that quite often you may be able to use a single-cycle offset or bit-shift operation to pass the size parameter as opposed to forcing developers write it to a variable that may get pushed and popped on and off the stack.

## 4.3 Partitioning

When searching through known values in a binary pattern, it may be faster to clump multiple if statements in the same nested level rather than nesting them. This may be referred to as Binary to Non-Binary (B2NB) Partitioning because of how the algorithm first starts in a binary pattern but then deviates to another pattern that isn't binary. The approach chosen was to partition the table into three quadrants with two nested levels and to use custom cases for strings with 7 bits or less, or values 0 through 127. The means the transition points should be biased about (7 + 19 = 26) and (7 + 19 = 45). Bit 28 is centered around a cluster in Table 2.4 so the next highest up is chosen which is 30. The second pivot point is 47 because bit 45 is again clustered in the middle of a group.

The last optimization in this section is the order of comparison, which the order may be switched to optimize for converting numbers -127 through 127 or [-(2^N)-1, -128] U [128, 2^N-1]. The overhead of finding the size is small compared to the overhead of converting smaller numbers. For this reason the order checked is from biggest to smallest using a left shift.

```C++
if (value >> 46) {          // Largest group.
} else if (value >> 30) {   // Middle group
} else if (!(value << 7)) { // Smallest group.
} else {                    // Small group
}
```

## 4.4 Fast Memory-aligned Unrolled Loop

Almost invariantly, all optimized algorithm that write to memory must have aligned memory. x86 CPUs allow for unaligned memory access but it's slow and other CPUs, such as ARM Cortex-M0, do not allow for unaligned memory access.

### 4.1.a Memory-aligned Reads

The first piece of low hanging free fruit is reading from the look up table. C++ does not guarantee word-alignment of static const strings. A easy solution is to convert the digits 00 through 99 into 16-bit types for 00, 01, .., 99. This consequentially makes the code easier to read and lets the compiler do the bit shift right/left optimization to multiply/divide by 2.

```C++
static const uint16_t kDigits00To99[100] = {
    0x3030, 0x3031, 0x3032, 0x3033, 0x3034, 0x3035,
    0x3036, 0x3037, 0x3038, 0x3039, 0x3130, 0x3131,
    0x3132, 0x3133, 0x3134, 0x3135, 0x3136, 0x3137,
    0x3138, 0x3139, 0x3230, 0x3231, 0x3232, 0x3233,
    0x3234, 0x3235, 0x3236, 0x3237, 0x3238, 0x3239,
    0x3330, 0x3331, 0x3332, 0x3333, 0x3334, 0x3335,
    0x3336, 0x3337, 0x3338, 0x3339, 0x3430, 0x3431,
    0x3432, 0x3433, 0x3434, 0x3435, 0x3436, 0x3437,
    0x3438, 0x3439, 0x3530, 0x3531, 0x3532, 0x3533,
    0x3534, 0x3535, 0x3536, 0x3537, 0x3538, 0x3539,
    0x3630, 0x3631, 0x3632, 0x3633, 0x3634, 0x3635,
    0x3636, 0x3637, 0x3638, 0x3639, 0x3730, 0x3731,
    0x3732, 0x3733, 0x3734, 0x3735, 0x3736, 0x3737,
    0x3738, 0x3739, 0x3830, 0x3831, 0x3832, 0x3833,
    0x3834, 0x3835, 0x3836, 0x3837, 0x3838, 0x3839,
    0x3930, 0x3931, 0x3932, 0x3933, 0x3934, 0x3935,
    0x3936, 0x3937, 0x3938, 0x3939 };
```

### 4.1.b Memory-aligned Writes

As noted from the ItoS Lengths table, there is only one edge case per group of string lengths for if the string is one longer, one . Another exceedingly useful observation is that we require handling edge cases... in other words we have a requirement to memory align the data ASWELL as a need to manually write that nifty char with limited range that aligns our data on all systems. :-) The only hurdle to overcome is handling cases where the value is in the form 10...X. In this case, when you subtract the leading one, you 


### 4.1.c. Fast Exit

The fastest way to exit the loop is when they are in pairs of 2 and memory aligned. As well it is faster to do a for loop to find a single decimal than a modulo instruction followed by divide. For this reason, it is fastest to determine when a string has even or odd alignment when we're in the special cases if statements.

#### Even Loop

```C++
Print4:
digits = value % 100;
value /= 100;
*text16++ = kDigits0To99[digits];

*text16 = kDigits0To99[value];
return text_end + 1;
```
#### Odd Loop

```C++
Print5:
digits = value % 100;
value /= 100;
*text16++ = kDigits0To99[digits];
// Print3:
digits = value % 100;
value /= 100;
*text16++ = kDigits0To99[digits];

*text_end = '0' + (char)value;
return text_end + 1;
```

### 4.1.d Memory Aligning Even and Odd Length Strings

The final missing piece is memory aligning the loop entry. This process may be optimized by noting the minimum and maximum values. It may be easier to see by reorganizing Table 2.1 to show the ranges of the edge cases in the same base.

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

The nice thing about the numbers in this chart is that all of the edge cases randomly have ranges of 5-9 for the min group and 10 through 15 for the max group.. Another nice thing is that we can quickly even in our heads calculate statistical chance of that branch occurring from the Table 4.1.d to optimize for the branch.

Another nice thing is that in some cases we will be able to scan down starting at 10 or up from 11 in the scale in Table 4.1.d to find the Most Significant Decimal (MSD), meaning it will always take less than 50% of the time required, and in some cases take no calculations or very few loop iterations to find the MSD. 

```C++
digits = 5;
text_end = text + 5;
PrintEvenDown:
if (text && 0x1) {
    // Convert Most Significant Decimal (MSD).
    index = '9';
    offset = text_end - text;
    comparator = k10ToThe[offset];
    offset = k10ToThe[offset - 1];
    while (value >= comparator) {
        comparator -= offset;
        --index;
    }
    value -= comparator;
    *text++ = index;

    // Convert Least Significant Decimal (LSD).
    index = value % 10;
    comparator = value % 100;
    value /= 100;
    *text16-- = kDigits00To99[comparator];
    digits -= 2;
}
text16 = reinterpret_cast<uint16_t*> (text_end - 1);
while (digits > 0) {
    index = value % 100;
    value /= 100;
    *text16-- = kDigits00To99[index];
}
*text16 = kDigits00To99[value / 100];
return text_end + 1;```

---

### 4.2 Incomplete Algorithm

```C++
static const uint64_t k10ToThe[20]{
    1,//< 10^0
    10,//< 10^1
    100,//< 10^2
    1000,//< 10^3
    10000,//< 10^4
    100000,//< 10^5
    1000000,//< 10^6
    10000000,//< 10^7
    100000000,//< 10^8
    1000000000,//< 10^9
    10000000000,//< 10^10
    100000000000,//< 10^11
    1000000000000,//< 10^12
    10000000000000,//< 10^13
    100000000000000,//< 10^14
    1000000000000000,//< 10^15
    10000000000000000,//< 10^16
    100000000000000000,//< 10^17
    1000000000000000000,//< 10^18
    10000000000000000000,//< 10^19
};

char* PrintFast (uint64_t value, char* text, char* text_end);

char* Print (int64_t value, char* text, char* text_end) {
    if (!text) {
        return nullptr;
    }
    if (value < 0) {
        *text++ = '-';
        value = ~value + 1; // Uncomplement the negative value.
    }
    return PrintFast (value, text, text_end);
}

char* Print (uint64_t value, char* text, char* text_end) {
    if (!text) {
        return nullptr;
    }
    return PrintFast (value, text, text_end);
}

char* PrintFast (uint64_t value, char* text, char* text_end) {

    static const uint16_t kDigits00To99[100] = {
        0x3030, 0x3031, 0x3032, 0x3033, 0x3034, 0x3035,
        0x3036, 0x3037, 0x3038, 0x3039, 0x3130, 0x3131,
        0x3132, 0x3133, 0x3134, 0x3135, 0x3136, 0x3137,
        0x3138, 0x3139, 0x3230, 0x3231, 0x3232, 0x3233,
        0x3234, 0x3235, 0x3236, 0x3237, 0x3238, 0x3239,
        0x3330, 0x3331, 0x3332, 0x3333, 0x3334, 0x3335,
        0x3336, 0x3337, 0x3338, 0x3339, 0x3430, 0x3431,
        0x3432, 0x3433, 0x3434, 0x3435, 0x3436, 0x3437,
        0x3438, 0x3439, 0x3530, 0x3531, 0x3532, 0x3533,
        0x3534, 0x3535, 0x3536, 0x3537, 0x3538, 0x3539,
        0x3630, 0x3631, 0x3632, 0x3633, 0x3634, 0x3635,
        0x3636, 0x3637, 0x3638, 0x3639, 0x3730, 0x3731,
        0x3732, 0x3733, 0x3734, 0x3735, 0x3736, 0x3737,
        0x3738, 0x3739, 0x3830, 0x3831, 0x3832, 0x3833,
        0x3834, 0x3835, 0x3836, 0x3837, 0x3838, 0x3839,
        0x3930, 0x3931, 0x3932, 0x3933, 0x3934, 0x3935,
        0x3936, 0x3937, 0x3938, 0x3939 };

    uint16_t  * text16 = nullptr;
    char        count;
    uint64_t    comparator,
                offset;
    if (!(value >> 14)) {
        if (!(value >> 4)) {
            PRINT ("Length 1 or 2")
            if (value >= 10) {
                if (text + 3 > text_end) {
                    return nullptr;
                }
                PRINT ("Length 2")
                *text       = '1';
                *(text + 1) = '0' + (char)(value - 10);
                return text + 2;
            }
            PRINT ("Length 1")
            if (text + 2 > text_end) {
                return nullptr;
            }
            *text = '0' + (char)value;
            return text + 1;
        }
        else if (!(value >> 7)) { // Length 2 or 3    min:6.40E+01 | max:12.7E+01
            PRINT ("Length 2 or 3")
            if (value >= 100) { //Length:3
                PRINT ("Length 3")
                if (text + 4 > text_end) {
                    return nullptr;
                }
                *text = '1';
                value = kDigits00To99[value - 100];
                *(text + 1) = (char)(value >> 8);
                *(text + 2) = (char)value;
                return text + 3;
            }
            PRINT ("Went down here")
            // Length:2
            if (text + 3 > text_end) {
                return nullptr;
            }
            value = kDigits00To99[value];
            *text = (char)(value >> 8);
            *(text + 1) = (char)value;
            return text + 2;
        }
        else if (!(value >> 10)) { // Range min:5.12E+02 | max:10.2E+02
            PRINT ("Length 3 or 4")
            comparator = k10ToThe[3];
            if (value >= comparator) { // Length:4
                PRINT ("Length:4")
                if (text + 5 > text_end) {
                    return nullptr;
                }
                text_end = text + 4;
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 3;
                WriteZeros:
                    for (; count > 0; --count) {
                        *text++ = '0';
                    }
                    return text;
                }
                PRINT2 ("value -= comparator : ", value)
            }
            else {
                // Length:3
                if (text + 4 > text_end) {
                    offset = 100;
                    return nullptr;
                }
                text_end = text + 3;
            }
            Print3:
            offset = 100;
            PRINT (value);
            for (count = 9; count > 0; --count) {
                comparator -= offset;
                if (value >= comparator) {
                    *text = '0' + count;
                    value -= comparator;
                    offset = kDigits00To99[value];
                    *(text + 1) = (char)offset;
                    *(text + 2) = (char)(offset >> 8);
                    return text_end + 1;
                }
            }
            return nullptr;
        }
        else { // if (value >> 14) { // Range min:8.19E+03 | max:16.4E+03
            PRINT ("Length 4 or 5")
            comparator = k10ToThe[4];
            if (value >= comparator) { // Length:5
                PRINT ("Length:5")
                    if (text + 6 > text_end) {
                        return nullptr;
                    }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    PRINT ("Writing zeros");
                    count = 4;
                    goto WriteZeros;
                }
                text_end = text + 5;
                if (text && 0x1) {
                    goto Print4;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print4Or5;
            }
            // Length:4
            PRINT ("Length:4")
            if (text + 5 > text_end) {
                return nullptr;
            }
            text_end = text + 4;
            if (text && 0x1) {
                Print4:
                offset = k10ToThe[2];
                for (count = '9'; count > '0'; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = count;
                        value -= comparator;
                        if (!value) {
                            count = 3;
                            goto WriteZeros;
                        }
                        text16 = reinterpret_cast<uint16_t*> (text);
                        *text16 = kDigits00To99[value];
                        return text_end + 1;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print4Or5;
        }
    }
    if (value >> 39) {
        if (!(value >> 40)) { // Range min:5.50E+11 | max:11.0E+11
            // else length is 12 or 13
            PRINT ("Length 12 or 13")
                comparator = k10ToThe[12];
            if (value >= comparator) { // Length:13
                PRINT ("Length:13")
                    if (text + 14 > text_end) {
                        return nullptr;
                    }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 12;
                    goto WriteZeros;
                }
                text_end = text + 13;
                if (text && 0x1) {
                    goto Print12;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print12Or13;
            }
            if (text + 13 > text_end) {
                return nullptr;
            }
            text_end = text + 12;
            // Length:12
            PRINT ("Length:12")
                if (text && 0x1) {
                Print12:
                    offset = k10ToThe[11];
                    for (count = 9; count > 0; --count) {
                        comparator -= offset;
                        if (value >= comparator) {
                            *text++ = '0' + count;
                            value -= comparator;
                            if (!value) {
                                count = 11;
                                goto WriteZeros;
                            }
                            text16 = reinterpret_cast<uint16_t*> (text);
                            goto Print10Or11;
                        }
                    }
                }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print16Or17;
        }
        else if (!(value >> 44)) { // Length 13 or 14   8.80E+12 | 17.6E+12
            PRINT ("Length 13 or 14")
                comparator = k10ToThe[13];
            if (value >= comparator) { // Length:14
                PRINT ("Length:14")
                if (text + 15 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 13;
                    goto WriteZeros;
                }
                text_end = text + 14;
                if (text && 0x1) {
                    goto Print13;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print14Or15;
            }
            if (text + 13 > text_end) {
                return nullptr;
            }
            text_end = text + 14;
            // Length:13
            PRINT ("Length:13")
                if (text && 0x1) {
                Print13:
                    offset = k10ToThe[12];
                    for (count = 9; count > 0; --count) {
                        comparator -= offset;
                        if (value >= comparator) {
                            *text++ = '0' + count;
                            value -= comparator;
                            if (!value) {
                                count = 12;
                                goto WriteZeros;
                            }
                            text16 = reinterpret_cast<uint16_t*> (text);
                            goto Print12Or13;
                        }
                    }
                }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print12Or13;
        }
        else if (!(value >> 47)) { // Length 14 or 15    min:7.04E+13 | max:14.1E+13
            PRINT ("Length 15 or 15")
                comparator = k10ToThe[14];
            if (value >= comparator) { // Length:15
                if (text + 15 > text_end) {
                    return nullptr;
                }
                *text++ = '1'; // Printing 14
                value -= comparator;
                if (!value) {
                    count = 14;
                    goto WriteZeros;
                }
                text_end = text + 14;
                if (text && 0x1) {
                    goto Print14;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print14Or15;
            }
            if (text + 15 > text_end) {
                return nullptr;
            }
            text_end = text + 14;
            // Length:14
            PRINT ("Length:14")
                if (text && 0x1) {
                Print14:
                    offset = k10ToThe[13];
                    for (count = 9; count > 0; --count) {
                        comparator -= offset;
                        if (value >= comparator) {
                            *text++ = '0' + count;
                            value -= comparator;
                            if (!value) {
                                count = 13;
                                goto WriteZeros;
                            }
                            text16 = reinterpret_cast<uint16_t*> (text);
                            goto Print14Or15;
                        }
                    }
                }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print14Or15;
        }
        else if (!(value >> 50)) { // Length 15 or 16   min:5.63E+14 | max:11.3E+14
            PRINT ("Length 15 or 16")
                comparator = k10ToThe[15];
            if (value >= comparator) { // Length:16
                PRINT ("Length:16")
                    if (text + 17 > text_end) {
                        return nullptr;
                    }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 15;
                    goto WriteZeros;
                }
                text_end = text + 16;
                if (text && 0x1) {
                    goto Print15;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print14Or15;
            }
            // Length 14
            if (text + 16 > text_end) {
                return nullptr;
            }
            text_end = text + 15;
            // Length:15
            PRINT ("Length:15")
                if (text && 0x1) {
                Print15:
                    offset = k10ToThe[14];
                    for (count = 9; count > 0; --count) {
                        comparator -= offset;
                        if (value >= comparator) {
                            *text++ = '0' + count;
                            value -= comparator;
                            if (!value) {
                                count = 14;
                                goto WriteZeros;
                            }
                            text16 = reinterpret_cast<uint16_t*> (text);
                            goto Print14Or15;
                        }
                    }
                }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print16Or17;
        }
        else if (!(value >> 54)) { // Length 16 or 17   min:9.01E+15 | max:18.0E+15
            PRINT ("Length 16 or 17")
            comparator = k10ToThe[16];
            if (value >= comparator) { // Length:17
                PRINT ("Length:17")
                if (text + 18 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 16;
                    goto WriteZeros;
                }
                text_end = text + 16;
                if (text && 0x1) { // Printing 16
                    goto Print16;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print16Or17;
            }
            // else Length:16
            PRINT ("Length:16")
            if (text + 17 > text_end) {
                return nullptr;
            }
            text_end = text + 16;
            *text++ = '9';
            value -= comparator - k10ToThe[15];
            if (text && 0x1) {
                Print16:
                offset = k10ToThe[14];
                for (count = 9; count > 0; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = '0' + count;
                        value -= comparator;
                        if (!value) {
                            count = 15;
                            goto WriteZeros;
                        }
                        text16 = reinterpret_cast<uint16_t*> (text);
                        goto Print14Or15;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print18Or19;
        }
        else if (!(value >> 57)) { // Range min:7.21E+16 | max:14.4E+16
            PRINT ("Length 17 or 18")
                comparator = k10ToThe[17];
            if (value >= comparator) { // Length:18
                PRINT ("Length:18")
                    if (text + 19 > text_end) {
                        return nullptr;
                    }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 17;
                    goto WriteZeros;
                }
                text_end = text + 18;
                if (text && 0x1) {
                    goto Print17;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print18Or19;
            }
            // Length:17
            PRINT ("Length:17")
                if (text + 18 > text_end) {
                    return nullptr;
                }
            if (text && 0x1) {
            Print17:
                offset = k10ToThe[16];
                for (count = 9; count > 0; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = '0' + count;
                        value -= comparator;
                        if (!value) {
                            count = 17;
                            goto WriteZeros;
                        }
                        text16 = reinterpret_cast<uint16_t*> (text);
                        goto Print16Or17;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print16Or17;
        }
        else if (!(value >> 60)) {  // Length 18 or 19    min:5.76E+17 | max:11.5E+17
            PRINT ("Length 18 or 19")
                comparator = k10ToThe[18];
            if (value >= comparator) { // Length:19
                PRINT ("Length:19")
                    if (text + 20 > text_end) {
                        return nullptr;
                    }
                text_end = text + 19;
                *text++ = '1'; // Printing 18
                value -= comparator;
                if (!value) {
                    count = 18;
                    goto WriteZeros;
                }
                if (text && 0x1) {
                    goto Print18;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print18Or19;
            }
            if (text + 18 > text_end) {
                return nullptr;
            }
            text_end = text + 19;
            // Length:18
            PRINT ("Length:18")
                if (text && 0x1) {
                Print18:
                    offset = k10ToThe[17];
                    for (count = 9; count > 0; --count) {
                        comparator -= offset;
                        if (value >= comparator) {
                            *text++ = '0' + count;
                            value -= comparator;
                            if (!value) {
                                count = 18;
                                goto WriteZeros;
                            }
                            text16 = reinterpret_cast<uint16_t*> (text);
                            goto Print16Or17;
                        }
                    }
                }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print16Or17;
        }
        else { // if (value >> 63) { // Range min:9.22E+18 | max:18.4E+18
            PRINT ("Length 19 or 20")
                comparator = k10ToThe[19];
            if (value >= comparator) { // Length 20
                PRINT ("Length:20")
                    if (text + 20 > text_end) {
                        return nullptr;
                    }
                text_end = text + 19;
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 19;
                    goto WriteZeros;
                }
                PRINT ("$&#()$&@#*$&@)*#$&@()#")
                if (text && 0x1) {
                    goto Print19;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print18Or19;
            }
            // length:19
            PRINT ("Length:19")
                if (text + 19 > text_end) {
                    return nullptr;
                }
            text_end = text + 18;
            *text++ = '9';
            value -= comparator - k10ToThe[18];
            if (text && 0x1) {
            Print19:
                offset = k10ToThe[17];
                for (count = 9; count > 0; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = '0' + count;
                        value -= comparator;
                        text16 = reinterpret_cast<uint16_t*> (text);
                        goto Print18Or19;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print18Or19;
        }
    }
    else {
        if (!(value >> 17)) { // Range min:6.55E+04 | max:13.1E+04
            PRINT ("Length 5 or 6")
            comparator = k10ToThe[5];
            if (value >= comparator) { // Length:6
                PRINT ("Length:6")
                if (text + 7 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 5;
                    goto WriteZeros;
                }
                text_end = text + 6;
                if (text && 0x1) {
                    goto Print5;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print4Or5;
            }
            if (text + 5 > text_end) {
                return nullptr;
            }
            text_end = text + 4;
            // Length:5
            PRINT ("Length:5")
            if (text && 0x1) {
                Print5:
                offset = k10ToThe[4];
                for (count = '9'; count > '0'; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = count;
                        value -= comparator;
                        if (!value) {
                            count = 3;
                            goto WriteZeros;
                        }
                        text16 = reinterpret_cast<uint16_t*> (text);
                        *text16 = kDigits00To99[value];
                        return text_end + 1;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print6Or7;
        }
        else if (!(value >> 20)) { //  Range min:5.24E+05 | max:10.5E+05
            PRINT ("Length 6 or 7")
            comparator = k10ToThe[6];
            if (value >= comparator) {
                PRINT ("Length:7")
                if (text + 9 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 6;
                    goto WriteZeros;
                }
                text_end = text + 8;
                if (text && 0x1) {
                    goto Print6;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print10Or11;
            }
            // Length:5
            PRINT ("Length:6")
            if (text && 0x1) {
            Print6:
                offset = k10ToThe[11];
                for (count = 9; count > 0; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = '0' + count;
                        value -= comparator;
                        if (!value) {
                            count = 6;
                            goto WriteZeros;
                        }
                        text16 = reinterpret_cast<uint16_t*> (text);
                        goto Print4Or5;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print4Or5;
        }
        else if (!(value >> 24)) { // Length 7 or 8    min:8.39E+06 | 16.8E+06
            PRINT ("Length 7 or 8")
                comparator = k10ToThe[7];
            if (value >= comparator) {
                PRINT ("Length:8")
                    if (text + 15 > text_end) {
                        return nullptr;
                    }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 7;
                    goto WriteZeros;
                }
                text_end = text + 9;
                if (text && 0x1) {
                    goto Print7;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print8Or9;
            }
            PRINT ("Length:7")
                if (text + 9 > text_end) {
                    return nullptr;
                }
            text_end = text + 8;
            if (text && 0x1) {
            Print7:
                offset = k10ToThe[7];
                for (count = 9; count > 0; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = '0' + count;
                        value -= comparator;
                        if (!value) {
                            count = 7;
                            goto WriteZeros;
                        }
                        text16 = reinterpret_cast<uint16_t*> (text);
                        goto Print6Or7;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print8Or9;
        }
        else if (!(value >> 27)) { // Range min:6.71E+07 | 13.4E+07
            PRINT ("Length 8 or 9")
                comparator = k10ToThe[8];
            if (value >= comparator) { // Length:10
                PRINT ("Length:9")
                    if (text + 11 > text_end) {
                        return nullptr;
                    }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 8;
                    goto WriteZeros;
                }
                text_end = text + 10;
                if (text && 0x1) {
                    goto Print9;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print10Or11;
            }
            // Length:9
            PRINT ("Length:8")
                if (text + 10 > text_end) {
                    return nullptr;
                }
            text_end = text + 9;
            if (text && 0x1) {
            Print8:
                offset = k10ToThe[8];
                for (count = 9; count > 0; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = '0' + count;
                        value -= comparator;
                        if (!value) {
                            count = 8;
                            goto WriteZeros;
                        }
                        text16 = reinterpret_cast<uint16_t*> (text);
                        goto Print8Or9;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print8Or9;
        } 
        else if (!(value >> 30)) { // Range  min:5.37E+08 | max:10.7E+08
            PRINT ("Length 9 or 10")
                comparator = k10ToThe[9];
            if (value >= comparator) { // Length:10
                PRINT ("Length:10")
                if (text + 11 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 9;
                    goto WriteZeros;
                }
                text_end = text + 10;
                if (text && 0x1) {
                    goto Print9;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print10Or11;
            }
            // Length:9
            PRINT ("Length:8")
            if (text + 10 > text_end) {
                return nullptr;
            }
            text_end = text + 9;
            if (text && 0x1) {
            Print9:
                offset = k10ToThe[8];
                for (count = 9; count > 0; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = '0' + count;
                        value -= comparator;
                        if (!value) {
                            count = 7;
                            goto WriteZeros;
                        }
                        text16 = reinterpret_cast<uint16_t*> (text);
                        goto Print8Or9;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print8Or9;
        } 
        else if (!(value >> 34)) { // min:8.59E+09 | max:17.2E+09
            PRINT ("Length 10 or 11")
                comparator = k10ToThe[10];
            if (value >= comparator) { // Length:11
                PRINT ("Length:11")
                if (text + 12 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                if (!value) {
                    count = 10;
                    goto WriteZeros;
                }
                text_end = text + 10;
                if (text && 0x1) {
                    goto Print10;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print10Or11;
            }
            // Length:10
            PRINT ("Length:10")
            if (text + 11 > text_end) {
                return nullptr;
            }
            text_end = text + 10;
            if (text && 0x1) {
                Print10:
                offset = k10ToThe[9];
                for (count = 9; count > 0; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = '0' + count;
                        value -= comparator;
                        if (!value) {
                            count = 9;
                            goto WriteZeros;
                        }
                        text16 = reinterpret_cast<uint16_t*> (text);
                        goto Print8Or9;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print10Or11;
        }
        else {  //if (value >> 36) { // Length 11 or 12   6.87E+10 | 13.7E+10
            PRINT ("Length 11 or 12")
            comparator = k10ToThe[11];
            if (value >= comparator) { // Length:12
                PRINT ("Length:12")
                if (text + 13 > text_end) {
                    return nullptr;
                }
                *text++ = '1';
                value -= comparator;
                PRINT2 ("comparator:", comparator)
                if (!value) {
                    count = 11;
                    goto WriteZeros;
                }
                PRINT ("Problems here")
                text_end = text + 12;
                if (text && 0x1) {
                    goto Print11;
                }
                text16 = reinterpret_cast<uint16_t*> (text);
                goto Print10Or11;
            }
            // Length:11
            PRINT ("Length:11")
            if (text && 0x1) {
                Print11:
                offset = k10ToThe[10];
                for (count = 9; count > 0; --count) {
                    comparator -= offset;
                    if (value >= comparator) {
                        *text++ = '0' + count;
                        value -= comparator;
                        if (!value) {
                            count = 10;
                            goto WriteZeros;
                        }
                        text16 = reinterpret_cast<uint16_t*> (text);
                        goto Print10Or11;
                    }
                }
            }
            text16 = reinterpret_cast<uint16_t*> (text);
            goto Print10Or11;
        }
    }
    PRINT ("ERROR: failed to go through a path!")
    Print18Or19:
    comparator = value % 100;
    value /= 100;
        *text16++ = kDigits00To99[comparator];

    Print16Or17:
    comparator = value % 100;
    value /= 100;
    *text16++ = kDigits00To99[comparator];

    Print14Or15:
    comparator = value % 100;
    value /= 100;
    *text16++ = kDigits00To99[comparator];

    Print12Or13:
    comparator = value % 100;
    value /= 100;
    *text16++ = kDigits00To99[comparator];

    Print10Or11:
    comparator = value % 100;
    value /= 100;
    *text16++ = kDigits00To99[comparator];

    Print8Or9:
    comparator = value % 100;
    value /= 100;
    *text16++ = kDigits00To99[comparator];

    Print6Or7:
    comparator = value % 100;
    value /= 100;
    *text16++ = kDigits00To99[comparator];

    Print4Or5:
    comparator = value % 100;
    value /= 100;
    *text16++ = kDigits00To99[comparator];
    
    if (text_end && 0x1) {
        comparator = value % 100;
        value /= 100;
        *text16++ = kDigits00To99[comparator];
        *text_end = '0' + (char)value;
        return text_end + 1;
    }
    // Print2
    *text16++ = kDigits00To99[comparator];
    return text_end + 1;
}
```

---

# 4 Benchmarks

---

# 5 Conclusion


