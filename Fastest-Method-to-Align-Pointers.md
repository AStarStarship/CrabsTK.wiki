# 1 Overview

This paper outlines the fastest possible way to align a pointer to a 8, 16, 32, 64, or other (2*8)^N word width. The method uses 2's complement math and a truth table to prove that by inverting the pointer value bits, adding one, and masking off the (2^N)-1 LSb, where n is the number of bytes of size desired to align to, the value then becomes an offset you may add to the pointer to align it.

## 1.1 Content Table

1.  [Overview](#1-overview)
    1. **Content Table**
    2. [Author](#11-author)
    3. [License](#12-license)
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

# 2 Optimizations

The first step to notice is the effect of adding 1 + (-1) in the 2's compliment.

## 2.1 Proof by Example

```
1  := 0b'00000001
-1 := 0b'11111111
1 + 1 = 0;

0b'00000001 + 0b`11111110 = 0b'10 = 2

Conclusion: To align 1 + 1 to a 16-bit boundary we must add 1 to the 2's compliment.
```

Now that we've proven the optimization for a 16-bit alignment we can prove by truth table the optimization also applies to 64-bit alignment and all other multiples of 2^(8N), where N is a positive integer.

## 2.2 Proof by Truth Table

```
~000 = 111 => 000 + 111 + 1 = 0x1000
~001 = 110 => 001 + 110 + 1 = 0x1000
~010 = 101 => 010 + 101 + 1 = 0x1000
~011 = 100 => 011 + 100 + 1 = 0x1000
~100 = 011 => 100 + 011 + 1 = 0x1000
~101 = 010 => 101 + 010 + 1 = 0x1000
~110 = 001 => 110 + 001 + 1 = 0x1000
~111 = 000 => 111 + 000 + 1 = 0x1000
```

# 3 Script Memory Alignment Algorithm

```C++
/** Returns the number of bytes to add to align the pointer to a boundary.
    @author Algorithm by Cale McCollough (as far as I know).
    @param  ptr The address to align.
    @return The offset to add to the ptr to word align it. */
template<typename T>
inline uintptr_t MemoryAlignOffset (const void* ptr) {
    return ((~reinterpret_cast<uintptr_t> (ptr)) + 1) & (sizeof (T) - 1);
}


/** Aligns the given pointer to a word boundary addresses.
    @param ptr Pointer to align.
    @return Next word aligned up pointer. */
template<typename T>
inline T* MemoryAlign (T* ptr) {
    uintptr_t offset = MemoryAlignOffset<uintptr_t> (ptr);
    char* aligned_ptr = reinterpret_cast<char*> (ptr) + offset;
    return reinterpret_cast<T*> (aligned_ptr);
}
```

---

# 4 Conclusion

Alogirhm is based on proven 2's complement math known to be optimally fast. Inverting bits is a single instruction, so is adding one, so is loading the sizeof (T) - 1, and so is the AND, making the total cost of the algorithm is 5 instructions and thus it is not possible to create a much faster algorithm. As a warning, some compilers may spit out non-optimal code at first because of the casting to a char*, but this can easily be optmized away.
