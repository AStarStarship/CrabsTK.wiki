# 1 Overview

This paper outlines a method to increase performance of integer-to-string (ItoS) algorithm using a table of min and max values and corresponding string lengths, bit shifting, pointer arithmetic.

## 1.1 Content Table

1.  [Overview](#1-overview)
    1. **Content Table**
    2.  [State of the Art](#12-state-of-the-art)
2.  [Integer-to-String Lengths and Ranges](#2-itos-lengths-and-ranges)

## 1.2 State of the Art

The fastest way to convert from an integer to a string is using modulo 100 arithmetic and a lookup table string of ASCII bytes for numbers 00 through 99.

```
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

The first step in ItoS conversion is to, first pending the integer is signed determine the sign of the number, then second determine the string length using a binary search pattern with base 10 numbers.

```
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

```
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

# 2 ItoS Lengths and Ranges

The first step in any optimization over the In order to To decipher the string length, add one to the exponent. For example +00 is a string length of 1 and +19 is a string length of 20.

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
