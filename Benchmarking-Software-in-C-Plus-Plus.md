# 1 Overview

This document outlines how to properly benchmark software using C++11.

## Microsecond Timer

The standard timer built into C is only a second timer. In order to get a good reading you will need to use a finer timer resolution. The C++11 chrono library allows for millisecond and finer grain timing though there is a lot of technical intricacies with x86 CPUs going on in the background. x86 doesn't have a standardized timer besides the second timer so how you get the time is hardware dependent. On ARM CPUs the timer is usually very easy to manipulate is is usually a real microsecond timer. On x86 however you may only get a timer interval that is the same as the operating system update, which is probably just fine for your needs.

```C++
#include <chrono>
using namespace std::chrono;

auto start = high_resolution_clock::now (),
        stop  = high_resolution_clock::now ();
auto delta = duration_cast<milliseconds>
                (stop - start).count ();
```

## Random Numbers

The standard random number generator in C is complete poo. You can actually see the bit pattern move across the bit fields with the clock cycle ticker. If you are testing with random numbers you will not go down all your paths without a true random number generator. Thankfully the C++ folks make the random library.

```C++
#include <random>

std::random_device rd;
std::mt19937_64 eng (rd ());
std::uniform_int_distribution<uint32_t> distr;

uint32_t value = distr (eng);
```

## Nil Measurement

There is a big difference between CPU time and Processor Time. Processor time is the exact number of CPU cycles that software takes while CPU time includes the operating system overhead. Because of this you end to bet a Nil Measurement with a function that has the same setup as your algorithm. It is very important that you do not have any gimmicks that make your software look rosier when it's not.

Below is an example of an integer-to-string algorithm benchmark using the Nil Measurement and sprintf_s as a baseline. Please note that for the Nil Measurement a random number was generated and the error conditions checked.

```C++
char* PrintNil (uint32_t value, char* text, char* text_end) {
    if (!text) {
        return nullptr;
    }
    if (text > text_end) {
        return nullptr;
    }
    return text;
}

start = high_resolution_clock::now ();
for (count = kNumTests; count > 0; --count) {
    value = distr (eng) & value_mask;
    result = PrintNil (value, text, text + kSize);
}
stop = high_resolution_clock::now ();
delta = duration_cast<milliseconds> (stop - start).count ();

char* PrintSprintf (uint32_t value, char* text, char* text_end) {
    char buffer[24];
    if (!text) {
        return nullptr;
    }
    if (text > text_end) {
        return nullptr;
    }
    sprintf_s (buffer, 24, "%u", value);
    return text;
}

start = high_resolution_clock::now ();
for (count = kNumTests; count > 0; --count) {
    value = distr (eng) & value_mask;
    result = PrintNil (value, text, text + kSize);
}
stop = high_resolution_clock::now ();
delta = duration_cast<milliseconds> (stop - start).count ();
```

## Startup and Unit Testing

When your application starts, there is some extra processing that occurs in the background. This will effect your nil reading. You also need to verify that you're algorithms are working so the beginning of the benchmark should run the unit test for the software under benchmark. You cannot however get a good reading while in debug mode so make sure you are in Release Mode. For this reason your unit test should be in a function that is callable from outside of your unit test script.
