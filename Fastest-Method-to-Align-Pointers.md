# 1 Overview

This paper outlines the fastest possible way to align a pointer to any power of 2 boundaries with 7 single-cycle instructions on x86. There are two methods to perform the alignment, both using the same concept on different halves of the equation, but one is faster for all situations and hence may be preferred. Most pointer alignment algorithms use the modulo instruction which, unbeknownst to most people, takes hundreds of clock cycles and is notorious for introducing bugs in interrupt handlers and real-time systems. This algorithm presented is in little-endian format, and those using big-endian shall be shunned. #FootDown

## 1.1 Content Table

1.  [Overview](#1-overview)
    1. **Content Table**
    2. [Author](#12-author)
    3. [License](#13-license)
    4. [The Wrong Ways](#14-the-wrong-ways)
2.  [Algorithms](#2-algorihm)
    1. [Negative Offset Method](#21-negative-offset-method)
    2. [Negative Mask Method](#22-negative-mask-method)
3.  [Script Memory Alignment Algorithm](#3-script-memory-alignment-algorithm)
4.  [Conclusion](#4-conclusion)

## 1.2 Author
* [Cale McCollough](https://calemccollough.github.io) <[cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com)>
* [An unkown GCC Contributor.](https://gcc.gnu.org/)

## 1.3 License

Copyright 2018 (C) [Cale McCollough](mailto:calemccollough@gmail.com). All rights reserved (R).

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License [here](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

## 1.4 std::align

The most commonly used method to align pointers in C++ is std::align. For the purpose of this paper we're just going to focus on the two most common implementations, GCC and Visual-C++ as of 8/18/2018.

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
void* align( std::size_t alignment, std::size_t size, void*& ptr, std::size_t& space)
```
### 1.4.a Visual C++ 2018 Implementation

```C++
void* align( std::size_t alignment, std::size_t size, void*& ptr, std::size_t& space) 
_NOEXCEPT {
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

### 1.4.b GCC Implementation

```C++
inline void* align(size_t __align, size_t __size, void*& __ptr, size_t& __space) 
noexcept {
  const auto __intptr = reinterpret_cast<uintptr_t>(__ptr);
  const auto __aligned = (__intptr - 1u + __align) & -__align;
  const auto __diff = __aligned - __intptr;
  if ((__size + __diff) > __space)
    return nullptr;
  else
    {
      __space -= __diff;
      return __ptr = reinterpret_cast<void*>(__aligned);
    }
}
```

#### Observations

The magic line in this algorithm is `const auto __aligned = (__intptr + __align - 1u) & -__align;`. So what exactly does this do?

First, let's start with 2's complement conversion. In everyone's computer, they handle signed numbers by converting to 2's complement by inverting the bits and adding 1 if it's negative. `-__align` then becomes `(~__align)+1)`, and align will be an even power of 2, which has a single bit asserted, so inverting the bits and adding 1 will turn `0b'00010000` into `0b'11110000`, which is the inverse mask for the Least Significant bits to align.

The second piece to unpack is the `(__intptr + __align - 1u)` portion. All this is doing is by subtracting one from the __align, which is an even power of 2, we're guaranteeing that we assert the __align bit is guaranteed to be 1 unless `(__intptr % __align) == 0`; which is pretty clever.

# 2 Optimization

There isn't much to optimize, but we our optimization will come from not throwing the baby out with the bathwater, so to speak. Instead, since we have to check to see if we have enough memory to align the pointer without overflowing, we need to find an offset to add to the pointer to align it.

## 2.1 Proof by Induction by Truth Table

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

# 3 Kabuki Memory Alignment Algorithm

```C++
/* Aligns the given pointer to a power of two boundaries.
@return An aligned pointer of typename T.
@brief Algorithm is a 2's compliment trick that works by masking off
the desired number of bits in 2's compliment and adding them to the
pointer.
@param pointer The pointer to align.
@param boundary_byte_count The boundary byte count that must be an even
power of 2.
@warning Function does not check if the boundary is a power of 2! */
template <typename T = char>
inline T* AlignUp(void* pointer, uintptr_t boundary_byte_count) {
  uintptr_t value = reinterpret_cast<uintptr_t>(pointer);
  value += ((~value + 1) & (boundary_byte_count - 1);
  return reinterpret_cast<T*>(value);
}
```

## 3.1 std::align Kabuki Toolkit Implementation

```C++
inline void* align_kabuki(size_t align, size_t size, void*& ptr,
                          size_t& space) noexcept {
  intptr_t int_ptr = reinterpret_cast<intptr_t>(ptr),
           offset = (-int_ptr) & align--;
  if ((size + offset) > space) return nullptr;
  intptr_t aligned = int_ptr + offset;
  space -= offset;
  return ptr = reinterpret_cast<void*>(aligned);
}
```

## 3.2 GCC vs Kabuki Toolkit x86 Disassembly

### 3.2.a GCC Implementation(Slightly Modified)

```C++
inline void* align_gcc(size_t align, size_t size, void*& ptr,
                       size_t& space) noexcept {
  // Begin GCC Implementation
  intptr_t int_ptr = reinterpret_cast<intptr_t>(ptr),
           signed_align = ((intptr_t)align),
           aligned = (int_ptr + signed_align - 1) & -signed_align,
           diff = aligned - int_ptr;
  if ((size + diff) > space) return nullptr;
  space -= diff;
  return reinterpret_cast<void*>(aligned);
  // End GCC Implementation
}
```

#### Disassembly

```C++
  // Begin GCC Implementation
  intptr_t int_ptr = reinterpret_cast<intptr_t>(ptr),
00007FF6A4D01807  mov         rax,qword ptr [ptr]  
00007FF6A4D0180E  mov         rax,qword ptr [rax]  
00007FF6A4D01811  mov         qword ptr [int_ptr],rax  
           signed_align = ((intptr_t)align),
00007FF6A4D01815  mov         rax,qword ptr [align]  
00007FF6A4D0181C  mov         qword ptr [signed_align],rax  
           aligned = (int_ptr + signed_align - 1) & -signed_align,
00007FF6A4D01820  mov         rax,qword ptr [int_ptr]  
00007FF6A4D01824  mov         rcx,qword ptr [signed_align]  
00007FF6A4D01828  lea         rax,[rax+rcx-1]  
00007FF6A4D0182D  mov         rcx,qword ptr [signed_align]  
00007FF6A4D01831  neg         rcx  
00007FF6A4D01834  and         rax,rcx  
00007FF6A4D01837  mov         qword ptr [aligned],rax  
           diff = aligned - int_ptr;
00007FF6A4D0183B  mov         rax,qword ptr [int_ptr]  
00007FF6A4D0183F  mov         rcx,qword ptr [aligned]  
00007FF6A4D01843  sub         rcx,rax  
00007FF6A4D01846  mov         rax,rcx  
00007FF6A4D01849  mov         qword ptr [diff],rax  
  if ((size + diff) > space) return nullptr;
00007FF6A4D0184D  mov         rax,qword ptr [diff]  
00007FF6A4D01851  mov         rcx,qword ptr [size]  
00007FF6A4D01858  add         rcx,rax  
00007FF6A4D0185B  mov         rax,rcx  
00007FF6A4D0185E  mov         rcx,qword ptr [space]  
00007FF6A4D01865  cmp         rax,qword ptr [rcx]  
00007FF6A4D01868  jbe         align_gcc+9Eh (07FF6A4D0186Eh)  
00007FF6A4D0186A  xor         eax,eax  
00007FF6A4D0186C  jmp         align_gcc+0BDh (07FF6A4D0188Dh)  
  space -= diff;
00007FF6A4D0186E  mov         rax,qword ptr [space]  
00007FF6A4D01875  mov         rcx,qword ptr [diff]  
00007FF6A4D01879  mov         rax,qword ptr [rax]  
00007FF6A4D0187C  sub         rax,rcx  
00007FF6A4D0187F  mov         rcx,qword ptr [space]  
00007FF6A4D01886  mov         qword ptr [rcx],rax  
  return reinterpret_cast<void*>(aligned);
00007FF6A4D01889  mov         rax,qword ptr [aligned]  
  // End GCC Implementation
```

#### Total: 33 Instructions

### 3.2.b Kabuki Toolkit Version

```C++
inline void* align_kabuki(size_t align, size_t size, void*& ptr,
                          size_t& space) noexcept {
  // Begin Kabuki Toolkit Implementation
  intptr_t int_ptr = reinterpret_cast<intptr_t>(ptr),
           offset = (-int_ptr) & (--align);
  if ((space -= offset) < size) {
    space += offset;
    return nullptr;
  }
  return reinterpret_cast<void*>(int_ptr + offset);
  // End Kabuki Toolkit Implementation
}
```

#### Disassembly

```C++
  // Begin Kabuki Toolkit Implementation
  intptr_t int_ptr = reinterpret_cast<intptr_t>(ptr),
00007FF7942E1907  mov         rax,qword ptr [ptr]  
00007FF7942E190E  mov         rax,qword ptr [rax]  
00007FF7942E1911  mov         qword ptr [int_ptr],rax  
           offset = (-int_ptr) & (--align);
00007FF7942E1915  mov         rax,qword ptr [align]  
00007FF7942E191C  dec         rax  
00007FF7942E191F  mov         qword ptr [align],rax  
00007FF7942E1926  mov         rax,qword ptr [int_ptr]  
00007FF7942E192A  neg         rax  
00007FF7942E192D  and         rax,qword ptr [align]  
00007FF7942E1934  mov         qword ptr [offset],rax  
  if ((space -= offset) < size) {
00007FF7942E1938  mov         rax,qword ptr [space]  
00007FF7942E193F  mov         rcx,qword ptr [offset]  
00007FF7942E1943  mov         rax,qword ptr [rax]  
00007FF7942E1946  sub         rax,rcx  
00007FF7942E1949  mov         rcx,qword ptr [space]  
00007FF7942E1950  mov         qword ptr [rcx],rax  
00007FF7942E1953  mov         rax,qword ptr [space]  
00007FF7942E195A  mov         rcx,qword ptr [size]  
00007FF7942E1961  cmp         qword ptr [rax],rcx  
00007FF7942E1964  jae         align_kabuki+0B2h (07FF7942E1982h)  
    space += offset;
00007FF7942E1966  mov         rax,qword ptr [space]  
00007FF7942E196D  mov         rax,qword ptr [rax]  
00007FF7942E1970  add         rax,qword ptr [offset]  
00007FF7942E1974  mov         rcx,qword ptr [space]  
00007FF7942E197B  mov         qword ptr [rcx],rax  
    return nullptr;
00007FF7942E197E  xor         eax,eax  
00007FF7942E1980  jmp         align_kabuki+0C0h (07FF7942E1990h)  
  }
  return reinterpret_cast<void*>(int_ptr + offset);
00007FF7942E1982  mov         rax,qword ptr [offset]  
00007FF7942E1986  mov         rcx,qword ptr [int_ptr]  
00007FF7942E198A  add         rcx,rax  
00007FF7942E198D  mov         rax,rcx  
  // End Kabuki Toolkit Implementation
```

#### Total: 24 Instructions

---

# 4 Conclusion

GCC had a similar algorithm already implemented so this is just a small incremental improvement, but the Kabuki Toolkit implementation is 27.27% faster using the same number of instructions so it's a very welcome optimization. In the case that the alignment causes an overflow situation, the algorithm has the same number of instructions, but it is assumed this is going to be a rare situation. The algorithm presented is based on proven 2's complement math known to be optimally fast as GCC implementation because it does not use any multi-cycle instructions so the state reasons make the Kabuki Toolkit implmentation more suitable for general-purpose computing than the GCC algorithm. 
