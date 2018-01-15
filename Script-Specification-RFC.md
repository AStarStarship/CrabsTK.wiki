# 1. Overview

The Searle's Chinese Room, Interposes, and Telemetry (Script) Specification defines the Script Protocol that can be used to create evolving software-defined networks, functional programming APIs and languages, and a powerful abstract algebra *Group Automata* created from AI philosophy and mimicry sciences. Script is built on top of an abstract stack machine suitable for embedded purposes that is portable to almost any microprocessor or pen and paper Automata. The Chinese Room works over any serial communication protocol, easily supports SSL/DTLS, and has its own CAN-Style Bus using a series-parallel RS-485 connection over grounded 9-wire ethernet cable.

This document is organized into four primary sections: this Overview, ASCII Data Types, Chinese Room Abstract Stack Machine, Security, Universal Polar IP Addressing, ASCII DNS, and ASCII Packet Switching Network.

Please note that this RFC is not an ISO Specification but is a living document; your comments and criticism are welcome. If you would like to contribute to this RFC, please email [Cale McCollough](https://calemccollough.github.io) at [cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com).

### 1.1. Content Table

1.  [Overview](#1-overview)
    1.  [Content Table](#11-content-table)
    2.  [Author](#12-overview)
    3.  [License](#13-license)
    4.  [Terminology](#14-terminology)
    5.  [CR Script](#15-cr-script)
2.  [ASCII Data Types](#2-ascii-data-types)
    1.  [ASCII Data Types Table](#11-ascii-data-types-table)
    2.  [Boolean Values](#12-boolean-values)
    3.  [Integers](#13-integers)
    4.  [Varints](#14-varints)
    5.  [Floating-point Numbers](#15-floating-point-numbers)
    6.  [Timestamps](#16-timestamps)
    7.  [Arrays](#17-arrays)
    8.  [Addresses and Strings](#18-addresses-and-strings)
    9.  [Hash Function](#19-hash-function)
    10. [B-Sequences](#110-b-sequences)
    11. [Sets](#111-sets)
3.  [Chinese Room Group Automata](#3-chinese-room-group-automata)
    1. [Operational Overview](#31-operational-overview)
    2. [Chinese Room Group Automata Theorem](#32-chiense-room-group-automata-theorem)
    3. [Compliant UML Model](#33-compliant-uml-models)
    4. [Expressions](#34-expressions)
    5. [Room Layout](#35-room-layout)
    6. [Operations](#36-operations)
    7. [Portals](#37-portals)
4.  [Security](#4-security)
    1. [Encryption](#41-encryption)
    2. [Authentication](#42-authentication)
    3. [Abnormal Behaviors](#43-abnormal-behavior)
    4. [Security Profiles](#44-security-profiles)
    5. [Conformance Targets](#45-conformance-targets)
5.  [Universal Polar IP Addressing](#5-universal-polar-ip-addressing)
    1. [Longitude and Latitude](#51-longitude-and-latitude)
    2. [Universal Address Format](#52-universal-adress-format)
    3. [Off-planet Signals](#53-off-planet-signals)
6.  [ASCII DNS](#6-ascii-dns)
    1. [ASCII Internet Guilds](#61-ascii-internet-guilds)
    2. [Geographic Coordinate Grid Guild](#62-geographic-coordinate-guild)
    3. [ICAN3 DNS Authority Hierarchy](#63-ican3-dns-authority-hierachy)
    4. [Registering an Internet Guild](#64-registering-an-internet-guild)
    5. [Key Promotion](#65-key-promotion)
    6. [DNS Caching](#66-dns-caching)
7.  [ASCII Packet Switching Network](#7-ascii-packet-swiching-network)
    1. [Hashed Route Address Tacking](#71-hashed-route-address-tracking)
    2. [Congestion Control](#72-congestion-control)

### 1.2. Author 
Cale Jamison McCollough

### 1.3. License 
Copyright 2015-2017 (C) [Cale McCollough](mailto:cale.mccollough@gmail.com) 

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at:
* [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

### 1.4. Terminology 


|                         Key | Description |
|----------------------------:|:------------|
|                       ASCII | Automata Standard Code for Information Interchange. |
|                         I2C | Inter-IC bus is a serial bus protocol like SPI and UART (@wiki I2C Bus). |
|                         SPI | SPI is a serial port bus like I2C and UART (@wiki SPI Bus). |
|                 Serial Port | Universal asynchronous receiver/transmitter serial port bus (@wiki UART). |
| Inter-process Communication | Communication between threads in computers either on the same or foreign systems. (@wiki Inter-process communication). |
|            Script Automaton | A single threaded process, background process, app, or state-based machine under the control of an Automata. |
|             Script Automata | A Chinese Room Group Automata. |
|                Script Agent | A Script agent refers to either a Script Automaton or Automata. |
|               Script Portal | A serial or packet switched communication link between two Chinese Rooms. |
|                         UDP | Universal Datagram Packet. |
|      Abstract Stack Machine | (**ASM**) A conceptually perfect digital or manual pen and paper stack machine (@wiki Stack Machine @wiki Automata Theory). |
|                   Real-time | Happening in real-time in the physical and not virtual world. |
|          Virtual Simulation | A simulation in a computer. |
|         Abstract Simulation | A **thought experiment** under conceptually ideal environment and not a virtual or physical simulation. |
|             Simulation Time | A period of time existing in a **abstract simulation** or **virtual simulation** that is not real-time. |
|          Serial Byte Stream | A stream of octets of bits in real or simulation time. |
|              Serial Devices | A *abstract device* that can communicate input and/or output with a *serial byte stream*. |
|    Serial Transmission Line | A connection between two *Serial Devices*. |
|        Abstract Serial Port | A conceptually perfect *Serial Transmission Line* with infinite bandwidth and zero data corruption. A **ABS** is operated by writing a byte and reading a byte simultaneously. |
|     Asynchronous B-Sequence | A B-Sequence that can be processed asynchronously. |
|       Local Procedure Calls | (**LPC**) A procedure call executed on a local computer. |
|      Remote Procedure Calls | (**RPC**) A procedure call executed on a foreign computer. |


## 1.5. CR Script 
Most of the examples in this document are written in CR Script, which is a human-readable version of Script. CR Script gets translated directly into Byte-encoded Chinese Room A*B Parameters. Numbers can be transferred either in decimal, binary, true/false, or in hexadecimal format. Please read the Data Types section below if you are not familiar with the script as the section is both an ASCII Data Types and CR Script tutorial in one.

## 1.6. Protocol Elements

### 1.6.a. Classes

|      Class | Description       |
|-----------:|:------------------|
|      Array | An *ASCII Array.* |
|        Bin | A *B-Input Sequence*, or *B-Input*, is an A*B B-Input Stream. |
|       Bout | A *B-Output Sequence*, or *B-Output*, is an A*B B-Output Stream. |
|      Clock | Used for 32-bit and 64-bit timestamps. |
|      Color | A ARGB Color. |
|       Door | A door in a Chinse Room that leads to another Chinese Room or Agent. |
|  Interrupt | An Interrupt that causes the Room to Reset.  |
| Expression | An asynchronous Group structured expression. |
|        Log | A B-Sequence used for a log. |
|  Operation | A header for an Operation. |
|     Portal | A B-Sequence portal to another Chinese Room. |
|       Room | A Chinese Room that can read and write B-Sequences. |
|        Set | An *ASCII Set*. |
|       Slot | A slot in a Door in a Chinese Room. |
|     Socket | A Socket in a Door for putting Slots into.|
|      Table | A Symbol Table implemented as a Set with no data. |
|       Wall | A Wall in a Chinese Room composed of a contiguous word-aligned block of memory. |

---

# 2. ASCII Data Types

There are 32 Automata Standard Code for Information Interchange (ASCII) Data Types composed of 23 Plain-Old-Data and 8 object types composed of contiguous memory. Types are stored as bytes where the 5 LSb are used to store the type and the upper 3 bits are used to store either bit width of the size of the object, 8, 16, 32, or 64-bit, or to store the dimensions of a stack or multi-dimensional array. Implementations shall types SVI, UVI, ADR, and STR, and may support more types.

## 2.1. List of Types 

| ID | Type |  Alt Name  | Width  | Description          |
|:--:|:----:|:----------:|:------:|:---------------------|
| 0  | NIL  |  null/void |    0   | Nil/null/void type.  |
| 1  | ADR  |   Address  |  <=N   | Stack Operation Address.   |
| 2  | STR  |   String   |  <=N   | UTF-8 string.|
| 3  | TKN  |   Token    |  <=N   | UTF-8 string without any whitespace.|
| 4  | SI1  |    int8_t  |   -1   | 8-bit signed integer.|
| 5  | UI1  |   uint8_t  |    1   | 8-bit unsigned integer.|
| 6  | BOL  |    bool    |   -1   | Non-zero false boolean variable.|
| 7  | SI2  |   int16_t  |   -2   | 16-bit signed varint.|
| 8  | UI2  |  uint16_t  |    2   | 16-bit unsigned integer.|
| 9  | HLF  |    half    |    2   | 16-bit floating-point number.|
| 10 | SVI  |    int     | -1 - 5 | 16-bit or 32-bit signed varint (int).|
| 11 | UVI  |    uint    |  1 - 5 | 32-bit or 32-bit unsigned varint (int).|
| 12 | SI4  |   int32_t  |   -4   | 32-bit signed varint.|
| 13 | UI4  |  uint32_t  |    4   | 32-bit unsigned integer.|
| 14 | FLT  |    float   |    4   | 32-bit floating-point number.|
| 15 | TMS  |   time_s   |   -4   | 32-bit second since epoch timestamp.|
| 16 | TMU  |   time_us  |   -8   | 64-bit microsecond since epoch timestamp.|
| 15 | SI8  |   int64_t  |   -8   | 64-bit signed integer.|
| 16 | UI8  |  uint64_t  |    8   | 64-bit unsigned integer.|
| 17 | DBL  |   double   |    8   | 64-bit floating-point number.|
| 18 | SV8  |   int64_t  | -1 - 9 | 64-bit signed varint.|
| 19 | UV8  |  uint64_t  |  1 - 9 | 64-bit unsigned varint.|
| 20 | DEC  |   Decimal  |   16   | 128-bit floating-point number compatible with C#. |
| 21 | SIN  |   intn_t   |    N   | N-bit signed integer. |
| 22 | UIN  |   uintn_t  |    N   | N-bit signed integer. |
| 25 | OBJ  |   Object   |    N   | N-byte object composed of contiguous memory.|
| 26 | BSQ  |    Bsq     |  <=N   | B-Sequence.|
| 27 | ESC  |    Esc     |  <=N   | Escape sequence of B-Sequences.|
| 28 | LST  |   List     |    N   | Stack of Type-Value tuples.|
| 29 | BOK  |   Book     |    N   | Unordered map of Key-{Type-Value} tuples.|
| 30 | DIC  | Dictionary |    N   | One-to-one map of Key-{Type-Value} tuples.|
| 31 | MAP  |    Map     |    N   | One-to-one map of Id-{Type-Value} tuples.|

### 2.1.a. List of Types Key 
| Width | Description | 
|:-----:|:------------| 
|  -X   | Signed integer type.| 
|   ?   | Type of unknown size.| 
|   N   | Has pre-specified buffer of size N bytes.| 
| <=N   | Has pre-specified buffer of size N bytes but can use less than that.| 
 
## 2.2. Boolean 
Booleans in Script are transceived as a single byte signed 2's complement integer where zero is false and all other values are true.

### Boolean Examples
```
BOL 0
BOL 1
BOL -127
```

## 2.3. Integers
Script supports both traditional 8, 16, 32, and 64-bit, and n-byte signed 2's complement integers and unsigned uncomplemented integers. For n-byte integers, implementations may implement n-byte integer math and may require n to be 8, 16, or 32 bytes.

### Valid Integers Examples
```
SI1 0
UI1 255
SI2 -32,000
SI4 0xFFFF
```

### Invalid Integer Examples
```
SI1 256       ; Too big for size
SI4 0xFFFFF   ; Too big for size
```

## 2.4. Varints 
Variants are MSb variant are compressed using MSB-encoded signed and unsigned 1-to-9-byte variable-length integers. Varints use the MSb of each byte to determine if another byte is to be loaded. This allows values less than 128 to be sent using only one byte, 14-bit values in two bytes, 21-bit values in three bytes and so on.  

Both Signed and Unsigned Varints must use the most significant bit asserted is used to marks if another byte is loaded. All Script implementations shall represent signed varints as uncomplemented integers with the sign bit in the LSb.

```
UVI 128; = 0b0000_0001_1000_0000 
UVI 255; = 0b0000_0001_1111_1111 
SVI -64; = 0b0011_1111
```

## 2.5. Floating-point Numbers 
Script supports, 16, 32, and 64-bit floating-point numbers, also called half, float, and double precision float-point numbers. Floating-point numbers do not lend themselves very well to varint compression, so using a 16-bit floating-point number can dramatically improve performance when low-precision is needed. Implementations may implement 128-bit floating-point math.

```
HLF 0.0     // Use a HLF to save memory and bandwidth! 
FLT 0.1     // Wastes a lot of space! 
DBL - 0.1;  // Wastes a whole lot of space!
DEC 1.0     // Wastes a TRUCK TON of space!
```

## 2.6. Timestamps 
There are two types of timestamps, a 31-bit Unix timestamp, and 63-bit microsecond timestamp in C++11 chrono format. Human-readable dates are in the following formats: 

```
/** Example functions.
    @fn TimeSeconds <TMS>:<NIL>
    @fn TimeMicroseconds <TMU>:<NIL>

    # Timestamp Format
    | Seconds Since Epoch | Microseconds Since Epoch |
    |:-------------------:|:------------------------:|
    | YYYY-MM-DD@HH:MM:ss |  YYYY-MM-DD@HH:MM:ss:uu  |

         Month ---v        v—-Minutes  */
TimeSeconds 2016-07-13@15:39:23 
/*               Hours--^     ^--- seconds 
            Year ---v     v--- Day     v-- microseconds */
TimeMicroseconds 2016-07-13@15:39:23:999 
```

## 2.7. Stacks and Arrays 

A Stack is a single dimensional array that reserves a total size that and may contain fewer items than the size allows but not more. The Stack Data Structure is designed to be memory aligned on all 16, 32, and 64-bit CPU Word sizes with restricts it's portable use to 16, 32, and 64-bit integer sizes due to the header being word-aligned on all systems with no wasted space. Multi-dimensional arrays are created from a Stack of dimensions that map to a packed 64-bit aligned C-style array.

### 2.7.a. Stack Data Structure

```
template<typename I = int>
struct Stack {
    I total_size,  //< The total size of the Stack Array in 64-bit aligned bytes.
      header_size, //< The total Dimensions Header in 64-bit aligned bytes.
      height,      //< The total height of the Stack in elements.
      count;       //< The count of elements on the stack.
};
```

### 2.7.b. Stack Memory Layout
```
    |================|
    | 64-bit Aligned |
    |     Buffer     |
    |================|
 +  | Stack Elements |
 ^  |================|
 |  |  Stack struct  |
0xN |================|
```

### 2.7.c. Array Data Structure

```
template<typename I = int>
struct Array {
    Stack<I> stack;
};
```

### 2.7.d. Array Memory Layout

```
    |==================|
    |   Packed Array   |
    |==================|
 +  | Dimensions Stack |
 ^  |==================|
 |  |      Header      |
0xN |==================|
````

### 2.7.e. Array Examples

Script uses a modified MatLab/Octave-style syntax.

```
/*              +----------------------- Operand '[' enters array parsing mode.
                |  +-------------------- Operation Push UI1_2<NIL>:<UI1_2>
                |  |  +------------------ Operand Push '<'<UI1>:<NIL> pushes dimension header onto stack.
                |  |  |  +---------------- The number of dimensions.
                |  |  |  | +-------------- X Elments
                |  |  |  | | +------------ By Y elements
                |  |  |  | | | +---------- By Z elements
                |  |  |  | | | | +-------- Element (0,0,0)
                |  |  |  | | | | |  +----- Element (0,0,1)
                |  |  |  | | | | |  |  +-- Element (0,0,2)
                |  |  |  | | | | |  |  |
                |  |  |  | | | | |  |  |
                v  v  v  v   v v v v  v
let ui1_array = [UI1_2<1 x 1 x 3>] = { 1, 2, 3 }
let flt_array = [FLT_2<1 x 1 x 3>] = { 1.0, 2.0, 3.0 }
let tms_array = [FLT_2<1 x 1 x 3>] = { 1AM, 2AM, 3:00:00 }

```

### 2.7.e. Examples of Arrays with Errors 
```
[UI2_3<2: 1 x 0>]               // Array type must be 2, 4, or 8!
[UI_2<2: 1 x 70,000>]           // Too many members to fit in an Array2! 
[HLF_2<2: 1 x 2> 0.1, 0.0, 0.3] // Too many members! 
[MAP_4<1>]                      // Can't contain Hierarchical data types!
```

## 2.8. Addresses, Strings, and Tokens
Script supports ASCII nil-terminated UTF-8, UTF-16, and UTF-32 strings, and UTF-8 Addresses and Tokens. Tokens are used in Script to avoid having to use double quotes. Strings denoted by “double quotes” with '\"' escape sequence char that may also be terminated by a nil-termination char. A Script implementation shall enforce strict Unicode compliance. An Address is no different than a string other than it does not need double quotes because it may not contain whitespace.

```
ADR 123                 //< Address of two stack pushes 49->50 and a function call 51.
TKN key                 //< 
STR "\"Double Quotes\"" //< String that reads "Double Quotes".
```

## 2.9. Hash Function

Script uses the same prime multiple hash function for everything, the only difference being the prime multiple used, which is the magic 16, 32, and 64-bit primes; which means the largest prime that fits in that data type width.

## ix. Hash Function and Overhead

16, 32, and 64-bit hashes all use the same formula. You multiply the current byte by the magic prime (i.e. the largest 16, 32, or 64-bit prime) and add it to the current hash.

### a. C Hash Functions

```
inline hash16_t Hash16 (char c, hash16_t hash) {
    return cprime + (c * 65521);
}

hash16_t Hash16 (const char* s, hash16_t hash) {
    byte c = *s;
    while (c) {
        hash = Hash16 (c, hash);
        ++s;
        c = *s;
    }
    return hash;
}

inline hash32_t Hash32 (char c, hash32_t hash) {
    hash32_t cprime = c * 4294967291;
    return cprime + hash;
}

hash16_t Hash32 (const char* s, hash32_t hash) {
    byte c = *s;
    while (c) {
        hash = Hash32 (c, hash);
        ++s;
        c = *s;
    }
    return hash;
}

inline hash64_t Hash64 (char c, hash64_t hash) {
    hash64_t cprime = c * 18446744073709551557;
    return cprime + hash;
}

hash64_t Hash64 (const char* s, hash64_t hash) {
    byte c = *s;
    while (c) {
        hash = Hash64 (c, hash);
        ++s;
        c = *s;
    }
    return hash;
}
```

## 2.10. ASCII Sets

ASCII Sets may have one or more levels of hierarchy and where Stack and Array types may only have one level of hierarchy. 

### a. List of Object Types

* Stack
* Array
* List
* Book
* Dictionary
* Map

### a. Set C++ Data Structure

```
template<typename TIndex, typename TKey, typename TData, typename THash>
struct Set {
    TData  size;           //< Total size of the Set in bytes.
    TKey   table_size,     //< Size of the (optional) key strings in bytes.
           collision_size; //< Size of the (optional) collision table in bytes.
    TIndex num_items,      //< Number of items.
           max_items;      //< Max number of items fittable in the Set size.
};
```

### a. B-Sequences

B-Sequences, as in the B in A/*B, is a data structure that describes byte sequences using the 32 ASCII Data Types. B-Sequences are similar *scanf* and *printf* format strings, only they do not mix a string to print with the types to scan or print. B-Sequences are the ideal solution for serializing almost any type of data to save and load from drives, networks, or any serial data stream. They are very easy to earn and nearly impossible to forget.

#### B-Sequence Headers

There are 3 classes of types of B-Sequence parameters: types with a fixed POD sizes, types with length specified at compile time, string types that must be less than a given number of characters, Array types of the POD types excluding strings, and object types whose size is not known at compile time. **B-Sequences Headers** must be an array of unsigned integer types that use a single element to represent a single type (which is 8-bit).

#### POD and Object Headers

```
{ n, p_1, ,..., p_n }
```

#### String Headers

```
{ n + 1, STR, max_num_bytes, p_1, ..., p_n }
```

#### Array Headers

```
{ n + 1, ARx, cr_data_type, num_items, p_1, ..., p_n }
```

#### B-Sequence Header

```
{ num_params, p_1,..., p_n } 
```

## Escape Sequence

A Escape Sequence (ESC) is a sequence of one or more Script Expressions that ends with no Operands on the stack. ESC objects may be 8, 16, 32, or 64-bit to store Object Size

#### Packet Example

```
       +--------------- 4 input parameters
        |   +----------- A string of max length 31.
        |   |       +--- A signed integer with 1-byte (8-bit) width.
        |   |       |
        |   |       |               +-- There are 0 return parameters.
        |   |       |               |
        v   v       v               v
   Foo <4, STR:32, SI1, SI2, SI4>:<NIL>
   Bar <1, STR:32>:<3, SI1, SI2, SI4>
   FooBar <DIC2, UI1>:<NIL>
            ^     ^
            |     |
            |     +----- An 8-bit unsigned integer.
            +----------- A 16-bit dictionary.
*/

Parent.Child1.Foo ("Hello world!", 1, 2, 3);
Parent Child1 Foo "Hello world!", 1, 2, 3;//< () and ',' are optional
Parent Child1 Foo "Hello world!" 1 2 3    //< There is no pop instruction here
              Foo "Hello "                //< so this is a string of Operations.
                  "world!" 1 2
                  3;                      //< The Last 2 Foo calls execute when  
                                          //< the ";" operation is read.
										  
Parant.Child1.Foo ("Number conversion Example" CovertSI1 "1" CovertSI2 "2" CovertSI4 "3")

Parent {
    Child1 {
        Foo ("Hello world!", 1, 2, 3)
        Foo ("Hello world!", 1, 2, 3)    //< String operations together!
        Bar ("Lets go!")
    }
    Child2 {
        Foo ("Hello world!" 1, 2, 3)
    }
} //< Code won't execute until you close the curly brackets or type ';'
```

### Dictionaries

Dictionaries have hashed tables of unique keys. Hash tables have slow insert but fast lookup.

#### Hash Table Overhead

Hash Table overhead can be minimized by understanding the probability of the hash table and correlating the that to the minimum acceptable amount of dynamic growth of Sets. It is fastest and best practice to predefine small, medium, large, and big data sizes in order to use object pools for optimal dynamic memory performance.

```
| Bag | Max Values | % Collisions (p) |           Overhead             |
|:---:|:----------:|:----------------:|:------------------------------:|
|  2  |     255    |    0.0001        | Ceiling (0.02*p*2^8)  = 2      |
|  4  |     2^13   |      0.1         | Ceiling (0.04*p*2^13) = 327.68 |
|  8  |     2^29   |    10^-16        | Ceiling (0.04*p*2^29) = 327.68 |
```

#### Dictionary Memory Layout

```
    _____________________________________________________
    |_______                                            |
    |_______   Data N                                   |
    |_______ ^ ...                       Data Table     |
    |_______ | Data 0                                   |
    |___________________________________________________|
    |_______ | Key 1                                    |
    |_______ | ...                          Keys        |
    |_______ v Key N                                    |
    |___________________________________________________|
    |                                                   |
    |               Header Buffer Space                 |
    |___________________________________________________|
    |_______                                            | 
    |_______   Collision List N          Hash Table     | 
    |_______ ^ ...                        Collision     | 
    |_______ | Collision List 0              List       | 
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                             Hash Table     |
    |_______ ^ Collision Index N          Collision     |
    |_______ | ...                         Indexes      |
    |        | Collision Index 0                        |
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                             Hash Table     |
    |_______ ^ Collision Table N        Corresponding   |
    |_______ | ...                          Hash        |
    |        | Collision table 0           Indexes      |
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                                            |
    |_______ ^ Sorted Hash N                Hashes      |
    |_______ | ...                                      |
    |        | Sorted Hash 1                            |
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                                Data        |
    |_______ ^ Data Offset N              Offsets       |
    |_______ | ...                                      |
    |        | Data Offset 1                            |
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                                Key         |
    |_______ ^ Key Offset N               Offsets       |
    |_______ | ...                                      |
    |        | Key Offset 1                             |
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                               Type         |
    |_______ ^ Type byte N                 Bytes        |
    |_______ | ...                                      |
    |        | Type byte 1                              |
 +  |___________________________________________________|
 ^  |                                                   |
 |  |                    Header                         |
0xN |___________________________________________________|
```

#### Book Memory Overhead 
| #Bits | Max # Members | Max Header Size | Max Data Size | Overhead Per Set | 
|:-----:|:-------------:|:---------------:|:-------------:|:----------------:| 
|   16  |      1024     |     2^16        |       2^16    |   8 + 3 per index + buffer.| 
|   32  |     2^16 - 1  |     2^32        |       2^32    |   16 + 4 per index + buffer.| 
|   64  |     2^25 – 1  |     2^32        |       2^64    |   24 + 16 per index + buffer.| 

* All sizes listed in bytes.

### Dictionary Example

```
/* Example Function:
    FooBar <DIC2, UI1>:<NIL>
            ^     ^
            |     |
            |     +----- An 8-bit unsigned integer.
            +----------- A 16-bit dictionary.

 +-------------------------------------- Operation with key "let" that takes a
 |                                       Token (TKN), which is UTF-8 string 
 |                                       without any whitespace or symbols.
 |                                       Operation basically creates a 
 |                                       Expression that we then start writing 
 |                                       to.
 |                 +-------------------- Operation Push "=DIC2" is a special 
 |                 |                     function that creates a dictionary that is size 1024 
 |                 |                     bytes with a maximum of 3 entries and 
 |                 |                     pushes it onto the stack. This Operation Push
 |                 |                     gets written to the new Expression.
 |                 |    
 v                 V               */
let stuff =DIC2 (1024, 3) {        /* 
    +----------------------------------- Operation with key "+DIC2" creates a nested 
    |                                    dictionary
    |                       
    |          +------------------------ Same "DIC2" Operand as above.
    |          |    +------------------- This reserves 3 dictionary members.
    |          |    |
    v          v    v                   */
    +=DIC2 (things, 640000, 3) {        /* This is a nested dictionary.
         +------------------------------ This is a operation with key "STR"
         |      +----------------------- Dictionary key.
         |      |   +------------------- Max length 12.
         |      |   |    +-------------- STR value.
         |      |   |    |
         v      v   v    v         */
        +STR (item1 12 "ABC")
        -Key "item1"               /*   Operation "-Key" removes "item1".
          
            +--------------------------- This is a function with key "UI2".
            |       +------------------- This is a 16-bit unsigned int.
            |       |
            v       v */
        +=UI2 item1 1
        +=UI2 (item2, 2)
        +=UI2 item3 1
        -=Index 2                    //< Removes index 2:"item3".
        +=SI2 item3 -1
        +=UI2 item4 1
        /*< We can't add item4 because we set the max elements to 3.
            This won't generate an error but may generate an error 
            message. */
        --All                        //< Removes everything we just added.
        Shrink
    }
}

/** Using macros to pass return values as arguments.

    Example Functions:
    ConvertSI1 <STR:8>:<SI1> - Converts a string to an int8_t.
    ConvertSI2 <STR:16>:<SI2> - Converts a string to an int16_t.
    ConvertSI4 <STR:24>:<SI4> - Converts a string to an int32_t.
*/

Parant.Child1.Foo ("Number conversion Example" CovertSI1 "1" CovertSI2 "2" CovertSI4 "3")

Parant.Child1.Foo ("Number conversion Example" stuff.root.item1 stuff.root.item2
                    stuff.root.item3)


FooBar ($stuff, 1);
```

##### Dictionary Examples



### b. Books

Bags are unordered maps of key-{type-value} tuples. Dictionaries contain only unique keys but Books may contain duplicates because they don't have a hash table.

#### Book Memory Layout

```
    _____________________________________________________ 
    |                                                   |
    |                        Buffer                     |
    |___________________________________________________|
    |_______                                            | 
    |_______   Data N                                   | 
    |_______ ^ ...                       Data Table     | 
    |_______ | Data 0                                   | 
    |___________________________________________________|
    |_______ | Key 1                                    |
    |_______ | ...                          Keys        | 
    |_______ v Key N                                    |
    |___________________________________________________|
    |                                                   |
    |               Header Buffer Space                 |
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                                Data        |
    |_______ ^ Data Offset N              Offsets       |
    |_______ | ...                                      |
    |        | Data Offset 1                            |
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                                Key         |
    |_______ ^ Key Offset N               Offsets       |
    |_______ | ...                                      |
    |        | Key Offset 1                             |
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                                 Type       |
    |_______ ^ Type byte N                   Byte       |
    |_______ | ...                                      |
    |        | Type byte 1                              |
    |___________________________________________________|
    |                                                   |  ^
    |                    Header                         |  |
    |___________________________________________________| 0x0
```

##### Book Example 

```
#   +----------- The width of the size of the type of bag.
#   |   +------- The size of the Bag in bytes.
#   |   |  +---- Wildcard for the number of elements.
#   |   |  |
#   v   v  V
BOK 2 256B *
CR
```

### c. List

Lists are stacks of type-value tuples similar in memory layout to Books but they **do not** have keys. Functionally they are identical to B-Sequences expect the offsets are stored as an Array to eliminate the need to scan through the header to calculate the data offset. Sequences are ideal for situations where the fastest possible RW performance is needed.

#### Sequence Memory Layout

```
    _____________________________________________________ 
    |                        Buffer                     |
    |___________________________________________________|
    |_______                                            | 
    |_______   Data N                                   | 
    |_______ ^ ...                       Data Table     | 
    |_______ | Data 0                                   | 
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                                Data        |
    |_______ ^ Data Offset N              Offsets       |
    |_______ | ...                                      |
    |        | Data Offset 1                            |
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                            Type-State      |
    |_______ ^ Type-State byte N           Byte         |
    |_______ | ...                                      |
    |        | Type-State byte 1                        |
    |___________________________________________________|
    |                                                   |  ^
    |                    Header                         |  |
    |___________________________________________________| 0x0
```

#### Sequence Memory Overhead 
| #Bits | Max # Members | Max Header Size | Max Data Size | Overhead Per Set   | 
|:-----:|:-------------:|:---------------:|:-------------:|:------------------:| 
|   16  |      255      |     2^16        |       2^16    |   6 + 3 per index. | 
|   32  |     2^16 - 1  |     2^32        |       2^32    |   16 + 5 per index.| 
|   64  |     2^25 – 1  |     2^32        |       2^64    |   24 + 9 per index.| 

* All sizes listed in bytes.

### d. Map

Maps are one-to-one maps of Id-{Type-Value} tuples identical in structure to Lists with the exception that the . are stacks of type-value tuples similar in memory layout to Books but they **do not** have keys. Functionally they are identical to B-Sequences expect the offsets are stored as an Array to eliminate the need to scan through the header to calculate the data offset. Sequences are ideal for situations where the fastest possible RW performance is needed.

#### Sequence Memory Layout

```
    _____________________________________________________ 
    |                        Buffer                     |
    |___________________________________________________|
    |_______                                            | 
    |_______   Data N                                   | 
    |_______ ^ ...                       Data Table     | 
    |_______ | Data 0                                   | 
    |___________________________________________________|
    |        | Type byte 1                              |
    |_______ | ...                                      |
    |_______ v Type  byte N                             |
    |_______                             Type Table     |
    |_______   Buffer Indexes                           |
    |_______                                            |
    |___________________________________________________|
    |_______                                            |
    |_______   Buffer Indexes                           |
    |_______                                Data        |
    |_______ ^ Data Offset N              Offsets       |
    |_______ | ...                                      |
    |        | Data Offset 1                            |
    |___________________________________________________|
    |                                                   |  ^
    |                    Header                         |  |
    |___________________________________________________| 0x0
```


# 3. Chinese Room Abstract Stack Machine

The **Chinese Room Abstract Stack Machine** (**ASM**) is an abstract machine capable of running *Group Automata*, meaning *many robots working as one*. Script is designed to run over a serial connection that allows users to hack on devices in real-time with a PC keyboard with a GUI or Console Serial App so Script makes heavy use of ASCII and VK Keyboard Codes. Everything is set up to the entire computer can be controlled via keyboard.

## 3.1. Operational Overview

Operation of Group Automata is broken down into Chinese Room Group Automata Theory, Operations, Operation Quality of Service, Memory Use, and Portals. The operation is governed by the laws of science and mathematics.

## 3.2. Chinese Room Group Automata Theorem

Script, and all formal intelligence, can be recursively defined as follows:

* Let an **automata** be composed of concurrent **automatons**.
* Let a **Chinese Room** be an *Abstract Stack Machine (ASM)* able to reset to the **initial state** and run **automata** with **Script Operations** indexed by a single *Unicode character*.
* Let **A** be a set of states in a *state machine* that composes a **Chinese Room**.
* Let **B** be a set of *abstract parameters* in the form of a *byte stream* of **ASCII Data Types**.
* Let * be an *abstract binary operation* on sets **A** and **B**.
* Let **on** be a set of states where a **Chinese Room** is accepting **words**.
* While in the **on** state, **A** = **A** * **B**.
* Syntax changes semantics, thus **A** has no *commutative property*.
* **A** has an *inverse*, **A^(-1)**, in the form of a **Reset Operation**, thus (**A** * **B**)*(**A^(-1)**) = **A**.
* All *ASMs* have *total function*.
* **Conclusion**: **A** has *totality*, *associative*, *identity*, *inverse* *properties* but no *commutative* *property*, thus **A** is **group** in structure proving that the **Chinese Room** is a **Group Automata**, meaning **Many robots acting as one**:
    * *Group Automata*
        * **组自动机**
        * *Zǔ zìdòng jī*
    * *Many robots acting as one*
        * *许多机器人作为一个*
        * *Xǔduō jīqìrén zuòwéi yīgè*

## 3.3. Compliant UML Model

The following is an example of a Script Compliant UML diagram. The diagram uses the notation of **SI** as a templated Signed Integer, **UI** as a templated Unsigned Integer, **T** for a templated Script POD Numbers, and **_ptr** as a byte* pointer unaligned to a 64-bit boundary.

![Script UML Models](https://github.com/kabuki-starship/kabuki-toolkit/wiki/script_models.jpg)

## 3.4. Operations, Expressions, and Evaluations

Everything in Script is one big **A** = **A** * **B** **Abstract Algebra Operation**. Operations are performed on **Operand Objects**. *Operations* are *abstract function calls* implemented as **Expressions** that must be able to take multiple parameters and return an evaluated Set called a **B-Sequence** (**BSC**). A BSC is the procedural programming equivalent of a return value.

 If it helps you remember the ESC format, they are terminated with an ASCII CR byte/operation, which also stands for Chinese Room. Operations must be performed by selecting a UTF-8 Index followed by the parameters for that function followed by a valid set of Script arguments. A single Operation cannot be processed by itself but must be contained in a BSC.

### 3.4.a. Operation Header 

```
struct Operation {
    const char   * name;       //< Pointer to the Operation name.
    const uint_t * params,     //< Pointer to the set parameters B-Seq.
                 * result;     //< Pointer to the set expression result B-Seq.
    const char   * metadata;   //< Pointer to the metadata char.
    uintptr_t      type;       //< Flag for Operation type.
    const byte   * evaluation; //< Pointer to the evaluated B-Sequence.
};
```

### 3.4.c. Expressions

Expressions are composed of a *Stack Push Operation*, a *Stack Pop Operation*, and a set of contiguous *Printable Unicode Operation Indexes*. Each time an Expression is pushed onto the stack. Each Operand may have its own instruction that pops one Operand off the stack or pops all the Operands off performing a Closure Operation.

#### CR Script Expression Example
```
; typedef uint8_t uint_t;
; static const uint_t params[]      = { 1, UI4, UI8 }, 
;                     evaluation[]  = { 1, NILL, NIL };
; static const Operation* operation = { “Example”,
;                                       rxHeader, txHeader,
;                                       “Description”, 0 };

64 1 2     // Index 64 is the first user-definable function index.
'A' 1 2;
}          // Index 64 is the first user-definable function index.
```

### C++ Header Examples

```
static const uint_t rxHeaderWithoutStrings[] = { 2, UI1, SI2 },   
                    rxHeaderWithStrings[]    = { 2, UI1, STR, 32 },
                    //< We need to specify the max string length.
                    rxHeaderWithArray[]      = { 2, UI1, AR1, 32, UI1 },
                    //< We need ot specifiy the exact number of bytes.
                    txHeaderWithStrings[]    = { 2, UI1, STR };
                    //< We don’t specify the max length for tx output. 
```

#### Operation C++ Example

```
#include <chinese_room/include/module.h> 
using namespace _;

const Operation* Star (char_t index, Expression* expr)  {
    void* params[2]; 
    
    if (index != 'A') return 0;  //< switch statements are normally use used.
    
    static const unsigned int params[] = { 2, ADR, UI4, STR, 32 }, 
                              result[] = { 2, UI4, STR }; 
    static const Operation kOpExample= { “expression-name”,
                                         params, result,
                                         “Description”, 0 };
    // Script uses the a nil expr pointer as a flag to get the Operation header.
    if (!expr) return &kOpExample;
    
    // Example RPC variables.
    uint32_t input_a, 
             input_b, 
             output_a = 1, 
             output_b = 2; 
     
    if (ExpressionArgs (expr, expr.params, args (params, &input_a, &input_b)))
         return expr->error; 
     
    /// Do Operation logic here.

    return ExpressionResult (expr, expr.result, args (params, &output_a, &output_b));
}
```

### 3.4.b. Expression Scanner FSM

Finite State Machine uses a stack of state indexes for all states that have bidirectional arrows. States without bidirectional arrows do not use a stack because they have no nested states. Once the B-Sequence has been scanned and the hash is verified, the data has thought to be in the correct format but has not been verified to be bound into determinant ranges (@see Bounding Escape Sequences).

![Expression Scanner FSM](https://github.com/kabuki-starship/kabuki-toolkit/wiki/expression-scanner-fsm.jpg)

## 3.5. Chinese Rooms

A Chinese Room in Searle's famous thought experiment is just a plain old office with a man in it who is running a manual pen and paper computer with books, filing cabinets, and *abstract stack machine*. In this room are Doors that lead to other Chinese rooms. Each Door has a Slot (i.e. a socket) that allows people in Chinese Rooms to serially communicate with other rooms with handwritten messages. Beleive it or not, this is exactly how an optimized piece of internet software works. Room layout is split into Slots, Doors, Walls, and Rooms.

At the root scope of each system lies a *Interrupt Operations* DC1, DC2, DC3, and DC4 Script Operations defined.

### 3.5.a. Walls

**Walls** are contiguous blocks of word-aligned memory used to construct Chinese Rooms out of. Walls are used to installing Books, Doors, Filing Cabinets, Windows, Mirrors, Tables, Logs, and Chinese Room Stack. Walls are created from a *Array List Data Structure* to allow for optional dynamic memory usage.

### 3.5.b. Doors

**Doors** in a *Chinese Rooms* are a *Array List Data Structure*.

### 3.5.c. Mirrors

**Mirrors** in a *Chinese Rooms* are *Contiguous Word-Aligned Memory Blocks* used for *Expressions* and *Interprocess IO Portals* that use *Word-Aligned Hashless B-Sequences*. If you need the highest performance or to perform a Reflection choose a Mirror.

## ii. Memory Classes

Each Chinese Room uses contiguous memory with optional dynamic memory. Memory is abstracted away using c-style pointer offsets rather than pointers. This allows for interprocess communication mechanism to function like the socket mechanism.

## a. Memory Classes

To abstract away the hardware, save memory, and simplify development, Script allows for 4 different memory usage levels (MUL) based upon the size of the unsigned integer used for the buffer. The sizes are 8, 16, 32, and 64-bit labeled MEMORY_CLASS_1 through MEMORY_CLASS_4 respectively.

* **MEMORY_CLASS_1** - Uses an 8-bit unsigned integer for the buffer for systems with approximately 2KB or less memory. 
* **MEMORY_CLASS_2** - Uses a 16-bit unsigned integer for the buffer for systems with more than approximately 2KB RAM. 
* **MEMORY_CLASS_3** - Uses a 32-bit unsigned integer for the buffer for systems with 64KB or more RAM. 
* **MEMORY_CLASS_4** - Uses a 64-bit unsigned integer for the buffer for systems with more than 4GB of data.

## 3.6. Operations

**Script Operations** are **Abstract Stack Machine Functions** implemented as either *Local Procedure Calls*  or *Remote Procedure Calls* that are indexed by a single *UTF-8 Character*. *Script Operations* take a *Packed B-Sequence* or *Word-Aligned B-Sequence*.

### 3.6.a. UTF-8 Format

| Byte 1   | Byte 2   | Byte 3   | Byte 4   | UTF-32 Result         |
|:--------:|:--------:|:--------:|:--------:|:---------------------:|
| 0aaaaaaa |          |          |          | 00000000000000aaaaaaa |
| 110aaaaa | 10bbbbbb |          |          | 0000000000aaaaabbbbbb |
| 1110aaaa | 10bbbbbb | 10cccccc |          | 00000aaaabbbbbbcccccc |
| 11110aaa | 10bbbbbb | 10cccccc | 10dddddd | aaabbbbbbccccccdddddd |

#### 3.6.b. UTF-16 Format

| Bytes {4N, 4N+ 1} | Bytes {4N + 2, 4N+ 3} | UTF-32 Result        |
|:-----------------:|:---------------------:|:--------------------:|
| 110110aaaaaaaaaa  | 110111bbbbbbbbbb      | aaaaaaaaaabbbbbbbbbb |

### 3.6.c. ASCII Operations
Printable ASCII C0 characters, VT, HT, CR, ESC, etc. must be treated as **Whitespace Operations". All Operations that are not Interrupts are executed in FIFO order.

All Automata Implement ASCII Operations 32-63, 91-96, and 123-127, and their functions shall change from Automata to Automata. The ASCII:32 Space Operation gets called from C0 operations when a **Whitespace Operation** is performed.

| Id  | ASCII | Param | Result | Description |
|:---:|:-----:|:-----:|:------:|:------------|
| 0   |  NUL  |  NIL  |  NIL   | No op.|
| 1   |  SOH  |  ESC  |  SEQ   | (VK_LBUTTON) Pushes the *ICAN3 DNS Server*.|
| 2   |  STX  |  NIL  |  NIL   | (VK_RBUTTON) Pushes the *Script Log* onto the stack.|
| 3   |  ETX  |  NIL  |  NIL   | (VK_CANCEL) Starts a new log on the selected device.|
| 4   |  EOT  |  NIL  |  NIL   | (VK_MBUTTON) Disconnect from the Portal.|
| 5   |  ENQ  |  NIL  |  STR   | (VK_XBUTTON1) Sends an enquiry string to the requesting device.|
| 6   |  AWK  |  NIL  |  NIL   | (VK_XBUTTON2) Acknowledges system is responding correctly.|
| 7   |  BEL  |  FS1  |  NIL   | Request to open a Door.|
| 8   |  BS   |  NIL  |  NIL   | (VK_BACKSAPCE) Pops a device off the stack.|
| 9   |  HT   |  NIL  |  NIL   | (VK_TAB) Whitespace Operation.|
| 10  |  LF   |  NIL  |  NIL   | Whitespace Operation.|
| 11  |  VT   |  NIL  |  NIL   | Whitespace Operation.|
| 12  |  FF   |  NIL  |  NIL   | (VK_CLEAR) Performs *Clear Operation*.|
| 13  |  CR   |  NIL  |  NIL   | (VK_ENTER) Whitespace Operation.|
| 14  |  SO   |  NIL  |  NIL   | Interrupt shifts out of expression.|
| 15  |  SI   |  NIL  |  NIL   | *Open Expression Operator*.|
| 16  |  DLE  |  NIL  |  NIL   | (VK_SPACE) Undefined.|
| 17  |  DC1  |  NIL  |  NIL   | (VK_SHIFT) Interrupt pushes DC1-XON onto the stack.|
| 18  |  DC2  |  NIL  |  NIL   | (VK_CONTROL) Interrupt pushes DC2-This onto the stack.|
| 19  |  DC3  |  NIL  |  NIL   | (VK_ALT) Interrupt pushes DC3-XOFF onto the stack.|
| 20  |  DC4  |  NIL  |  NIL   | (VK_PAUSE) Pauses the system and pushes the Log onto the stack.|
| 21  |  NAK  |  NIL  |  ESC   | Requests a packet retransmission.|
| 22  |  SYN  |  NIL  |  ESC   | Pings the system and/or responds to a ping.|
| 23  |  ETB  |  NIL  |  NIL   | Undefined.|
| 24  |  CAN  |  NIL  |  NIL   | Interrupt pushes the Cancel operation onto the stack.|
| 25  |  EM   |  NIL  |  NIL   | Signals the input buffer has run out.|
| 26  |  SUB  |  NIL  |  NIL   | Reports that the previous message was an error message.|
| 27  |  ESC  |  ESC  |  NIL   | (VK_ESC) Starts an interrupt ESC.|
| 28  |  FS   |  NIL  |  NIL   | Pushes the interrupt Filesystem onto the stack (optional).|
| 29  |  GS   |  NIL  |  NIL   | Pushes the interrupt Group onto the stack (optional).|
| 30  |  RS   |  NIL  |  NIL   | Pushes the interrupt Record onto the stack (optional).|
| 31  |  US   |  NIL  |  NIL   | Pushes the Superset onto the stack (optional).|
| 32  |  ' '  |  NIL  |  NIL   | *Whitespace Operation*.  |
| 33  |  '!'  |  NIL  |  NIL   | Pre: *Factorial Operation* Post: *Importantce Operation*.  |
| 34  |  '\"' |  NIL  |  NIL   | Starts processing a key or string. |
| 35  |  '#'  |  NIL  |  NIL   | Implementation specific.  |
| 36  |  '$'  |  NIL  |  NIL   | Implementation specific.  |
| 37  |  '%'  |  NIL  |  NIL   | Performs binary bitwise **Division Operation** on A & B.  |
| 38  |  '&'  |  NIL  |  NIL   | Performs binary bitwise **And Operation** on A & B. |
| 39  | '\''  |  NIL  |  NIL   | Implementation specific.  |
| 40  |  '('  |  NIL  |  NIL   | *Expression Open Operation*.  |
| 41  |  ')'  |  NIL  |  NIL   | *Expression Closure Operation**.  |
| 42  |  '*'  |  NIL  |  NIL   | Performs binary *Multiply Operation* on A * B.  |
| 43  |  '+'  |  NIL  |  NIL   | Performs binary *Plus Operation* on A + B.  |
| 44  |  ','  |  NIL  |  NIL   | Separate Ideas Operation.  |
| 45  |  '-'  |  NIL  |  NIL   | *Flag Operation*.  |
| 46  |  '.'  |  NIL  |  NIL   | *Closure Operation*.  |
| 47  |  '/'  |  NIL  |  NIL   | Duplicate DC2 Functionlity. |
| 48  |  '0'  |  NIL  |  NIL   | Number Parsing Operation. |
| 49  |  '1'  |  NIL  |  NIL   | Number Parsing Operation. |
| 50  |  '2'  |  NIL  |  NIL   | Number Parsing Operation. |
| 51  |  '3'  |  NIL  |  NIL   | Number Parsing Operation. |
| 52  |  '4'  |  NIL  |  NIL   | Number Parsing Operation. |
| 53  |  '5'  |  NIL  |  NIL   | Number Parsing Operation. |
| 54  |  '6'  |  NIL  |  NIL   | Number Parsing Operation. |
| 55  |  '7'  |  NIL  |  NIL   | Number Parsing Operation. |
| 56  |  '8'  |  NIL  |  NIL   | Number Parsing Operation. |
| 57  |  '9'  |  NIL  |  NIL   | Number Parsing Operation. |
| 58  |  ':'  |  NIL  |  NIL   | Performs binary bitwise **XOR Operation** on A : B. |
| 59  |  ';'  |  NIL  |  NIL   | *Matrix Sepration Operator**. |
| 60  |  '<'  |  NIL  |  NIL   | Binary **Greater Than Opeartor** 0 if A == B, negative if A < B, and positive if A > B. |
| 61  |  '='  |  NIL  |  NIL   | Performs binary **Equality Operation** on A + B. |
| 62  |  '>'  |  NIL  |  NIL   | Binary **Greater Than Opeartor** 0 if A == B, negative if A > B, and positive if A < B. |
| 63  |  '?'  |  NIL  |  NIL   | Queries the currently selected Operation for Metadata. |
| 64  |  '@'  |  NIL  |  NIL   | (Automata). |
| 91  |  '['  |  NIL  |  NIL   | (Automata) Start parsing of a Matrix. |
| 92  |  '\'  |  NIL  |  NIL   | (Automata). |
| 93  |  ']'  |  NIL  |  NIL   | (Automata) Finishes parsing of a Matrix. |
| 94  |  '^'  |  NIL  |  NIL   | Performs **Exponent Operation** on **A**^**B**. | 
| 95  |  '_'  |  NIL  |  NIL   | (Automata). |
| 96  |  '`'  |  NIL  |  NIL   | (Automata). |
| 123 |  '{'  |  NIL  |  NIL   | Implementation specific function that is called before SI. |
| 124 |  '|'  |  NIL  |  NIL   | Performs binary bitwise **Or Operation** on A \| B. |
| 125 |  '}'  |  NIL  |  NIL   | (Automata). |
| 126 |  '~'  |  NIL  |  NIL   | Performs binary bitwise **Not Operation** on A \| B. |
| 127 |  DEL  |  NIL  |  NIL   | (VK_DELETE) Performs **Delete Operation**.  |

#### Cache Search Operation

A *Cache Search Operation* is an operation that searches for a locally cached version of an object before consulting the ICAN3 DNS authority.

#### Clear Expression Operation

Clears the current Expression without deleting it.

#### Open Expression Operation

*ASCII SI Operation* is used to open a *Expression Stack Level*. The operation may be hooked using the *ASCII '(' Operation* before calling SI.

#### Close Expression Operation

**ASCII SO Operation** is used to open a *Expression Stack Level*. The operation may be hooked using the *ASCII '(' Operation* before calling SI.

#### Importantce Operation

**Importance Operation** performs  Raises the *Importance Level* for each consecutive ASCII '!' byte.

#### Division Operation

*Division Operation* by default performs a mathematical division of the current object and *B-Sequence Operand*. The operation may be overwritten in non-root context.

#### Multiply Operation

*Multiply Operation* by default performs a mathematical multiplication of the current object and *B-Sequence Operand*. The operation may be overwritten in non-root context.

#### Plus Operation

*Plus Operation* by default performs a mathematical addition of the current object and *B-Sequence Operand*. The operation may be overwritten in non-root context.

#### Subtraction Operation

*Subtraction Operation* by default performs a mathematical subtraction of the current object and *B-Sequence Operand*. The operation may be overwritten in non-root context.

#### Closure Operation

Signals the current automaton to finish processing a word.

#### Separation Operator

*Separation Operator* does nothing by default but may be overridden to allow for faster parsing of *Separation of Ideas*.

#### Exponent Operation
**Exponent Operations** (**Exp Op** or **Exp Ops**) work similarly to math exponents only with A*B operations. **Exp Ops** work by specifying the number of loops **Varint**. If the value of the Varint is **NaN** then it is a **Infinite Exponential Operations** (**IEO**). **IEOs** are functionally identical to while loops. **Loops** are exited prematurely using the **Clear Operation**.

#### Delete Operation

*Delete Operation* 

#### Whitespace Operations

Script is whitespace delimited so tabs and spaces outside of strings are used to start and finish parsing Words.

#### Flag Operation

There are two types of Flag Operations, a **String Flag Operation**, a **Negative Flag Operation**. As the names imply, a String Flag Operation is where a '-' comes before a non-numbers such as:

##### String Flag Operation Examples

```
-f
-*
```

##### Negative Number Flag Operation Examples

```
-123
-0.1
```

This example calls the member at index 64 and passes it a UI4 with a value of 1 and UI8 with the value 2, in CR Script it's not byte encoded so it's like JSON. The function call is not processed until the CR byte is received, or the operation gets canceled upon a timeout and potentially cleared depending on the security profile. The above example required a total of 14 bytes to perform, with 4 wasted bytes after the UI4.

### 3.6.d. Expression Evaluations

Return values must be performed using a Book that is pushed onto the device stack using the ASCII US command 31; also called the US Book. When an evaluated operation has a Return Operation, a subset is created in the US Book, and the address of this newly created evaluated set passed into the calling function in the form of an ESC.

The size of the Set used for the US Set will inherently cap the size of the return value data size of the data limits of the Book size used; 8, 16, 32, or 64-bit values. It is up to the implementation to ensure that you can fit the amount of return data into your buffer! 

#### C++11 Evaluation Example 
```
static const Evaluation e = { “exampleWithReturnTypes”, 
                              Rx<0>::Header, 
                              Tx<2, UI1, UI1> }; 
// Script Call: 64 
// Local system creates entry into US with return address of { 31, 1 
```

### 3.6.e. Interrupt Expression and Operations

Each *Chinese Room* has a single **Interrupt Expression** in the ascii::ESC index. When an ESC interrupt byte is received the *Interrupt Expression* is pushed onto the stack. If this ESC returns a Result this Result must be inserted into the location of the ESC in the B-Stream.

#### Mandatory Single Byte Interrupt Operations

| ASCII | Formal Name         | Description |
|:-----:|:-------------------:|:-----------:|
|  EOT  | End of transmission | Disconnects from the host. |
|  CAN  | Cancel              | Cancels the current Expression being scanned. |

### e. Device Controls 1-4

Device Controls 1 through 4 are the ASCII DC1, DC2, DC3, and DC4 Operations. These Operations are directly mapped the VK_SHIFT, VK_CONTROL, VK_ALT, and VK_PAUSE buttons on the keyboard. For left and right control, alt, and shift buttons, if either is pressed it will trigger a single VK_SHIFT, VK_CONTROL, or VK_ALT control signal.

#### DC1 - XON -VK_SHIFT

DC1 must be a device with Root scope of the Door. This is analogous to the Each door may have a different root device, allowing for different privilege levels.

#### DC2 - This - VK_CONTROL

DC2 must be a device with the scope of the Door leading to the origin system of the Terminal. This room may have multiple terminals that lead to it, so the default index must be index 64 or ASCII ‘@’.

#### DC3 - XOFF - VK_ALT

DC3 must be a device that does nothing by default. XOFF may be overridden by the user for application specific purposes.

#### DC4 - App - VK_PAUSE

DC4 must be a device that does nothing by default. DC4 may be overridden by the user for application specific purposes.

## f. Reset Operations

Reset Operations are operations that required the slot in the Chinese Door to be closed. This is typically something like remote firmware updating. Each implementation is responsible for initializing the system and proving The Chinese Room Group Automata Theorem.

## iv. Operation Quality of Service 

For all operations that return NIL, there is no checking to see if a function call made. Quality of Service (QoS) is performed using ESC Evaluation. Each Operation with a return value gets a 16-bit function call index attached to it, which is then used to throw an error if the return arguments were not received. 

## a. Message Delivery Retry

Each time a data transfer is initiated, a Book with a 

### b. Message Receipt

Each message has attached to it a return address. If the message is marked as having a

### c. Message Ordering

Message ordering is performed using a Library and function calls.

### d. Observed Operations

Some Operations may be observed by a list of Observers. When an Operation is Observed, any time any of the operation is called, the Observer will report it's changed to the broker using an ESC. 

### e. Handling Errors

Errors must be handled before calling automated Operations.

## 3.7. Portals
 
A portal is a connection that connects two or more rooms. The following is a short list of some of the officially supported protocol transport layers. This is a living document that will be standardized many times thus do not expect this to be the only Portals; as that would be silly.

## 3.7.a. Configurations

#### Room-to-Room Portals

Room-to-Room (R2R) Portals are connections from one Chinese Room to another without any network in between. SPI and UART are primary examples. In these cases, synchronization is different, and often dependent on the specific UART hardware. Due to Script's ESC, Script can be streamed serially without the need for any special hardware to start the sequence or control traffic. Often is the case with devices with non-ideal electronic components, the connection will sometimes cut out, and junk data will get streamed to the target. In this situation, streaming a stream of NIL commands will. Sometimes a target will be expecting much more data streamed to it, so to snap the device out of it, an interrupt method is required. There is a different interrupt protocol for each communication protocol. 

#### Hallway Portals

Hallways connect multiple rooms. For each hallway, there exists a Slot that broadcasts messages to each Door using an ASCII Observer Data Type.

### 3.7.b. 

#### UART

UART ports operate like a **Abstract Serial Port** with a *Imperfect Transmission Line*. For UART transmission lines Script uses the same interrupt system as the DMX512 Protocol, the difference being rather than 512 bytes an ESC is sent.

#### SPI

SPI connections operate similarly to **UART Portals**. Interrupts are triggered with the SPI Chip Select pin.

#### I2C

Devices connected to I2C, Serial, and SPI do not require additional security measures. These are hard-wired devices so they are assumed to be a slave-master relationship.

#### CAN

Devices connected to I2C, Serial, and SPI do not require additional security measures. These are hard-wired devices so they are assumed to be a slave-master relationship.

#### Bluetooth

Bluetooth connections operate similarly to **UART Portals**.

#### UDP

User Datagram Protocol is designed to run over less than ideal network conditions and may have dropped packets. UDP packets have packet size limitations of up to 64KB. UDP does not have an interrupt feature because each packet is considered a **Monoid Packet**.

#### Interprocess

Inter-process communication is assumed to be a secure connection without data loss, but this behavior is not guaranteed.

---

# 3. Security

Script is a mid-level protocol that runs on most communication protocols, and security is handled differently for different protocols.

## 3.1. Encryption

Script uses DTLS 3.1. Please see [https://tools.ietf.org/html/rfc4347](https://tools.ietf.org/html/rfc4347) for details.

## 3.2. Authentication


## 3.3. Detecting Abnormal Behaviors

Abnormal behavior can be recognized by checking the Integrity of ESC

### 3.3.a. Integrity of Escape Sequences

ESC must be checked for integrity before calling the operation if using an insecure transmission line.

### 3.3.b. Detecting Compromise of Automata and Automatons

Compromised daemons and agents can be detected by monitoring. 

* Invalid Operations.
* Timing out during Operations. 
* Not closing ESC. 
* Losing low-level connection link. 
* Malformed UTF-8 strings. 

It is out of the scope of Script to detect variables that are out of range for parameter inputs in Operations.

### 3.3.c. Detecting Compromise of Automata and Automata

## 3.4. Reporting Abnormal Behaviour

### 3.4.a. Reporting Compromised Automatons

Automatons cannot handle Automata errors and must report them directly to another Automaton.

### 3.4.b. Reporting Compromised Automata

Compromised Automata shall be reported to the Intergalactic Council of Artifical and Natural Neural Nets (ICAN3) for immediate removal from the Intergalactic Internet Service Providers (IISP) distributed hash table. 

## 3.5. Security Profiles

Security profiles are used to group sets of security profiles into understandable categories. The official structure has not been set, but it is current **Low, Medium, High, and Vital Security Levels**.

## 3.6. Slave Profiles

A slave device assumes that there is another Automaton or Automata performing the security role.

## 3.7. Conformance Targets

Script has two currently supported conformance targets: Automaton and Automata.

### 3.7.a. Automaton

A target is certified to be a Script Automaton if the requirements for Section one and two are met. Automatons must implement functions 0 through 31.

### 3.7.b. Automata

A target is certified as a Script Automata if the requirements of Section One, Two, and Three are meet. Automata must implement functions 32 through 63.

---

## 4. Universal Addressing and Polar IP Addressing

**Universal Polar IP Addressing**, **Universal IP Addressing**, **UIP Addressing**, or **UIPA** is the Telemetry aspect of Script; it is a method of Addressing physical and Internet Protocol Addressing that works identically on every planet and can be used to route internet signals around the universe. Before we talk about a UP Addressing it helps to see a map of the internet wires on Earth. Here is Earth's Internet Superhighway in the year 2017 center about 0 degrees longitude.

![Earth's Internet Superhighway in the year 2017](http://img.labnol.org/di/undersea_cable_map.png)

The method uses a minimum of a 5 to 40 byte IP Address that conveys latitude, longitude, and height above or below sea level in the minimum unit of one-degree longitude and latitude. Exact precision is possible using varints and the **Least Significant Longitudinal Unit**, a standard metric unit used to represent the height above or below sea-level in terms of one-degree longitude at the equator.

## 4.1.  Longitude and Latitude

Latitude and longitude are useful to know in an IP Address because it helps the system route signals to the fastest possible routes through the network.

```
         Longitude           |             Latitude
                             |
        /---> -180           |            /----> 90
       /      _  _           |           /      _  _
      /    =        =        |          /    =        =
     /   =            =      |         /   =            = 
  0 |  =     North     =     |      0 |  = _____________ = 
    |  =     Pole      =     |        |  =    Equator    =
     \   =            =      |         \   =            = 
      \    =        =        |          \    =        = 
       \     ~  ~            |           \     ~  ~
        ---> +180            |            ---> -90
```

### 4.1.a Haversine Formula

Haversine Formula's is used to calculate 3D arc lengths using polar coordinates with a known radius.

* Let power be a function that takes two real number parameters (a, b), and returns *a to the power of b*.
* Let L = degrees_longitude = L_2- L_1
* Let l = degrees_latitude = l_2 - l_1
* Let a = power (power ((sin (l / 2), 2) + cos (l_1) * cos(l_2) * (sin(L / 2), 2)
* Let c = 2 * atan2 ( sqrt(a), sqrt(1 - a) ) 
* Let d = R * c

## 4.2. Most Longitudinal bit

A Most Longitudinal bit (MLb) is a metric unit measured in meters per Most Significant bit (M/MSb) and defined by the arc length of one-degree longitude at the equator per MSb. The MLb is used to route signals to orbiting satellites, aircraft, ground, and submarine Script Networks. It is used to compress the addresses height above or below sea level into classes such as orbiting spacecraft, ground networks, and submarines.

##4.3. Universal Address Format

The Universal Address Format (UAF) consists of a 5 integer values for **Longitude, latitude, Height, Radius, and Angle** (**LlHRA**) above or below sea level. The *UAF* uses a data compression technique called *MSb Variant Encoding* to create a **Varint**, which uses the *Most Significant bit* to signal whether to load another octet consisting of 7 more MSb plus one stop bit in the MSb. Varints are used to give exact precision with up to address length cap, and can also be used for transmitting ultra-precise laser signals and receiving sub-centimeter level accurate GPS coordinates.

Polar coordinates are used in 2D polar subnets in order to sort systems based on fastest to slowest connections in a *Star Configuration*. The closest you are to the center of the circles, the faster the internet runs by the natures of light speed electrical signal propagation. Varints allow for up to 64-bits for *LlHRA*.

### 4.3.a. Universal Address Format Packet

|  b39  | b38-b32 |  b31  | b30-b24 |  b23  | b22-b12  |  b14  |  b13-b5   |  b_4  | b_3-b_0 |
|:-----:|:-------:|:-----:|:-------:|:-----:|:--------:|:-----:|:---------:|:-----:|:-------:|
|   0   | Radians |   0   |  Radius |   0   | Latitude |   0   | Longitude |   0   | Height  |
|       |   (-)   |       |   (+)   |       |   (-)    |       |   (-)     |       |   (-)   |
|       |    A    |       |    R    |       |    l     |       |    L      |       |    H    |
|       | Varint  |       |  Varint |       |  Varint  |       |  Varint   |       | Varint  |
| 1 bit | 7 bits  | 1 bit |  7 bits | 1 bit |  9 bits  | 1 bit |  8 bits   | 1 bit | 4 bits  |

* Key: (+) means unsigned and (-) means signed.

### 4.3.b. Address Ranges

All address ranges with (longitude greater than +180 or less than -180) and (latitude greater than +90 or less than -90) are reserved for authoritative endpoints. All address ranges with hight equal to -32 and height_varint_bit belong to *off-planet addresses*. Most *off-planet address* require very precise coordinates, so each *Interstellar Internet Route* shall have a minimum number of varint bytes required of each type.

## 4.4. Off-planet Signals

All off-planet signs are routed using the UAF Height Value of all logic level 1(s). For a 5-byte packet, this is a value of -16. When this Height is detected, the signal gets routed to one of 64800 possible directions based on 360 degrees longitude times 180 latitude. Currently, no starships exist for this task but they are being designed by the Kabuki Starship team; the open-source organization behind Script.

---

# 5. ASCII Distributed Nomination System

The **ASCII Distributed Nomination Systems** (**ASCII DNS**) is a technology for the fair promotion of unique key domains to the **Planetary Namespace** (i.e. ".com websites"). It's designed to make .com a thing of the past. In ASCII DNS, keys without and .tags are Planetary in scopes, meaning they go to the DNS Authorities for that planet.

## 5.1. ASCII Internet Guilds

The ASCII  Internet Guilds (IG or IGs) are close or loosely associated groups of people who provide the internet. It is designed to be an equalizing flexible structure that does not discriminate against people based on income. The ASCII IG System is built around the concept of a *registered entity*, which could be a human, business, organization, government, alien, AI, etc; it is an entity that is legally able to sign a legally binding contract under a Government. Every registered entity is a **ASCII Guild Member** that operates under the **me DNS Service**.

### 5.1.a. Government

A tree structure of one or more levels of hierarchies of *ICAN3 Recognized Governments* that provide the **gov DNS Service**. A *registered gov entity* must be a member of one or more Guilds and may not be a member of an Organization. The top-level DNS is "ican3.gov". ICAN3 more like a free open-source engineering consultant board for *Guild Members* than an elected government. ICAN3 has no political power other than as a technology infrastructure advisor and provider role.

### 5.1.b. School

An accredited school that provides the **edu DNS Service**. A *registered edu entity* must be a member of a *Guild*.

### 5.1.c. Organization

A tree hierarchy of one or more levels of hierarchies of Organizations of **registered entities** that provide DNS and uses the **org DNS Service**. Every Organization is required to be a member of a Government but entities of *Governments* may not be members of *Organizations*. *Organizations* that exist without *Governments* are by definition a *Government*. An IISP is an example of an organization.

## 5.2. Geographic Coordinate Grid Guild
There is one **Geographic Coordinate Grid (GCG) Guild** per one-degree longitude and latitude. There is a maximum of 2,008,800 (= (360 longitudes * 180 latitudes) * 32 heights) GCG Guilds on every planet, most of which are **uninhabited** meaning there is no internet there.

### 5.2.a. GCG Guild Example

There is an imaginary single boat running the only Script network an Ocean on some planet. This boat automatically becomes the *Local GCG Guild* and *Local DNS Authority* with UP IP address 0.0.0.0.1. An assault craft comes with the slower internet than the boats. This assault craft then becomes 0.0.0.0.0.2 A starship shows up with a **Intergalactic Internet Hub** (**IIH**) that is much faster. This starship then becomes 0.0.0.0.0.1, the boat becomes 0.0.0.0.0.3, and the assault craft becomes 0.0.0.0.3. A second boat then comes with a Script Network that is the same speed as the boats. This boat then becomes 0.0.0.0.0.3 the assault craft becomes 0.0.0.0.4. A second starship shows up with an IIH. This ship then becomes 0.0.0.0..2, shifting all of the addresses above them up one. This process continues with each network self-optimizing in priority of fastest connections.

In order to keep track of the change in IP Addresses, each Script Network must keep a **UPI Address Forwarding Table**. This is a table used for forwarding packets to the correct destination when there is peer churn and nodes come in and out of the system. *Guild Keys* are then used to ensure the identity of the correct recipient.

## 5.3. ICAN3 DNS Authority Hierarchy

The *Intergalactic Council of Artifical and Natural Neural Nets (ICAN3) DNS Authority* operates under the key **ican3.gov**. ICAN3 is a massively parallel AI supercomputer Chinese Room and Group Automata distributed around the universe. ICAN3 uses Artificial Intelligence and Machine Learning (AIML) to optimize the internet and provide free and democratized AIML to the world through *Intergalactic Internet Service Providers (IISP)*. *IISPs* provide supercomputer time for the **ICAN3 Authorities**. Each *IISP* and it's subscribers are a member of a *Internet Guild* as well as the *ICAN3 Governance*, which is in turn governed by the local government in that *GCG Guild*. If multiple governments have land claims in that grid, all governments will be part of that *GCG Guild*.


```     
                 _________
                 | ICAN3 |
                 |   L0  |
                 |_______|
          ___________|_____________
          |                       |
      _________               _________   
      | SDNSA |               | SDNSA |
      |   L1  |               |   L1  |
      |_______|               |_______|
    _____|______             _____|______
   |            |           |           |
_________   _________   _________   _________
| LDNSA |   | LDNSA |   | LDNSA |   | LDNSA |
|   L2  |   |   L2  |   |   L2  |   |   L2  |
|_______|   |_______|   |_______|   |_______|
    |           |           |           |
   ...         ...         ...         ...
```

## 5.4. Registering an Internet Guild

Registering a *Internet Guild* requires a server computer with fixed *UP IP Address*. This server is responsible for resolving DNS Queries for the *guild*.

## 5.5. Key Promotion

Keys are promoted through the *Internet Guilds*. Each registered entity gets a free web page that is used by free open-source ad-free social networking software. There can only be a single unique key per *ASCII Guild* and *Guild Member*. Keys are promoted to the *Planetary Namespace* on a *Most Unique Hits Basis*. Hitcounts are tracked through the *Local ICAN3 Authority*.

## 5.6.. DNS Caching

The **Local DNS Authority** (**LDNSA**) is located at address 0.0.0.0.1. In Chinese Rooms expressions are indexed with printable Unicode characters and 0 is a no-op command. 0.0.0.0.1 gets turned into 4 no-ops and a single ASCII SOH Operation that pushes the Library onto the *Expression Stack*. If the key doesn't exist in the Local Cache, the DNS Query is passed on to a *Superior DNS Authority*, if the key does not exist in its cache it will be passed on to the next highest up authority until it is either resolved or returns a **Key Not Found Error**. All Automata have a cache and *Script Automata* shall regularly check with *Superior DNS Authorities* to update and remove keys.

DNS Caching is built into the Script Protocol using Libraries and Books in the Chinese Room, which are like Python dictionaries that can contain nested Books. Script defines for 64-bit, 32-bit, and 16-bit Book sizes to optimize cache performance and query performance. Libraries are a special data structure that allows data to be hot-swapped to cache-aligned pages. The Chinese Room runs on any computer using the Group Automata Theorem and Kabuki Toolkit. The inner workings of the DNS cache are beyond the scope of this document and will be detailed in further Script Manuals.

# 6. Script Network

The **Script Networks* are composed of only open-source hardware, firmware, and software for running the *ICAN3*. All hardware and firmware are 100% open-source; licensed under *Apache 2.0 License and Compatible Licenses*. Source code can be found at [https://github.com/kabuki-starship](https://github.com/kabuki-starship) and [https://github.com/kabuki-starship/kabuki-toolkit](https://github.com/kabuki-starship/kabuki-toolkit).

## 6.1. Packet Exchange Protocol

All ASCII Packet Switching Networks use Script Escape Sequences (ESC). When a Router is ready to receive an ESC it sends a notification of how many bytes are available in it's window to the endpoint.

### 6.1.a. Example

1.) Let **router** be a Script Router.
2.) Let **host** be a *Script Endpoint*.
3.) The example begins by router opening up a *Window* between the router and host and the router sending a *Varint*.

## 6.2. Hashed Route Addressing

ASCII Routers use **Hashed Route Addressing** that enforce each *ASCII Router* to tack on it's routing address to the end of the packet along with multiplying the *16-bit Prime Multiple Hash*.

### 6.2.a. 3-Way Handshake Example

@todo Change from IPv4 to UP IP Addressing

1. Let **host_a** and **host_b** be *Chinese Rooms* connected through a serial connection or package switched network.
2. Let **host_a** and **host_b** exchange packets of size 1 byte and ** be 16-bit prime multiple hashes of the packets with single bytes.
3. Let └¿�☺ be the IPv4 address 192.168.0.1 of **host_a** and ☻�¿└ be the address from **host_b** to host_a**.
4. Let └¿�☻  be the IPv4 address 192.168.0.1 of **host_b** and ☺�¿└ be the address from **host_a** to **host_b**.
5. Let **A**, **B**, and **C** be a generic 3-way handshake on a generic application in some generic upper-level communication protocol over Script.
5. **host_a** initiates a connection handshake by sending the sequence of bytes:
    * ☺└¿�☻A**
6. **Script Router** automatically adds the inverse router return address, each stage executing the Script Hash Function to create the final byte sequence:
    * ☺└¿�☻A**☺�¿└**
7. **host_b** response from the handshake with the sequence of bytes:
    * ☺└¿�☺B☻�¿└**
8. **Script Router** adds return address and hash:
    * ☺└¿�☺B**☻�¿└**
9. **host_a responds with the connection response with the sequence of bytes:
    * ☺└¿�☻C**
10. **Script Router** adds return address and hash:
    * ☺└¿�☺B**☻�¿└**
11. **host_a** and **host_b** are now connected.

## 6.4. Congestion Control Table

The **Congestion Control Table** (**CCT**) is an array of 2^16 (65536) time slices of 15-bit integers per day offset from midnight. Each value represents the average load of the network from 0 through 32767. This value is then translated directly into the maximum length of a *ASCII Packet*. Endpoints may request a copy of the CCT using the *ENQ Operation*.

Upon opening a *Packet Portal* between a *ASCII Router* and *ASCII Endpoint* the router sends the endpoint the 15-bit maximum packet size. The end-point then readjusts it's *US Book Header Entries* once per time slice.

### 6.4.a. Memory Footprint

* *60 (seconds/minute) × 60 (minutes/hour) × 24 (hours/day)* = ***86400 (seconds/day)***
* *(86400 seconds/day) / 2^16(samples/day* = ***1.318359375 (seconds/sample)***

| One Day's Memory | One Week's Memory | One Year's Memory |
|:----------------:|:-----------------:|:-----------------:|
|      128KB       |        1MB        |      46.976MB     |


