# Script Specification
Searle's Chinese Room, Interposes, and Telemetry Protocol (Script) is a communications protocol, set of data structures, functional programming language, and abstract algebra automata created from AI philosophy, mimicry sciences, and retro computer history. The Chinese Room is 100% portable to almost any microprocessor, including manual pen and paper automata, and is optimized to run on memory constrained systems. The Chinese Room works over any communication protocol with DTLS support. Script Protocol is part of the Kabuki Project, the project to create Heaven in a supercomputer and colonize the universe with androids. 

## Table of Contents 
1. Introduction
    1. Author
    2. License
    3. Organization 
    4. Terminology 
    5. CR Script
    6. Recursive Definition of Script
2. Script Data Types 
    1.  List of Types 
    2.  Boolean Types 
    3.  Integers 
    4.  Signed and Unsigned Varints 
    5.  Floating-point Numbers 
    6.  Timestamps 
    7.  Arrays 
    8.  Strings
    9.  Hierarchical Data Types
    10. Escape Sequence Data Sets
    11. Books, Files, and Folders
3. Chinese Room Abstract Stack Machine
    1. Book Memory Overhead
    2. Operational Behavior
    3. Memory Usage Levels 
        1. Memory Usage Level  
        2. Memory Usage Level  
        3. Memory Usage Level  
        4. Memory Usage Level  
    4. Member Headers 
        1. Rx Header Format 
        2. Tx header Format 
    5. Portals 
    6. Devices and Device Stacks
    7. Automata Procedures 
    8. Automata Operations 
    9. Device Controls 
        1. DC1 - XON 
        2. DC2 - Self 
        3. DC3 - XOFF 
        4. DC4 - User 
    10. Procedure Calls 
        1. Return Values 
        2. ESC Interrupt Procedures 
    11. PP Connections 
    12. Network Connections 
    13. Hand Shake Procedure 
        1. Initial Connection 
        14. Closed Door Requests 
        15. UART MAB Interrupt 
        16. SPI Interrupt 
        Procedure Call Quality of Service 
            Message delivery retry
            Message Receipt
            Message Ordering
            Observed Devices
            Handling errors
4. Security
    1. Supported Portals
        1. I2C
        2. Serial
        3. SPI
        4. UDP 
        5. Inter-Process
    2. DTLS on Embedded Systems
    3. Authentication of Automatas by Automatons
    4. Authentication of Automatons by Automatas
    5. Integrity of Escape Sequences
    6. Detecting Compromise of Automatas and Automatons
    7. Detecting Abnormal Behaviors
    8. Security Profiles
    9. Slave Profile
    10. Conformance Targets
        1. Script Client 
        2. Script Server


## 1. Introduction 

### Author 
Cale Jamison McCollough

### License 
Copyright 2015-2017 (C) [Cale McCollough](mailto:cale.mccollough@gmail.com) 

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at:
* [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

### Organization 
This document is organized into three sections: Data Types, Operation Behavior, and Chinese Room (CR) Script. Spec is maintained in 

### Terminology 
* I2C – Inter-IC bus is a serial bus protocol like SPI and UART (@wiki I2C Bus). 
* SPI – SPI is a serial port bus like I2C and UART (@wiki SPI Bus). 
* UART or Serial Port – A standard universal asynchronous receiver/transmitter serial port bus like I2C and SPI (@wiki UART) 
* Inter-process Communication – Taken from Wikipedia: Inter-process Communication - In computer science, inter-process communication or inter-process communication (IPC) refers specifically to the mechanisms an operating system provides to allow processes it manages to share data. Typically, applications can use IPC, categorized as clients and servers, where the client requests data and the server respond to client requests. Many applications are both clients and servers, as commonly seen in distributed computing. Methods for achieving IPC are divided into categories which vary based on software requirements, such as performance and modularity requirements, and system circumstances, such as network bandwidth and latency. (@wiki Inter-process),  
* Script Client – A background process, app or state-based machine, that is not presumed to be controlled by a Server. A Automata is assumed to be dumb but might be intelligent. 
* Automaton – Taken from Wikipedia: Intelligent Automaton – “In artificial intelligence, an intelligent agent (IA) is an autonomous entity which observes through sensors and acts upon an environment using actuators (i.e. it is an agent) and directs its activity towards achieving goals (i.e. it is "rational", as defined in economics). Intelligent agents may also learn or use knowledge to achieve their goals. They may be very simple or very complex: a reflex machine such as a thermostat is an intelligent agent.”  
* Script Automaton – A type of Automaton. A Script Automaton 
* Script Entity – A Script entity refers to either a Script Automaton or Automata. 
* UDP – Universal Datagram Packet. 
* Script Portal –A communication link that connects two processes/devices. 

### CR Script 
Most of the examples in this document are written in CR Script, which is a human-readable version of Script. Script gets translated directly into byte encoded Script. Numbers can be transferred either in decimal, binary, true/false, or in hexadecimal format. Please read the Data Types section below if you are not familiar with the script as the section is both a Data Types and CR Script tutorial.

### Recursive Definition of Script
Script, and all formal intelligence, can be recursively defined as follows:

* Let an **automata** be composed of **automatons**.
* Let a **Chinese Room** be an *Abstract Stack Machine (ASM)* able to reset to the **initial state** and run **automata** with **Script Operations** indexed by a single *Unicode character*.
* Let **A** be a set of states in a state machine that composes a **Chinese Room**.
* Let **B** be a set of abstract parameters in the form of a byte stream of **Script Data Types**.
* Let * be an abstract binary operation on sets **A** and **B**.
* Let **on** be a set of states where a **Chinese Room** is accepting **words**.
* While in the **on** state, **A** = **A** * **B**.
* Syntax changes semantics, thus **A** has no *commutative property*.
* **A** has an *inverse*, **A^(-1)**, in the form of a reset function call, thus (**A** * **B**)(**A^(-1)**) = **A**.
* All *ASMs* have *total function*.
* **A** has *totality*, *associative*, *identity*, *inverse* *properties* but no *commutative* *property*, thus **A** is **group** in structure.
* **Conclusion**: The **Chinese Room** is a **group automata**, or **Many Robots**:
    * 许多机器人
    * Xǔduō jīqìrén

## 2. Script Data Types 
Script Set Elements are composed of the 28 plain-old-data (POD) types and 4 hierarchical Script Data Types. Implementations may support one or more of the Script Data Types. Most types are just strings, integers, floating point numbers, and arrays. Varints are variable length integers, Escape Sequences are just a strings of sets, and Sets are just sets of data. All data types are portable across all modern microprocessors and manual pen and paper automatons.

### List of Types 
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
| 27 | ESC  | Sequence  |    ?   | An atomic escape sequence of Script procedure calls.| 
| 28 | RS   |   File    |    N   | A set with up to 2^30-1 members and less than 2^63 bytes data.| 
| 29 | GS   |  Group    |    N   | A set with up to 2^14-1 members and less than 2^31 bytes data.| 
| 30 | RS   |  Record   |    N   | A set with up to 2^14-1 members and less than 2^15 bytes data.| 
| 31 | US   |   Unit    |    N   | Used to break sets into packets.| 

#### List of Types Key 
| Width | Description | 
|:-----:|:-----------:| 
|  -X   | Signed integer type.| 
|   ?   | Type of unknown size.| 
|   N   | Has pre-specified buffer of size N bytes.| 
| <=N   | Has pre-specified buffer of size N bytes but can use less than that.| 
 
### Boolean Types 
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

### Integers
Script supports both traditional 8, 16, 32, and 64-bit signed 2's complement integers, unsigned uncomplemented integers, and 16, 32, and 64-bit floating-point numbers. Integers may be compressed using MSB-encoded signed and unsigned 1-to-9-byte variable-length integers called varints. Varints use the MSb of each byte to determine if another byte is to be loaded. This allows values less than 128 to be sent using only one byte, 14-bit values in two bytes, 21-bit values in three bytes and so on. 

Signed and Unsigned Varints 
Variants are MSb variant encoded Integers. Both Signed and Unsigned Varints must use the most significant bit asserted is used to marks if another byte is loaded. All Script implementations shall represent signed varints as uncomplemented integers with the sign bit in the LSb. Varints may be stored uncompressed in This Room.

```
UV2 128; = 0b0000_0001_1000_0000 
UV2 255; = 0b0000_0001_1111_1111 
SV2 -64; = 0b0011_1111
```

### Floating-point Numbers 
Script supports, 16, 32, and 64-bit floating-point numbers, also called half, float, and double precision float-point numbers. Floating-point numbers do not lend themselves very well to varint compression, so using a 16-bit floating-point number can dramatically improve performance when low-precision is needed. 

```
HLF 0.0     ; Use a HLF to save memory and bandwidth! 
FLT 0.1     ; Wastes a lot of space! 
DBL -0.1    ; Wastes a whole lot of space!
```

### Timestamps 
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

### Arrays 
Arrays can only be created out of like primitive types, and cannot contain strings or hierarchical types. To create an array of strings, use a book. There are 4 types of arrays for 8, 16, 32, and 64-bit sizes. The size of the array is determined by the number of elements times the size of each element.  All implementations shall use a single array element to store { max_number_of_elements, number_of_elements } as the first two elements in the specified order. All Script Implementations shall calculate the size of Arrays with the formula: **max_number_of_elements** * **number_of_elements** * **size_of_type_in_bytes**.

#### Array Example 
```
AR1 3 UI1       ; Creates an array of 3 unsigned bytes. 
   1, 
   2, 
   3,           ; Commas are allowed on the final element. 

AR2 2 HLF       ;  
   0.1,         ; A half is perfect for low-precision numbers like 0.0 and 0.1. 
   0.0 
```

#### Example of Array with Errors 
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

### Addresses and Strings
Script supports ASCII nil-terminated strings with optional UTF-8 support, as well as strings denoted by “double quotes” with '\"' escape sequence char that may be terminated by a nil-termination char. (@see Headers). a Script implementation may enforce strict Unicode compliance. An Address is no different than a string other than it does not need double quotes because it may not contain whitespace.

```
SOH 123                 ; Address 49.50.51.
STX "\"Double Quotes\"" ; String that reads "Double Quotes".
```

### Hierarchical Data Types 
Hierarchical data types (HDT) have one or more levels of hierarchy. There are hierarchical types, an Escape Sequence (ESC), three Unit types, and four Record types. Hierarchical levels are terminated using either an ASCII BS. For an example, see the Escape Sequence Example below. 

### Escape Sequences
An Escape Sequence in Script is a backspace-terminated finite expression of atomic object stack operations. Escape Sequences are composed of sequences Address(s) that address the next object on the stack, and arguments for parameters called by the procedure calls. For example, if we started at index 3, then we could end up at any index above 3, or at 3, but below 3. Expressions can be terminated by either popping the first object off the stack using the ASCII BS (Backspace) command. 

The expression can be terminated at any point above in the stack using the ASCII CR (Carriage Return) command. When the CR command is used, the stack location is preserved at the stack index where the CR command was received. For example, you push object 2 onto the stack, then object 3, then pop, push object 4, then CR, and the object stack index will remain at 4. An expression can be nested as follows:

### Escape Sequence Example
```
; Hierarchy Description: 
; Let ‘A’ be a device named “A” that contains a single sub-device at index ‘B’ named “dev”. 
; Let ‘B’ be a sub-device of “A” in index ‘B’ that has a function ‘foo’ at index ‘D’ that takes a UI1 and returns NIL. 

DC1 A B D 1 CR           ; A pushes the device at index ‘A’ onto the stack and CR pops both A and dev off the stack. 
 “A” dev BS              ; “A” with quotes is the string “A”. BS pops “A” off the stack. 
 ESC A BS                ; This is a nested escape sequence. 
  ESC “A” “foo” 1 CR     ; Quotes around foo unnecessary but legal. 
   A foo 1 FF            ; FF closes all the ESC. 
CR CR                    ; Please note there is one FF per ESC. 
0xXXXXXXXX               ; followed by a 32-bit hash to verify data integrity. 
```

When writing to the ESC the implementation must keep track of how many bytes have been written, and upon writing the ESC to the Data section of the Set, it must record the length of the set as a Varint after the nil-term char of the Subset.

### Sets
Sets are like Python key-value dictionaries composed of the 32 Script types that may or may not have a Table of Content (TOC). Sets share a standardized portable data structure that facilitates three (intended) configurations: book, bag, and set. Sets contain Subsets that are offset using signed 2's complement integers. Sets use contiguous memory, meaning all of the bytes are side by side and there are no pointers only offsets.

### Set Data Structure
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

### Files, Records, Groups, and Supersets
There are 3 sizes of Sets, all named after ASCII C0 Codes, File (FS), Group (GS), and Record (RS). All sets use the same interface but use 16, 32, and/or 64-bit data types.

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

### Expression
All Script Sets are evaluated down to an immutable set through a using an Expression. A Superset is designed to be able to exist in Read-Only Memory.

#### Superset Data Structure Example
```
struct Expression {
    const char   * name;        //< Pointer to the the expression name.
    const uint_t * params,      //< Pointer to the the expression parameters. 
                 * result;      //< Pointer to the the expression operation result.
    const char   * metadata;    //< Pointer to the metadata.
    const Set    * set;         //< Pointer to the contained set.
};
```

Sets can easily be converted to and from the 3 set sizes so long as they can fit in the memory footprint. This may be used by implementations to cache data and search queries to send over the network.

### S

A Set may be a bag, a key-type-value set with or without hashtable, or a type-value set. The Standard Set Data Structure allows for all three configurations. For situations where an application requires the fastest push-back performance possible, bags and type-value sets are the fastest, lowest power, and least memory solution because there is no hash table. For applications that require the fastest unique key searches, the more elements there are in a set the more hash table collisions you will have, so a larger Set size will give you fewer collisions, but vice versa with smaller sets a smaller hash size will give superior performance; Script easily supports both optimizations.

#### Book Memory Overhead 
| #Bits | Max # Members | Max Header Size | Max Data Size | Overhead Per Book | 
|:-----:|:-------------:|:---------------:|:-------------:|:-----------------:| 
|   16  |      255      |     2^16        |       2^16    |   6 + 3 per index + buffer.| 
|   32  |     2^16 - 1  |     2^32        |       2^32    |   16 + 4 per index + buffer.| 
|   64  |     2^25 – 1  |     2^32        |       2^64    |   24 + 16 per index + buffer.| 

* All sizes listed in bytes.

### Book Example 
```
BK2 5                                   ; Preallocate a buffer of size 5. 
    "Item 1" UI1 23 
    "Item 2" STR "Hello world!"         ; String will be stored with the default buffer size. 
    "Item 3" 32 STR "Hello world!"      ; Optional buffer size comes before the type. 
    "Item 4" 6 ESC 1 2 3 0 0 0          ; It’s faster to parse script with a preallocated buffer size. 
    “Item 5” BK2                        ; It is a lot of extra copying else wise. 
        "Item 1" UI4 2,747,572          ; Commas are allowed in numbers in Script. 
        "Item 2" 23 STR "Hello world!" 
        NIL 
                                        ; No need for a NIL to close this books of prespecified length. 
``` 

#### Example of Books with Errors 
```
BK2 2 
    "Item 1" 256 STR Error!\0           ; Book2 can only store up to 255 members! 
    "Item 2" BK4                        ; Cannot put a larger book in a smaller book! 
        NIL 
                                        ; ... 
    "Item 65" BOL 1                     ; Cannot possibly have more than 2^N / 4 - 1 items! 
                                        ; Did not close book with NIL, BS, CR, or 0! 
``` 

## Script Abstract Stack Machine
The Script an Abstract Stack Machine (ABS) is based off ASCII C0 Codes applied to the Chinese room. Script was initially conceived to run over a serial connection, and the design philosophy of Script is to be more human-readable when viewed with a standard serial port GUI program and to allow users to control devices using a computer keyboard by typing in real-time. 

### Script Expressions

#### Memory Usage Levels 
To save memory and simplify development, Script must allow for 4 different memory usage levels (MUL) based upon the size of the unsigned integer used for the buffer. The sizes are 8, 16, 32, and 64-bit labeled MUL 1-4 respectively. Mallows UL(s) are bound by CPU word size. 

#### Memory Usage Level 1 
MUL 1 uses an 8-bit unsigned integer for the buffer, must only allow for an 8-bit Book-1. Use MUL1 for systems with approximately 2KB or less memory. 

#### Memory Usage Level 2 
MUL 2 uses a 16-bit unsigned integer for the buffer, and must only allow 8 and 16-bit Books and Books. Use MUL2 for systems with more than approximately 2KB RAM. 

#### Memory Usage Level 3 
MUL 3 uses a 32-bit unsigned integer for the buffer, and must only allow 8, 16, and 32-bit Books. Use MUL3 for systems with 64KB or more RAM. 

#### Memory Usage Level 4 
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

/** From kabuki.chinese_room module
struct Set { 
    const char* name;           //< The name of the member. 
    const uint_t* params,        //< The rx header. 
                *result;              //< The tx header. 
    const char* description;    //< The description of the header. 
}; 
*/

const Set* CppHeaderExample (char_t index, Automata* io)  {
    void* params[2]; 
    
    if (index != 'A') return 0;
    
    static const uint_t rxHeader = { 2, UI4, STR, 32 }, 
        txHeader[] = { 2, UI4, STR }; 
    
    static const Set set = { “functionName”, rxHeader, txHeader, “Description” }; 
     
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
The Script Protocol relies on the first 32 ASCII characters. Printable ASCII C0 codes characters, VT, HT, CR, ESC, etc. must be treated as whitespace for human-readable formatting. 
 
#### Automata Operations 
| Id  | ASCII | Return | Param | Description | 
|:---:|:-----:|:------:|:-----:|:------------| 
| 0   |  NUL  |  NIL   |  NIL  | Undefined.| 
| 1   |  SOH  |  FS1   |  FS1  | Undefined.| 
| 2   |  STX  |  NIL   |  FS1  | Logs a messages to the current log.| 
| 3   |  ETX  |  NIL   |  NIL  | Starts a new log on the selected device.| 
| 4   |  EOT  |  NIL   |  NIL  | Disconnect from the Portal.| 
| 5   |  ENQ  |  NIL   |  STR  | Sends an enquiry string to the requesting device.| 
| 6   |  AWK  |  NIL   |  NIL  | Acknowledges system is responding correctly.| 
| 7   |  BEL  |  FS1   |  NIL  | Request from an Automaton to open the Door.| 
| 8   |  BS   |  NIL   |  NIL  | Pops a device off the stack.| 
| 9   |  HT   |  NIL   |  NIL  | Whitespace.| 
| 10  |  LF   |  NIL   |  NIL  | Whitespace.| 
| 11  |  VT   |  NIL   |  NIL  | Whitespace.| 
| 12  |  FF   |  NIL   |  NIL  | Clear current expression.| 
| 13  |  CR   |  NIL   |  NIL  | Whitespace.| 
| 14  |  SO   |  NIL   |  NIL  | Undefined.| 
| 15  |  SI   |  NIL   |  NIL  | Undefined.| 
| 16  |  DLE  |  NIL   |  NIL  | Undefined.| 
| 17  |  DC1  |  NIL   |  NIL  | Pushes DC1-XON onto the device stack.| 
| 18  |  DC2  |  NIL   |  NIL  | Pushes DC2-This onto the device stack.| 
| 19  |  DC3  |  NIL   |  NIL  | Pushes DC3-XOFF onto the device stack.| 
| 20  |  DC4  |  NIL   |  NIL  | Pushes DC4-IMPL onto the device stack.| 
| 21  |  NAK  |  NIL   |  NIL  | Reports a bad set transfer.| 
| 22  |  SYN  |  NIL   |  NIL  | Pings the system and/or responds to a ping.| 
| 23  |  ETB  |  NIL   |  NIL  | Undefined.| 
| 24  |  CAN  |  NIL   |  NIL  | Cancels the current ESC.| 
| 25  |  EM   |  NIL   |  NIL  | Signals the input buffer has run out.| 
| 26  |  SUB  |  NIL   |  NIL  | Reports that the previous message was an error message.| 
| 27  |  ESC  |  NIL   |  ESC  | Starts an interrupt ESC.| 
| 28  |  FS   |  NIL   |  NIL  | Pushes the filesystem onto the stack if supported.| 
| 29  |  GS   |  NIL   |  NIL  | Undefined.| 
| 30  |  RS   |  NIL   |  NIL  | Undefined.| 
| 31  |  US   |  NIL   |  NIL  | Pushes the return value Book onto the stack.| 

### Device Controls 
In the root scope of every Chinese Room Room must be four devices labeled DC1, DC2, DC3, and DC4, corresponding to C0 codes 17-20. 

* DC1 - XON 
    DC1 must be a device with Root scope of the Door. This is analogous to the Each door may have a different root device, allowing for different privilege levels. 
* DC2 - Self 
    DC2 must be a device with the scope of the Door leading to the origin system of the Terminal. This room may have multiple terminals that lead to it, so the default index must be index 64 or ASCII ‘@’. 
* DC3 - XOFF 
    DC3 must be a device that does nothing by default. XOFF may be overridden by the user for application specific purposes. 
* DC4 - User 
    DC4 must be a device that does nothing by default. DC4 may be overridden by the user for application specific purposes. 

#### Procedure Calls 
Procedure calls must be able to take multiple parameters and return multiple return values. Procedure calls must be performed by selecting a device that has up to 192 members by issuing a single byte function call index, followed by the parameters for that function in the 64-bit memory aligned section described above. A single procedure call cannot be processed by itself but must be contained in an ESC. A single function call looks like this in CR Script:
```
; in C++, the Member header looks like this: 
; static const int rxHeader { ] = {1, UI4, UI8 }, 
;    txHeader[] = { NILL, NILL }; 
; static const Member* m = { “exampleFunction”,  
;     rxHeader, 
;     txHeader, 
;    “Description” }; 
64 1 2 CR     ; Index 64 is the first user-definable function index. 
```

This example calls the member at index 64 and passes it a UI4 with a value of 1 and UI8 with the value 2, then the function call is not processed until the CR byte is received, or the procedure call gets canceled upon timeout. The above example required a total of 14 bytes to perform, with 4 wasted bytes after the UI4. 

#### Return Values 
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

### Authentication of Automatas by Automatons 

### Authentication of Automatons by Automatas 

### Integrity of Escape Sequences 
ESC must be checked for integrity before calling the procedure call. A basic NIL-NIL procedure call would require the bytes   
Detecting Compromise of Automatas and Automatons 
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

Conformance Targets 

### Script Client  
A target is certified to be a Script Client if the requirements for Section one and two are met. Clients must implement functions 0 through 31. 

### Script Server 
A target is certified as a Script Server if the requirements of Section One, Two, and Three are meet. A server must implement functions 32 through 63. 

