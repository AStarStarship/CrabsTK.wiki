# 1 Overview

This paper outlines the fastest possible way to align a pointer to an 8, 16, 32, 64, or other (2*8)^N word width in 5 or less single-cycle instructions. Most pointer alignment algorithms use the modulo instruction which, unbeknownst to most people, takes hundreds of clock cycles and is notorious for introducing bugs in interrupt handlers and real-time systems. This algorithm presented is in little-endian format, and those using big-endian shall be shunned. #FootDown

## 1.1 Content Table

1.  [Overview](#1-overview)
    1. **Content Table**
    2. [Author](#12-author)
    3. [License](#13-license)
    4. [std::align Function](#14-stdalign-function)
2.  [Optimizations](#2-optimizations)
    1. [Proof by Example](#21-proof-by-example)
    2. [Proof by Truth Table](#22-proof-by-truth-table)
3.  [Script Memory Alignment Algorithm](#3-script-memory-alignment-algorithm)
4.  [Conclusion](#4-conclusion)

## 1.2 Author
* [Cale McCollough](https://calemccollough.github.io) <[cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com)>

## 1.3 License

Copyright 2018 (C) [Cale McCollough](mailto:calemccollough@gmail.com). All rights reserved (R).

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License [here](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

## 1.4 std::align Function

The standard way to align pointers in C++ is to use the std::align function defined in header `<memory>`.

```C++
/* Given a pointer ptr to a buffer of size space, returns a pointer aligned by
the specified alignment for size number of bytes and decreases space argument by
the number of bytes used for alignment. The first aligned address is returned.
@return The adjusted value of ptr, or null pointer value if the space provided
is too small.
@param alignment The desired alignment.
@param size      The size of the storage to be aligned.
@param ptr       Pointer to contiguous storage of at least space bytes.
@param space     The size of the buffer in which to operate.

@desc The function modifies the pointer only if it would be possible to fit the
wanted number of bytes aligned by the given alignment into the buffer. If the
buffer is too small, the function does nothing and returns nullptr.

The behavior is undefined if alignment is not a fundamental or extended
alignment value supported by the implementation (until C++17)power of two (since
C++17). */
void* align( std::size_t alignment, std::size_t size, void*& ptr, std::size_t& space )
{
  // try to carve out _Size bytes on boundary _Bound
  size_t _Off = static_cast<size_t>(reinterpret_cast<uintptr_t>(_Ptr) & (_Bound - 1));
  if (_Off != 0) {
    _Off = _Bound - _Off;	// number of bytes to skip
  }
  
  if (_Space < _Off || _Space - _Off < _Size) {
    return (0);
  }
  
  // enough room, update
  _Ptr = static_cast<char *>(_Ptr) + _Off;
  _Space -= _Off;
  return (_Ptr);
}
```

Observations include that in order to align the pointer, the current state of the art algorithm uses a conditional statement comparing the masked off bits to align, which is very slow. The other observation is that you must use the stack in order to adjust pointer and size references, which is slow and likely to be redundant in practice.

# 2 Optimizations

The first step to notice is the effect of adding 1 + (-1) in the 2's compliment, given that each DDR RAM address is 32-bits.

## 2.1 Proof by Example

```
1  := 0b'00000001
-1 := 0b'11111111
0b'11...0 & 0b'1 = 0b'1 = 1
1 + 1 = 2;

Therefore:

0b'00000001 + (0b`11111110 & 0b'1) = 0b'10 = 2

And thus we may conclude that to align 1 + 1 to a 16-bit boundary (i.e. 
2-byte boundary) we must add 1 to the 2's compliment.
```

Now that we've proven the optimization for a 16-bit alignment we can prove by truth table the optimization also applies to 64-bit alignment and all other multiples of 2^(8N), where N is a positive integer.

## 2.2 Proof by Induction by Truth Table

```
Given the truth table for 2 bits:

~00 = 11 => 00 + 11 + 1 = 0x100
~01 = 10 => 01 + 10 + 1 = 0x100
~10 = 01 => 10 + 01 + 1 = 0x100
~11 = 00 => 11 + 00 + 1 = 0x100

Clearly the bit pattern applies identically to 3 bits:

~000 = 111 => 000 + 111 + 1 = 0x1000
~001 = 110 => 001 + 110 + 1 = 0x1000
~010 = 101 => 010 + 101 + 1 = 0x1000
~011 = 100 => 011 + 100 + 1 = 0x1000
~100 = 011 => 100 + 011 + 1 = 0x1000
~101 = 010 => 101 + 010 + 1 = 0x1000
~110 = 001 => 110 + 001 + 1 = 0x1000
~111 = 000 => 111 + 000 + 1 = 0x1000

And clearly it also applies to 4-bits:

~0000 = 1111 => 0000 + 1111 + 1 = 0x10000
~0001 = 1110 => 0001 + 1110 + 1 = 0x10000
~0010 = 1101 => 0010 + 1101 + 1 = 0x10000
~0011 = 1100 => 0011 + 1100 + 1 = 0x10000
~0100 = 1011 => 0100 + 1011 + 1 = 0x10000
~0101 = 1010 => 0101 + 1010 + 1 = 0x10000
~0110 = 1001 => 0110 + 1001 + 1 = 0x10000
~0111 = 1000 => 0111 + 1000 + 1 = 0x10000
~1000 = 0111 => 1000 + 0111 + 1 = 0x10000
~1001 = 0110 => 1001 + 0110 + 1 = 0x10000
~1010 = 0101 => 1010 + 0101 + 1 = 0x10000
~1011 = 0100 => 1011 + 0100 + 1 = 0x10000
~1100 = 0011 => 1100 + 0011 + 1 = 0x10000
~1101 = 0010 => 1101 + 0010 + 1 = 0x10000
~1110 = 0001 => 1110 + 0001 + 1 = 0x10000
~1111 = 0000 => 1111 + 0000 + 1 = 0x10000

Thus we can conclude by induction the pattern holds true for all powers of 2.
```

# 3 Script Memory Alignment Algorithm

```C++
/* Aligns the given pointer to a power of two boundaries.
@return An aligned pointer of typename T.
@brief Algorithm is a 2's compliment trick that works by masking off
the desired number of bits in 2's compliment and adding them to the
pointer.
@param pointer The pointer to align.
@param mask The mask for the LSb of the 
power of 2.
@warning Function does not check if the boundary is a power of 2! */
template <typename T = char>
inline T* AlignUp(void* pointer, uintptr_t mask) {
  uintptr_t value = reinterpret_cast<uintptr_t>(pointer);
  value += (((~value) + 1) & mask;
  return reinterpret_cast<T*>(value);
}
```

---

# 4 Conclusion

The algorithm is based on proven 2's complement math known to be optimally fast because it does not use any multi-cycle instructions. Inverting bits is a single instruction, adding and subtracting one may or may not be an instruction, and so is the AND, making the total cost of the algorithm is 3 to at most 5 instructions depending on the CPU and thus it is not possible to create a much faster algorithm 12.9% to 16.12% depending on if you want to use the strict std::align function or if you would like to pass in the mask rather than the even power of two.
