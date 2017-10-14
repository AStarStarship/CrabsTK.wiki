# 0. Overview
Searle's Chinese Room, Interposes, and Telemetry Protocol (Script) is a communications protocol, set of data structures, functional programming environment, and abstract algebra automata created from AI philosophy and mimicry sciences. The Chinese Room is 100% portable to almost any microprocessor, including manual pen and paper automata, and is optimized to run on memory constrained systems. The Chinese Room works over any communication protocol with DTLS support.

### A. Organization 
This document is organized into four primary sections: Script Data Types, Chinese Room Abstract Stack Machine, and Verification.
## B. Table of Contents
0. Overview
    A. Organization
    B. Table of Contents
1. Introduction
    A. Author
    B. License
    C. Terminology
    D. CR Script
    E. Recursive Definition of Script
2. Script Data Types
    A. List of Types
    B. Boolean Types
    C. Integers
    D. Varints
    E. Floating-point Numbers
    F. Timestamps
    G. Arrays
    H. Addresses and Strings
    I. Hash Function
    J. Hierarchical Data Types
        i.   Escape Sequences
        ii.  Books, Bags, and Sequences
3. Chinese Room Group Automata
    2. Operational Behavior
    3. Memory Usage Levels
       i.   Memory Usage Level 1
       ii.  Memory Usage Level 2
       iii. Memory Usage Level 3
       iv.  Memory Usage Level 4
    4. Sequence Headers
       i.   Rx Sequence Header Format
       ii.  Tx Sequence Header Format
    5. Portals
    6. Script Operations
       i.   Automaton Operations
       ii.  Automata Operations
       iii. Return Values
       iv.  ESC Interrupt Procedures
    7. Device Controls
        i.   DC1 - XON
        ii.  DC2 - Self
        iii. DC3 - XOFF
        iv.  DC4 - User
    8. Door Closing Requests
    9. Script Networks
        i.   PP Connections
        ii.  Hand Shake Procedure
        iii. Initial Connection
        iv.  UDP
            1. Distributed Ring Hash Tables
    10. Serial Connections
        1. Supported Portals
            i.   I2C
            ii.  Serial
                a. MAB Interrupt 
            iii. SPI
                a. SPI Interrupt
            iv . Bluetooth
    11. Interprocess Mechanisms
    11. Procedure Call Quality of Service 
        1. Message Delivery Retry
        2. Message Receipt
        3. Message Ordering
        4. Observed Sets
        5. Handling errors
4. Security
    A. DTLS/SLL
    B. Authentication of Automata by Automatons
    C. Authentication of Automatons by Automata
    D. Integrity of Escape Sequences
    E. Detecting Compromise of Automata and Automatons
        i.   Detecting Abnormal Behaviors
        ii.  Reporting Compromised Automata
    F. Security Profiles
    G. Slave Profiles
    H. Conformance Targets
        i.   Automata 
        ii.  Automaton

## 1. Introduction

### A. Author 
Cale Jamison McCollough

### B. License 
Copyright 2015-2017 (C) [Cale McCollough](mailto:cale.mccollough@gmail.com) 

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at:
* [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

### C. Terminology 
* I2C – Inter-IC bus is a serial bus protocol like SPI and UART (@wiki I2C Bus). 
* SPI – SPI is a serial port bus like I2C and UART (@wiki SPI Bus). 
* UART or Serial Port – A standard universal asynchronous receiver/transmitter serial port bus like I2C and SPI (@wiki UART) 
* Inter-process Communication – Taken from Wikipedia: Inter-process Communication - In computer science, inter-process communication or inter-process communication (IPC) refers specifically to the mechanisms an operating system provides to allow processes it manages to share data. Typically, applications can use IPC, categorized as clients and servers, where the client requests data and the server respond to client requests. Many applications are both clients and servers, as commonly seen in distributed computing. Methods for achieving IPC are divided into categories which vary based on software requirements, such as performance and modularity requirements, and system circumstances, such as network bandwidth and latency. (@wiki Inter-process),  
* Script Atomaton – A single threaded process, background process, app, or state-based machine under the control of an Automata. 
* Script Automata – .
* Script Agent – A Script agent refers to either a Script Automaton or Automata. 
* Script Portal –A serial or packet switched communication link between two Chinese Rooms. 
* UDP – Universal Datagram Packet. 

## D. CR Script 
Most of the examples in this document are written in CR Script, which is a human-readable version of Script. CR Script gets translated directly into Byte-encoded Chinese Room A*B Parameters. Numbers can be transferred either in decimal, binary, true/false, or in hexadecimal format. Please read the Data Types section below if you are not familiar with the script as the section is both a Script Data Types and CR Script tutorial in one.

## E. Recursive Definition of Script
Script, and all formal intelligence, can be recursively defined as follows:

* Let an **automata** be composed of **automatons**.
* Let a **Chinese Room** be an *Abstract Stack Machine (ASM)* able to reset to the **initial state** and run **automata** with **Script Operations** indexed by a single *Unicode character*.
* Let **A** be a set of states in a state machine that composes a **Chinese Room**.
* Let **B** be a set of abstract parameters in the form of a byte stream of **Script Data Types**.
* Let * be an abstract binary operation on sets **A** and **B**.
* Let **on** be a set of states where a **Chinese Room** is accepting **words**.
* While in the **on** state, **A** = **A** * **B**.
* Syntax changes semantics, thus **A** has no *commutative property*.
* **A** has an *inverse*, **A^(-1)**, in the form of a reset **Script Operation**, thus (**A** * **B**)(**A^(-1)**) = **A**.
* All *ASMs* have *total function*.
* **Conclusion**: **A** has *totality*, *associative*, *identity*, *inverse* *properties* but no *commutative* *property*, thus **A** is **group** in structure and **Chinese Room** is a **group automata**, or **Many Robots**:
    * *Group Automata*
        * **组自动机**
        * *Zǔ zìdòng jī*
    * *Many Robots*
        * **许多机器人**
        * *Xǔduō jīqìrén*

# 2. Script Data Types 
Script Set Elements are composed of the 28 plain-old-data (POD) Types and 4 Hierarchical Data (HD) Types. Implementations may support one or more of the Script Data Types. Most types are just strings, integers, floating point numbers, and arrays. Varints are variable length loosely compressed integers, Escape Sequences are just a strings of sets, and Sets are just sets of data. All data types are portable across all modern microprocessors and manual pen and paper automatons.

## List of Types 

| ID | Type | Alt Name  | Width  | Description |
|:--:|:----:|:---------:|:------:|:------------|
| 0  | NIL  | null/void |    0   | Nil/null/void type.|
| 1  | SOH  |  Address  |  <=N   | An address of a Script device or function stored as a string.|
| 2  | STX  |  String   |  <=N   | A UTF-8/ASCII string.|
| 3  | SI1  |   int8_t  |   -1   | An 8-bit signed integer.|
| 4  | UI1  |  uint8_t  |    1   | An 8-bit unsigned integer.|
| 5  | BOL  |   bool    |   -1   | A non-zero false boolean variable.|
| 6  | SI2  |  int16_t  |   -2   | A 16-bit signed varint.|
| 7  | UI2  | uint16_t  |    2   | A 16-bit unsigned integer.|
| 8  | HLF  |   half    |    2   | A 16-bit floating-point number.|
| 9  | SI4  |  int32_t  |   -4   | A 32-bit signed varint.|
| 10 | UI4  | uint32_t  |    4   | A 32-bit unsigned integer.|
| 11 | FLT  |   float   |    4   | A 32-bit floating-point number.|
| 12 | TMS  |  Time_s   |   -4   | A 32-bit second since epoch timestamp.|
| 13 | SI8  |  int64_t  |   -8   | A 64-bit signed integer.|
| 14 | UI8  | uint64_t  |    8   | A 64-bit unsigned integer.|
| 15 | DBL  |  double   |    8   | A 64-bit floating-point number.|
| 16 | TMU  |  Time_us  |   -8   | A 64-bit microsecond since epoch timestamp.|
| 17 | SV2  |  int16_t  | -1 - 3 | A 32-bit signed varint.|
| 18 | SV4  |  int32_t  | -1 - 5 | A 32-bit signed varint.|
| 19 | SV8  |  int64_t  | -1 - 9 | A 64-bit signed varint.|
| 20 | UV2  | uint16_t  |  1 - 3 | A 32-bit unsigned varint.|
| 21 | UV4  | uint32_t  |  1 - 5 | A 32-bit unsigned varint.|
| 22 | UV8  | uint64_t  |  1 - 9 | A 64-bit unsigned varint.|
| 23 | AR1  | Array-1   |    N   | An array of up to 2^8-1 like primitive types 2-14.|
| 24 | AR2  | Array-2   |    N   | An array of up to 2^16-1 like primitive types 2-14.|
| 25 | AR4  | Array-4   |    N   | An array of up to 2^32-1 like primitive types 2-14.|
| 26 | AR8  | Array-8   |    N   | An array of up to 2^64-1 like primitive types 2-14.|
| 27 | ESC  | Sequence  |    ?   | An atomic escape sequence expresion of Script procedure calls.| 
| 28 | RS   |   File    |    N   | A set with up to 2^30-1 members and less than 2^63 bytes data.| 
| 29 | GS   |  Group    |    N   | A set with up to 2^14-1 members and less than 2^31 bytes data.| 
| 30 | RS   |  Record   |    N   | A set with up to 2^14-1 members and less than 2^15 bytes data.| 
| 31 | US   |   Unit    |    N   | Used to break sets into packets.| 

### List of Types Key 
| Width | Description | 
|:-----:|:-----------:| 
|  -X   | Signed integer type.| 
|   ?   | Type of unknown size.| 
|   N   | Has pre-specified buffer of size N bytes.| 
| <=N   | Has pre-specified buffer of size N bytes but can use less than that.| 
 
## B. Boolean Types 
Boolean types in Script are represented with a single byte signed 2's complement integer where zero is false and all other values are true. Script implementations may also use ASCII 'T', 't', 'F', 'f', 'Y', 'y', 'N', and/or 'n' chars as boolean true/yes or false/no.
```
BOL 0
BOL 1
BOL -127
BOL T
BOL t 
BOL F
BOL f
BOL Y
BOL y 
BOL N
BOL n
```

## C. Integers
Script supports both traditional 8, 16, 32, and 64-bit signed 2's complement integers and unsigned uncomplemented integers.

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

## D. Varints 
Variants are MSb variant are compressed using MSB-encoded signed and unsigned 1-to-9-byte variable-length integers. Varints use the MSb of each byte to determine if another byte is to be loaded. This allows values less than 128 to be sent using only one byte, 14-bit values in two bytes, 21-bit values in three bytes and so on.  

Both Signed and Unsigned Varints must use the most significant bit asserted is used to marks if another byte is loaded. All Script implementations shall represent signed varints as uncomplemented integers with the sign bit in the LSb. Varints may be stored uncompressed in This Room.

```
UV2 128; = 0b0000_0001_1000_0000 
UV2 255; = 0b0000_0001_1111_1111 
SV2 -64; = 0b0011_1111
```

## E. Floating-point Numbers 
Script supports, 16, 32, and 64-bit floating-point numbers, also called half, float, and double precision float-point numbers. Floating-point numbers do not lend themselves very well to varint compression, so using a 16-bit floating-point number can dramatically improve performance when low-precision is needed. 

```
HLF 0.0     ; Use a HLF to save memory and bandwidth! 
FLT 0.1     ; Wastes a lot of space! 
DBL -0.1    ; Wastes a whole lot of space!
```

## F. Timestamps 
There are two types of timestamps, a 31-bit Unix timestamp, and 63-bit microsecond timestamp in C++11 chrono format. Human-readable dates are in the following formats: 

```
TMS YYYY-MM-DD@HH:MM:ss 
TMU YYYY-MM-DD@HH:MM:ss:uu 
 
; Date ---v         v—-Minutes 
TMS "2016-07-13@15:39:23" 
;        Hours--^        ^--- seconds 
; Date ---v  H--v  v-—Min. v-- microseconds 

TMU "2016-07-13@15:39:23:999" 
;        Hours--^     ^--- seconds 
```

## G. Arrays 
Arrays can only be created out of like primitive types, and cannot contain strings or hierarchical types. To create an array of strings, use a book. There are 4 types of arrays for 8, 16, 32, and 64-bit sizes. The size of the array is determined by the number of elements times the size of each element.  All implementations shall use a single array element to store { max_number_of_elements, number_of_elements } as the first two elements in the specified order. All Script Implementations shall calculate the size of Arrays with the formula: **max_number_of_elements** * **number_of_elements** * **size_of_type_in_bytes**.

### Array Example 
```
AR1 3 UI1       ; Creates an array of 3 unsigned bytes. 
   1, 
   2, 
   3,           ; Commas are allowed on the final element. 

AR2 2 HLF       ;  
   0.1,         ; A half is perfect for low-precision numbers like 0.0 and 0.1. 
   0.0 
```

### Example of Array with Errors 
```
AR1             ; Too many members to fit in a byte! 
   1,024,       ; 1024 is too big for UI1. 
   2, 3, 5, 

AR2 2 HLF       ; Previous array does not contain 256 items! 
   0.1, 
   0.0, 
   0.3          ; Too many members! 
    
AR1 1 RS       ; Cannot contain Hierarchical data types! 
```

## H. Addresses and Strings
Script supports ASCII nil-terminated strings with optional UTF-8 support, as well as strings denoted by “double quotes” with '\"' escape sequence char that may also be terminated by a nil-termination char. A Script implementation may enforce strict Unicode compliance. An Address is no different than a string other than it does not need double quotes because it may not contain whitespace.

```
SOH 123                 ; Address of two stack pushes 49->50 and a function call 51.
STX "\"Double Quotes\"" ; String that reads "Double Quotes".
```

## I. Hierarchical Data Types 
Hierarchical data types (HDT) have one or more levels of hierarchy. There are hierarchical types, an Escape Sequence (ESC), three Set types with three Subset types each. Hierarchical levels are terminated using either an ASCII BS (index 8). For an example, see the Escape Sequence Example below. 

### i. Escape Sequences
An Escape Sequence (ESC) in Script is a carriage return (ASCII CR) terminated finite sequence of atomic stack operations. ESC are composed of sequences of Address(s) that address the next set operation on the stack, and arguments for parameters to Script Expressions.

The expression can be terminated at any point above in the base of the stack using the ASCII CR (Carriage Return) command. When the CR command is used, all of the operations are popped off of the stack.

#### Escape Sequence Example
```
; Hierarchy Description: 
; Let ‘A’ be a device named “A” that contains a single sub-device at index 
; ‘B’ named “dev”. 
; Let ‘B’ be a sub-device of “A” in index ‘B’ that has a function ‘foo’ at 
; index ‘D’ that takes a UI1 and returns NIL. 

DC3 A B D 1 CR           ; DC (vk_space) pushes XON ESC onto the stack.
                         ; and CR pops both A and dev off the stack.
 17 BS                   ; Index 17 also pushes DC1 onto the stack.
 “A” dev BS              ; “A” with quotes is the string “A”. 
                         ; BS pops “A” off the stack.
 ESC A BS                ; ESC can be nested.
  ESC “A” “foo” 1 FF     ; FF deletes & overwrites the current ESC.
   A foo 1 DEL           ; foo doesn't need quotes & DEL deletes current ESC.
CR CR                    ; Please note there is one CR per ESC.
0xXXXXXXXX               ; followed by a 32-bit hash to verify data integrity.
```

When writing to the ESC the implementation must keep track of how many bytes 
have been written, and upon writing the ESC to the Data section of the Set, it 
must record the length of the set at the beginning of the data section.

### ii. Books, Bags, and Sequences
Sets are like Python key-value dictionaries composed of the 32 Script types that may or may not have a Table of Content (TOC) that contains key-type-value or type-values tuples. Sets contain Subsets that are offset using signed 2's complement integers. Sets share a standardized portable data structure that facilitates four (intended) configurations: books, bags, sequences, and graphs. Sets use contiguous memory, meaning all of the bytes are side by side and there are no pointers only offsets, with the exception of graphs.

#### Set Data Structure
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

### I. Hash Function
The Chinese Room uses the same prime multiple hash function for everything, the only difference being the prime multiple used, which is the magic 16, 32, and 64-bit primes; which means the largest prime that fits in that data type width.

#### 

```
hash16_t Hash16 (char c, hash16_t hash) {
    hash16_t cprime = c * 65521;
    return cprime + hash;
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

hash32_t Hash32 (char c, hash32_t hash) {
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

hash64_t Hash64 (char c, hash64_t hash) {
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

### ii. Books, Bags, and Sequences
There are 3 sizes of Sets named after ASCII C0 Codes, File (FS), Group (GS), and Record (RS). All sets use the same interface but use 16, 32, and/or 64-bit data types.

```
using Record   = Set<byte, uint16_t, uint16_t, hash16_t>;
//< Records use the least RAM & run faster than Groups & Files on all systems.
using Group    = Set<uint16_t, uint16_t, uint32_t, hash32_t>;
//< Groups more than enough memory for mosts tasks and run faster than files.
using File     = Set<uint32_t, uint32_t, uint64_t, hash64_t>;
//< Files are easily mapped to virtual memory, RAM, drives, and networks.
using Superset = File;
//< Supersets are the larget Set that can fit in this Chinese Room's RAM/Memory.
```

Sets can easily be converted to and from the 3 Groups Types so long as they can fit in the memory footprint. This may be useful to compress searches, reflections, metadata, system registries, etc into smaller packages to improve various performance metrics.

### Set Configurations and Operations

A Set may be a bag, a key-type-value set with or without hashtable, or a type-value set. The Standard Set Data Structure allows for all three configurations. For situations where an application requires the fastest push-back performance possible, bags and type-value sets are the fastest, lowest power, and least memory solution because there is no hash 

##### Books
Books are key-type-value sets that have a hash table. Records use 16-bit hashes, Groups use 32-bit hashes, and Files use 64-bit hashes. For applications that require the fastest unique key searches, the more elements there are in a set the more hash table collisions you will have, so a larger Set size will give you fewer collisions, but vice versa with smaller sets a smaller hash size provides superior performance; Script easily supports both optimizations and they can be optmized automatically at run-time using Library(s).

#### Set Memory Overhead 
| #Bits | Max # Members | Max Header Size | Max Data Size | Overhead Per Set | 
|:-----:|:-------------:|:---------------:|:-------------:|:----------------:| 
|   16  |      255      |     2^16        |       2^16    |   6 + 3 per index + buffer.| 
|   32  |     2^16 - 1  |     2^32        |       2^32    |   16 + 4 per index + buffer.| 
|   64  |     2^25 – 1  |     2^32        |       2^64    |   24 + 16 per index + buffer.| 

* All sizes listed in bytes.

##### Book Example 
```
RS 5                                    ; Preallocate a buffer of size 5. 
    "Item 1" UI1 23 
    "Item 2" STR "Hello world!"         ; String will be stored with the default buffer size. 
    "Item 3" 32 STR "Hello world!"      ; Optional buffer size comes before the type. 
                                        ; Implementations are responsible for memory aligning to a
                                        ; 64-bit word boundary.
    "Item 4" 6 ESC 1 2 3 0 0 0          ; It’s faster to parse script with a preallocated buffer size. 
    “Item 5” RS                         ; It is a lot of extra copying else wise. 
        "Item 1" UI4 2,747,572          ; Commas are allowed in numbers in Script. 
        "Item 2" 23 STR "Hello world!" 
        CR
                                        ; No need for a CR to close preallocated books. 
``` 

#### Example of Books with Errors 
```
RS 2 
    "Item 1" 256 STR Error!\0           ; Book2 can only store up to 255 members! 
    "Item 2" GS                         ; Cannot put a larger book in a smaller book! 
        NIL 
                                        ; ... 
    "Item 65" BOL 1                     ; Cannot possibly have more than 2^N / 4 - 1 items! 
                                        ; Did not close book with NIL, BS, CR, or 0! 
``` 

## 3. Chinese Room Group Automata
The Chinese Room Group Automata (Automata) is based off ASCII C0 Codes and VK Keyboard Codes. Script was initially designed to run over a serial connection that allows users to hack on devices in real-time with a PC keyboard with a GUI or Console Serial App.

### A. Operational Overview
Operation of Group Automata is broken down into Reset Behavior

### B. Reset Behavior
Each implementation is responsible for initializing the system and proving .

## C. Memory Usage Levels 
To save memory and simplify development, Script must allow for 4 different memory usage levels (MUL) based upon the size of the unsigned integer used for the buffer. The sizes are 8, 16, 32, and 64-bit labeled MUL 1-4 respectively. Mallows UL(s) are bound by CPU word size. 

### i. Memory Usage Level 1 
MUL 1 uses an 8-bit unsigned integer for the buffer, must only allow for an 8-bit Book-1. Use MUL1 for systems with approximately 2KB or less memory. 

### ii. Memory Usage Level 2 
MUL 2 uses a 16-bit unsigned integer for the buffer, and must only allow 8 and 16-bit Books and Books. Use MUL2 for systems with more than approximately 2KB RAM. 

### iii. Memory Usage Level 3 
MUL 3 uses a 32-bit unsigned integer for the buffer, and must only allow 8, 16, and 32-bit Books. Use MUL3 for systems with 64KB or more RAM. 

### iv. Memory Usage Level 4 
MUL 4 uses a 64-bit unsigned integer for the buffer and must allow for all Book and Book sizes. Use MUL4 to work with more than 4GB of data, and/or to work with Books with lots of members. 

#### Set Headers 
Script Headers are similar scanf and printf strings, only they do not mix a string with the types to parse. Script headers must be a packed array of unsigned integers that use a single integer to represent the type, 0-31. Script implementations must scan the Rx data, and may scan Tx data. For Rx headers, types with specified buffer sizes such as Groups, Books, etc, the size of the buffer must be specified in the header after the type. Tx Headers must use an 8-bit unsigned integer and must not contain the size of the prespecified buffer size types. This design choice is strictly for convenience in coding. 

#### Rx Header Format  
```
{ NumParameters, Param1, (Optional Param1 Buffer Size),..., ParamN, (Optional ParamN Buffer Size) } 
```

#### Tx header Format  
```
{ NumParameters, Param1,..., ParamN } 
```

#### C++ Header Examples
```
static const unsigned int rxHeaderWithoutStrings[] = { 2, UI1, SI2 }, 
    rxHeaderWithStrings[] = { 2, UI1, STX, 32 };   //< We need to specify the size to scan it!
static const unsigned char txHeaderWithStrings[] = { 2, UI1, STR }; //< We don’t scan tx output. 
```

#### Example C++ Implementation Example 
```
#include <chinese_room/include/module.h> 
using namespace _;

const Set* CppHeaderExample (char_t index, Automata* io)  {
    void* params[2]; 
    
    if (index != 'A') return 0;
    
    static const uint_t rxHeader = { 2, UI4, STR, 32 }, 
        txHeader[] = { 2, UI4, STR }; 
    
    static const Set set = { “functionName”, rxHeader, txHeader, “Description”, 0 }; 
     
    if (io == nullptr) return set; 
     
    uint32_t inputA, 
        inputB, 
        outputA = 1, 
        outputB = 2; 
     
    if (io->read (m.rxHeader, args (params, &inputA, &inputB))) return readError(); 
     
    /// Do some function logic here. 

    return io->write (m.txHeader, args (params, &outputA, &output)); 
}
```

### Portals 
A portal is a connection that connects two rooms. The following is a short list of some of the protocols used in this spec: 
* UART
* SPI 
* BLE 
* TCP/IP 
* UDP 
* Inter-process

### Operations and Abstract Stack
To control devices in Script, each Terminal must have its own stack of devices of some arbitrary size. Each device must have up to 192 members, referenced using a single byte using indexes 64-255. Each member must be either a device or a procedure call. If the member is a device, then it must be pushed onto the top of the device stack, else it must be treated like a procedure call. The device stack must use the backspace command (BS) to pop devices off the stack. 

#### Automata Procedures 
The Script Protocol relies on the first 32 ASCII characters. Printable ASCII C0 codes characters, VT, HT, CR, ESC, etc. must be treated as whitespace for human-readable formatting. All printable ASCII characters function as FIFO Expressions.
 
#### Automata Operations 
| Id  | ASCII | Result| Param | Description |
|:---:|:-----:|:-----:|:-----:|:------------|
| 0   |  NUL  |  NIL  |  NIL  | No op.|
| 1   |  SOH  |  FS1  |  FS1  | (vk_lbutton).|
| 2   |  STX  |  NIL  |  FS1  | (vk_rbutton) Logs a messages to the current log.|
| 3   |  ETX  |  NIL  |  NIL  | (vk_cancel) Starts a new log on the selected device.|
| 4   |  EOT  |  NIL  |  NIL  | (vk_mbutton) Disconnect from the Portal.|
| 5   |  ENQ  |  NIL  |  STR  | (VK_XBUTTON1) Sends an enquiry string to the requesting device.|
| 6   |  AWK  |  NIL  |  NIL  | (VK_XBUTTON2) Acknowledges system is responding correctly.|
| 7   |  BEL  |  FS1  |  NIL  | Request from an Automaton to open the Door.|
| 8   |  BS   |  NIL  |  NIL  | (vk_backspace) Pops a device off the stack.|
| 9   |  HT   |  NIL  |  NIL  | (vk_tab) Whitespace.|
| 10  |  LF   |  NIL  |  NIL  | Whitespace.|
| 11  |  VT   |  NIL  |  NIL  | Whitespace.|
| 12  |  FF   |  NIL  |  NIL  | (vk_clear) Clear current expression.|
| 13  |  CR   |  NIL  |  NIL  | (vk_enter) Whitespace.|
| 14  |  SO   |  NIL  |  NIL  | Interrupt shifts out of expression.|
| 15  |  SI   |  NIL  |  NIL  | Interrupt shifts into expression.|
| 16  |  DLE  |  NIL  |  NIL  | (vk_space) Undefined.|
| 17  |  DC1  |  NIL  |  NIL  | (vk_shift) Interrupt pushes DC1-XON onto the stack.|
| 18  |  DC2  |  NIL  |  NIL  | (vk_control) Interrupt pushes DC2-This onto the stack.|
| 19  |  DC3  |  NIL  |  NIL  | (vk_alt) Interrupt pushes DC3-XOFF onto the stack.|
| 20  |  DC4  |  NIL  |  NIL  | (vk_pause) Interrupt pushes DC4-App onto the stack.|
| 21  |  NAK  |  NIL  |  NIL  | Reports a bad data transfer.|
| 22  |  SYN  |  NIL  |  NIL  | Pings the system and/or responds to a ping.|
| 23  |  ETB  |  NIL  |  NIL  | Undefined.|
| 24  |  CAN  |  NIL  |  NIL  | Interrupt pushes the Cancel operation onto the stack.|
| 25  |  EM   |  NIL  |  NIL  | Signals the input buffer has run out.|
| 26  |  SUB  |  NIL  |  NIL  | Reports that the previous message was an error message.|
| 27  |  ESC  |  NIL  |  ESC  | (vk_esc) Starts an interrupt ESC.|
| 28  |  FS   |  NIL  |  NIL  | Pushes the interrupt filesystem onto the stack (optional).|
| 29  |  GS   |  NIL  |  NIL  | Pushes the interrupt group onto the stack (optional).|
| 30  |  RS   |  NIL  |  NIL  | Pushes the interrupt root group onto the stack (optional).|
| 31  |  US   |  NIL  |  NIL  | Pushes a Monoid Expression onto the stack (optional).|

### Device Controls 
In the root scope of every Chinese Room must be four devices labeled DC1, DC2, DC3, and DC4, corresponding to C0 codes 17-20. 

#### DC1 - XON 
    DC1 must be a device with Root scope of the Door. This is analogous to the Each door may have a different root device, allowing for different privilege levels. 
#### DC2 - This
    DC2 must be a device with the scope of the Door leading to This Rooom. This room may have multiple terminals that lead to it, so the default index must be index 64 or ASCII ‘@’. 
#### DC3 - XOFF 
    DC3 must be a device that does nothing by default. XOFF may be overridden by the user for application specific purposes. 
#### DC4 - App
    DC4 must be a device that does nothing by default. DC4 may be overridden by the user for application specific purposes. 

### CR Operations
Chinese Room (CR) Operations are abstract function calls that must be able to take multiple parameters and an ESC return value. If it helps you remember the ESC format, all ESC are terminated with an ASCII CR byte. Operations must be performed by selecting an ASCII or UTF-8 Index followed by the parameters for that function followed by a valid set of Script arguments. A single Operation cannot be processed by itself but must be contained in an ESC. A single function call looks like this in CR Script:

####
```
; static const uint_t rxHeader[] = { 1, UI4, UI8 }, 
;                     txHeader[] = { 1, NILL, NIL };
; static const Evaluation* e = { “ExampleEvaluation”,
;                                rxHeader, txHeader,
;                                “Description”, 0 };

64 1 2 CR     ; Index 64 is the first user-definable function index.
```

This example calls the member at index 64 and passes it a UI4 with a value of 1 and UI8 with the value 2, in CR Script it's not byte encoded so it's like JSON. The function call is not processed until the CR byte is received, or the procedure call gets canceled upon timeout and potentially cleared depending on the security profile. The above example required a total of 14 bytes to perform, with 4 wasted bytes after the UI4.

#### Evaluations
Return values must be performed using a Book that is pushed onto the device stack using the ASCII US command 31; also called the US Book. When a procedure call with a return value is called, a sub-Book is created in the US Book, and the address of this newly created Book passed into the calling function in the form of an ESC. 
The size of the Book used for the US Book will inherently cap the the size of the return value data size of the data limits of the Book size used; 8, 16, 32, or 64-bit values. It is up to the implementation to ensure that you can fit the amount of return data into your buffer! 

#### C++11 Return Value Example 
```
static const Member m64 = { “exampleWithReturnTypes”, 
    Rx<0>::Header, 
    Tx<2, UI1, UI1> }; 
// Script Call: 64 
// Local system creates entry into US with return address of { 31, 1 
```

#### Interrupt Procedures 
Interrupt procedures may be initiated using the ESC command. Due to the nature of real-time systems, interrupt procedures must not take any parameters. To regain control a Script system, implementations must be able to stream a series of ESC bytes to the target system. 

#### P2P Connections 
Point-to-Point (P2P) Connections are connections from one process/machine to another without any network in between. SPI and UART are primary examples. In these cases, synchronization is different, and often dependent on the specific UART hardware. Due to SCRIPT’s escape sequences, Script can be streamed serially without the need for any special hardware to start the sequence or control traffic. Often is the case with devices with non-ideal electronic components, the connection will sometimes cut out, and junk data will get streamed to the target. In this situation, streaming a stream of NIL commands will. Sometimes a target will be expecting much more data streamed to it, so to snap the device out of it, an interrupt method is required. There is a different interrupt protocol for each communication protocol. 

#### Network Connections 
Script is a serial protocol developed to work well on both UART and UPD devices, as well as a variety of other transport protocols 

#### Hand Shake Procedure 
1. Connector broadcasts a stream of one or more BEL bytes. 
1. Connectee responds with a stream of one or more BEL byte. 
1. Connector sends and ENQ byte followed by the EnqueryHeader. 
1. Connectee responds with EnquireyHeader. 
1. Connector and Connectee both enter the connected state. 

#### Initial Connection 

#### Closed Door Requests 
Closed door requests are requests that will require a reconnection to accomplish. Example updating firmware on a microcontroller where the system needs to reboot. 

#### UART MAB Interrupt
For UART, Script uses the same interrupt system as the DMX512 lighting protocol. 

#### SPI Interrupt 
A Chip Select pin is used to interrupt SPI devices. 

### Procedure Call Quality of Service 
For all remote procedure calls that return NIL, there is no checking to see if a function call made. Quality of Service (QoS) is performed using return parameters. Each function call with at least one return parameter gets a 16-bit function call index attached to it, which is then used to throw an error if the return arguments were not received. 

### Message delivery retry 
Message delivery retry is performed using a special Book that  

### Message Receipt 

### Message Ordering 
Message ordering is performed using a Library and function calls.

Observed Devices 
Some devices may be observed by a list of entities. When a device is observed, any time any of the states are changed, the entity will report it's changed to the broker. 

### Handling errors 
Errors must be handled before calling automated procedure calls! 

### 4. Security 
Script is a mid-level protocol that runs on most communication protocols, and security is handled differently for different protocols. 

### Supported Communication Protocols 

### I2C, Serial, SPI 
Devices connected to I2C, Serial, and SPI do not require additional security measures. These are hard-wired devices so they are assumed to be a slave-master relationship. 

### UDP 
User Datagram Protocol is designed to run over less than ideal network conditions and may have dropped packets. UDP packets have packet size limitations of up to 64KB.

### Interprocess 
Inter-process communication is assumed to be a secure connection without data loss, but this behavior is not guaranteed. 

### DTLS/SSL Support

### Authentication of Automata by Automatons 

### Authentication of Automatons by Automata 

### Integrity of Escape Sequences 
ESC must be checked for integrity before calling the procedure call. A basic NIL-NIL procedure call would require the bytes   
Detecting Compromise of Automata and Automatons 
Compromised daemons and agents can be detected by monitoring. 
Detecting Abnormal Behaviors 
Abnormal behavior can be recognized by the following features: 
Invalid procedure calls. 
Timing out during procedure calls. 
Not closing ESC. 
Losing low-level connection link. 
Malformed UTF-8 strings. 
It is out of the scope of Script to detect variables that are out of range for parameter inputs in procedure calls. 

## Security Profiles 
### Slave Profile 
A slave device assumes that there is no 

## Conformance Targets

### Automaton
A target is certified to be a Script Automaton if the requirements for Section one and two are met. Automatons must implement functions 0 through 31.

### Automata
A target is certified as a Script Automata if the requirements of Section One, Two, and Three are meet. Automata must implement functions 32 through 63.