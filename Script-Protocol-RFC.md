# 1. Overview
Searle's Chinese Room, Interposes, and Telemetry Protocol (Script) is a communications protocol, set of data structures, functional programming environment, and powerful abstract algebra *Group Automata* created from AI philosophy and mimicry sciences. The Chinese Room is 100% portable to almost any microprocessor, including manual pen and paper automata, and is optimized to run on memory constrained systems. The Chinese Room works over any communication protocol with DTLS/SSL support and has its own CAN-Style Bus using a series-parallel RS-485 over grounded 9-wire ethernet cable.

### i. Organization 
This document is organized into four primary sections: this Overview, ASCII Data Types, Chinese Room Abstract Stack Machine, and Security.

### a. Table of Contents

0.  Overview
    1. Organization
    2.  Author
    3.  License
    4.  Terminology
    5.  CR Script
1.  ASCII Data Types
    1.  List of Types
    2.  Boolean Types
    3.  Integers
    4.  Varints
    5.  Floating-point Numbers
    6.  Timestamps
    7.  Arrays
    8.  Addresses and Strings
    9.  Hash Function
    11. Escape Sequences
    12. Sets
3.  Chinese Room Group Automata
    1. Operational Overview
    2. Chinese Room Group Automata Theorem
    3. Expressions
    4. Room Layout
4.  Security
    1. DTLS/SSL
    2. Authentication
    3. Detecting Abnormal Behaviors
    4. Reporting Abnormal Behaviors
    5. Security Profiles
    6. Conformance Targets
5.  ASCII Packet Switching Network
    1. Packet Format
6.  Universal Polar IP Addressing
    1. Longitude and Latitude
    2. Universal Address Format
    3. Off-planet Signals
7.  ASCII DNS
    1. ASCII Internet Guilds
    2. Geographic Coordinate Grid Guild
    3. ICAN3 DNS Authority Hierarchy
    4. Registering an Internet Guild
    5. Key Promotion
    6. DNS Caching

### ii. Author 
Cale Jamison McCollough

### iii. License 
Copyright 2015-2017 (C) [Cale McCollough](mailto:cale.mccollough@gmail.com) 

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at:
* [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

### iv. Terminology 
* **I2C** – Inter-IC bus is a serial bus protocol like SPI and UART (@wiki I2C Bus). 
* **SPI** – SPI is a serial port bus like I2C and UART (@wiki SPI Bus). 
* **UART** or **Serial Port** – A standard universal asynchronous receiver/transmitter serial port bus like I2C and SPI (@wiki UART) 
* **Inter-process Communication** – Communication between threads in computers either on the same or foreign systems. (@wiki Inter-process communication).
* **Script Atomaton** – A single threaded process, background process, app, or state-based machine under the control of an Automata.
* **Script Automata** – A Chinese Room Group Automata.
* **Script Agent**– A Script agent refers to either a Script Automaton or Automata.
* **Script Portal** –A serial or packet switched communication link between two Chinese Rooms.
* **UDP** – Universal Datagram Packet.
* **Abstract Stack Machine** - A **Abstract Stack Machine** (**ASM**) is a conceptually perfect digital or manual pen and paper stack machine (@wiki Stack Machine @wiki Automata Theory).
* **Real Time** - Happening in real-time in the physical and not virtual world.
* **Virtual Simulation** - A simulation in a computer.
* **Abstract Simulation** - A **thought experiment** under conceptually ideal environment and not a virtual or physical simulation.
* **Simulation Time** - A period of time existing in a **abstract simulation** or **virtual simulation** that is not real-time.
* **Serial Byte Stream** or **Byte Stream** - A stream of octets of bits in real or simulation time.
* **Serial Devices** - An *abstract device* that can communicate input and/or output with a *serial byte stream*.
* **Serial Transmission Line** - A connection between two *Serial Devices*.
* **Abstract Serial Port** - A conceptually perfect *Serial Transmission Line* with infinite bandwidth and zero data corruption. A **ABS** is operated by writing a byte and reading a byte simultaneously.
* **Asynchronous B-Sequence** - A B-Sequence that can be processed asynchronously.
* **Monoid Operations** - An *Asynchronous B-Sequence* of (B_1 + B_2 + ... + B_N) that doesn't need any other packets to be complete. Script *Single Byte Interrupt Operations*, such as the *Cancel Operation*, are examples of a Monoid Operations because each byte is a *Plus Operation*. An HTTP packet is an example of a *Communicative Operation* that requires other packets to work.

## v. CR Script 
Most of the examples in this document are written in CR Script, which is a human-readable version of Script. CR Script gets translated directly into Byte-encoded Chinese Room A*B Parameters. Numbers can be transferred either in decimal, binary, true/false, or in hexadecimal format. Please read the Data Types section below if you are not familiar with the script as the section is both an ASCII Data Types and CR Script tutorial in one.

# 2. ASCII Data Types 
Script Set Elements are composed of the 32 Automata Standard Code for Information Interchange (ASCII) Data Types. The 32 types consist of 28 Plain-Old-Data (ASCII POD) Types and 4 Hierarchical Data (ASCII HD) Types. Implementations may support one or more of the ASCII Data Types. Most types are just strings, integers, floating point numbers, and arrays. Varints are variable length loosely compressed integers, Escape Sequences are just a strings of sets, and Sets are just sets of data. All data types are portable across all modern microprocessors and manual pen and paper automatons.

## i. List of Types 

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
| 27 | ESC  | Esc Seq   |    ?   | A string of Script Expresions.| 
| 28 | RS   |   File    |    N   | A set with up to 2^30-1 members and less than 2^63 bytes data.| 
| 29 | GS   |  Group    |    N   | A set with up to 2^14-1 members and less than 2^31 bytes data.| 
| 30 | RS   |  Record   |    N   | A set with up to 2^14-1 members and less than 2^15 bytes data.| 
| 31 | US   |   Unit    |    N   | Used to break sets into packets.| 

### a. List of Types Key 
| Width | Description | 
|:-----:|:-----------:| 
|  -X   | Signed integer type.| 
|   ?   | Type of unknown size.| 
|   N   | Has pre-specified buffer of size N bytes.| 
| <=N   | Has pre-specified buffer of size N bytes but can use less than that.| 
 
## ii. Boolean Types 
Boolean types in Script are represented with a single byte signed 2's complement integer where zero is false and all other values are true. Script implementations may also use ASCII 'T', 't', 'F', 'f', 'Y', 'y', 'N', and/or 'n' chars as boolean true/yes or false/no.

### Boolean Examples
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

## iii. Integers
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

## iv. Varints 
Variants are MSb variant are compressed using MSB-encoded signed and unsigned 1-to-9-byte variable-length integers. Varints use the MSb of each byte to determine if another byte is to be loaded. This allows values less than 128 to be sent using only one byte, 14-bit values in two bytes, 21-bit values in three bytes and so on.  

Both Signed and Unsigned Varints must use the most significant bit asserted is used to marks if another byte is loaded. All Script implementations shall represent signed varints as uncomplemented integers with the sign bit in the LSb. Varints may be stored uncompressed in This Room.

```
UV2 128; = 0b0000_0001_1000_0000 
UV2 255; = 0b0000_0001_1111_1111 
SV2 -64; = 0b0011_1111
```

## v. Floating-point Numbers 
Script supports, 16, 32, and 64-bit floating-point numbers, also called half, float, and double precision float-point numbers. Floating-point numbers do not lend themselves very well to varint compression, so using a 16-bit floating-point number can dramatically improve performance when low-precision is needed. 

```
HLF 0.0     ; Use a HLF to save memory and bandwidth! 
FLT 0.1     ; Wastes a lot of space! 
DBL -0.1    ; Wastes a whole lot of space!
```

## vi. Timestamps 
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

## vii. Arrays 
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

## viii. Addresses and Strings
Script supports ASCII nil-terminated strings with optional UTF-8 support, as well as strings denoted by “double quotes” with '\"' escape sequence char that may also be terminated by a nil-termination char. A Script implementation may enforce strict Unicode compliance. An Address is no different than a string other than it does not need double quotes because it may not contain whitespace.

```
SOH 123                 ; Address of two stack pushes 49->50 and a function call 51.
STX "\"Double Quotes\"" ; String that reads "Double Quotes".
```

## ix. Hash Function
The Chinese Room uses the same prime multiple hash function for everything, the only difference being the prime multiple used, which is the magic 16, 32, and 64-bit primes; which means the largest prime that fits in that data type width.

## x. Hierarchical Data Types 
Hierarchical data types (HDT) have one or more levels of hierarchy. There are hierarchical types, an Escape Sequence (ESC), three Set types with three Subset types each. Hierarchical levels are terminated using either an ASCII # 1. Overview
Searle's Chinese Room, Interposes, and Telemetry Protocol (Script) is a communications protocol, set of data structures, functional programming environment, and abstract algebra automata created from AI philosophy and mimicry sciences. The Chinese Room is 100% portable to almost any microprocessor, including manual pen and paper automata, and is optimized to run on memory constrained systems. The Chinese Room works over any communication protocol with DTLS support.

### i. Organization 
This document is organized into four primary sections: this Overview, ASCII Data Types, Chinese Room Abstract Stack Machine, and Security.

### a. Table of Contents

0. Overview
    1. Organization
    2.  Author
    3.  License
    4.  Terminology
    5.  CR Script
1. ASCII Data Types
    1.  List of Types
    2.  Boolean Types
    3.  Integers
    4.  Varints
    5.  Floating-point Numbers
    6.  Timestamps
    7.  Arrays
    8.  Addresses and Strings
    9.  Hash Function
    11. Escape Sequences
    12. Sets
3. Chinese Room Group Automata
    1. Operational Overview
    2. Chinese Room Group Automata Theorem
    3. Expressions
    4. Room Layout
4. ASCII Packet Switching Network
    1. Hardware and Firmware
    2. Packet Format
    3. Universal Polar IP Addressing
    4. Distributed Name System
5. Security
    1. DTLS/SSL
    2. Authentication
    3. Detecting Abnormal Behaviors
    4. Reporting Abnormal Behaviors
    5. Security Profiles
    6. Conformance Targets

### ii. Author 
Cale Jamison McCollough

### iii. License 
Copyright 2015-2017 (C) [Cale McCollough](mailto:cale.mccollough@gmail.com) 

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at:
* [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

### iv. Terminology 
* **I2C** – Inter-IC bus is a serial bus protocol like SPI and UART (@wiki I2C Bus). 
* **SPI** – SPI is a serial port bus like I2C and UART (@wiki SPI Bus). 
* **UART** or **Serial Port** – A standard universal asynchronous receiver/transmitter serial port bus like I2C and SPI (@wiki UART) 
* **Inter-process Communication** – Communication between threads in computers either on the same or foreign systems. (@wiki Inter-process communication).
* **Script Atomaton** – A single threaded process, background process, app, or state-based machine under the control of an Automata.
* **Script Automata** – A Chinese Room Group Automata.
* **Script Agent**– A Script agent refers to either a Script Automaton or Automata.
* **Script Portal** –A serial or packet switched communication link between two Chinese Rooms.
* **UDP** – Universal Datagram Packet.
* **Abstract Stack Machine** - An **Abstract Stack Machine** (**ASM**) is a conceptually perfect digital or manual pen and paper stack machine (@wiki Stack Machine @wiki Automata Theory).
* **Real Time** - Happening in real-time in the physical and not virtual world.
* **Virtual Simulation** - A simulation in a computer.
* **Abstract Simulation** - A **thought experiment** under conceptually ideal environment and not a virtual or physical simulation.
* **Simulation Time** - A period of time existing in a **abstract simulation** or **virtual simulation** that is not real-time.
* **Serial Byte Stream** or **Byte Stream** - A stream of octets of bits in real or simulation time.
* **Serial Devices** - An *abstract device* that can communicate input and/or output with a *serial byte stream*.
* **Serial Transmission Line** - A connection between two *Serial Devices*.
* **Abstract Serial Port** - A conceptually perfect *Serial Transmission Line* with infinite bandwidth and zero data corruption. A **ABS** is operated by writing a byte and reading a byte simultaneously.
* **Monoid Packet** - A packet that doesn't need any other packets to be complete. Script ESC Packets are examples of a *monoid packet*. An HTTP packet is an example of a *sequential packet* that requires other packets to work.

## v. CR Script 
Most of the examples in this document are written in CR Script, which is a human-readable version of Script. CR Script gets translated directly into Byte-encoded Chinese Room A*B Parameters. Numbers can be transferred either in decimal, binary, true/false, or in hexadecimal format. Please read the Data Types section below if you are not familiar with the script as the section is both an ASCII Data Types and CR Script tutorial in one.

# 2. ASCII Data Types 
Script Set Elements are composed of the 32 Automata Standard Code for Information Interchange (ASCII) Data Types. The 32 types consist of 28 Plain-Old-Data (ASCII POD) Types and 4 Hierarchical Data (ASCII HD) Types. Implementations may support one or more of the ASCII Data Types. Most types are just strings, integers, floating point numbers, and arrays. Varints are variable length loosely compressed integers, Escape Sequences are just a strings of sets, and Sets are just sets of data. All data types are portable across all modern microprocessors and manual pen and paper automatons.

## i. List of Types 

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
| 23 | AR1  | Array-1   |    N   | An array of up to 2^7-1 like primitive types 2-14.|
| 24 | AR2  | Array-2   |    N   | An array of up to 2^15-1 like primitive types 2-14.|
| 25 | AR4  | Array-4   |    N   | An array of up to 2^31-1 like primitive types 2-14.|
| 26 | AR8  | Array-8   |    N   | An array of up to 2^63-1 like primitive types 2-14.|
| 27 | ESC  | ESC SEQ   |    ?   | A string of Script Expresions.| 
| 28 | RS   |   File    |    N   | A set with up to 2^30-1 members and less than 2^63 bytes data.| 
| 29 | GS   |  Group    |    N   | A set with up to 2^14-1 members and less than 2^31 bytes data.| 
| 30 | RS   |  Record   |    N   | A set with up to 2^14-1 members and less than 2^15 bytes data.| 
| 31 | US   |   Unit    |    N   | Used to break sets into packets.| 

### a. List of Types Key 
| Width | Description | 
|:-----:|:-----------:| 
|  -X   | Signed integer type.| 
|   ?   | Type of unknown size.| 
|   N   | Has pre-specified buffer of size N bytes.| 
| <=N   | Has pre-specified buffer of size N bytes but can use less than that.| 
 
## ii. Boolean Types 
Boolean types in Script are represented with a single byte signed 2's complement integer where zero is false and all other values are true. Script implementations may also use ASCII 'T', 't', 'F', 'f', 'Y', 'y', 'N', and/or 'n' chars as boolean true/yes or false/no.

### Boolean Examples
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

## iii. Integers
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

## iv. Varints 
Variants are MSb variant are compressed using MSB-encoded signed and unsigned 1-to-9-byte variable-length integers. Varints use the MSb of each byte to determine if another byte is to be loaded. This allows values less than 128 to be sent using only one byte, 14-bit values in two bytes, 21-bit values in three bytes and so on.  

Both Signed and Unsigned Varints must use the most significant bit asserted is used to marks if another byte is loaded. All Script implementations shall represent signed varints as uncomplemented integers with the sign bit in the LSb. Varints may be stored uncompressed in This Room.

```
UV2 128; = 0b0000_0001_1000_0000 
UV2 255; = 0b0000_0001_1111_1111 
SV2 -64; = 0b0011_1111
```

## v. Floating-point Numbers 
Script supports, 16, 32, and 64-bit floating-point numbers, also called half, float, and double precision float-point numbers. Floating-point numbers do not lend themselves very well to varint compression, so using a 16-bit floating-point number can dramatically improve performance when low-precision is needed. 

```
HLF 0.0     ; Use a HLF to save memory and bandwidth! 
FLT 0.1     ; Wastes a lot of space! 
DBL -0.1    ; Wastes a whole lot of space!
```

## vi. Timestamps 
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

## vii. Arrays 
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

## viii. Addresses and Strings
Script supports ASCII nil-terminated strings with optional UTF-8 support, as well as strings denoted by “double quotes” with '\"' escape sequence char that may also be terminated by a nil-termination char. A Script implementation may enforce strict Unicode compliance. An Address is no different than a string other than it does not need double quotes because it may not contain whitespace.

```
SOH 123                 ; Address of two stack pushes 49->50 and a function call 51.
STX "\"Double Quotes\"" ; String that reads "Double Quotes".
```

## ix. Hash Function
The Chinese Room uses the same prime multiple hash function for everything, the only difference being the prime multiple used, which is the magic 16, 32, and 64-bit primes; which means the largest prime that fits in that data type width.

## x. Hierarchical Data Types 
Hierarchical data types (HDT) have one or more levels of hierarchy. There are hierarchical types, an Escape Sequence (ESC), three Set types with three Subset types each. Hierarchical levels are terminated using either an ASCII BS (index 8). For an example, see the Escape Sequence Example below. 

### xi. Escape Sequences
An Escape Sequence (ESC) is a Hierarchical data types (HDT) and finite sequence of atomic stack operations terminated by an (ASCII CR). ESC is composed of sequences of Address(s) that address the next set operation on the stack, and arguments for parameters to Script Expressions.

The expression can be terminated at any point above in the base of the stack using the ASCII CR (Carriage Return) command. When the CR command is used, all of the Expressions are then closed.

### Escape Sequence Example
```
; Hierarchy Description: 
; Let ‘A’ be a device named “A” that contains a single sub-device at index 
; ‘B’ named “dev”. 
; Let ‘B’ be a sub-device of “A” in index ‘B’ that has a function ‘foo’ at 
; index ‘D’ that takes a UI1 and returns NIL. 

DC3 A B D 1 CR           ; DC (vk_space) pushes XON ESC onto the stack.
                         ; and CR pops both A and dev off the stack.
 19 DC3                  ; Index 19 also pushes DC3 onto the stack.
                         ; DC3 also used to pop when Alt key is depressed.
 “A” dev BS              ; “A” with quotes is the string “A”. 
                         ; BS pops A off the stack.
 ESC A BS                ; ESC can be nested.
  ESC A foo 1 FF         ; FF deletes & overwrites the current ESC.
   A foo 1 DEL           ; foo doesn't need quotes & DEL deletes current ESC.
CR CR                    ; Please note there is one CR per ESC.
0xXXXXXXXX               ; followed by a 16-bit hash to verify data integrity.
```

When writing to the ESC the implementation must keep track of how many bytes have been written, and upon writing the ESC to the Data section of the Set, it must record the length of the set at the beginning of the data section.

## xii. Sets
An Escape Sequence (ESC) is a Hierarchical data types (HDT) that are like Python key-value dictionaries composed of the 32 Script types, only they may or may not have a Table of Content (TOC). A TOC contains key-type-value or type-values tuples. Sets contain Subsets that are offset using signed 2's complement integers. Sets share a standardized portable data structure that facilitates four (intended) configurations: books, bags, sequences, and graphs. Sets use contiguous memory, meaning all of the bytes are side by side and there are no pointers only offsets, with the exception of graphs.

### Set C++ Data Structure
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

## ix. Hash Function and Overhead
16, 32, and 64-bit hashes all use the same formula. You multiply the current byte by the magic prime (i.e. the largest 16, 32, or 64-bit prime) and add it to the current hash.

### a. C Hash Functions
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
### b. Hash Table Overhead
Hash Table overhead can be minized by understand the probablity of the hash table and correlating the that to the minimum acceptable amount of dynamic growing of Sets. It is fastest and best practice to predefine small, medium, large, and big data sizes in order to use object pools for optimal dynamic memory performance.
```
| Bag | Max Values | % Collisions (p) |           Overhead             |
|:---:|:----------:|:----------------:|:------------------------------:|
|  2  |     255    |    0.0001        | Ceiling (0.02*p*2^8)  = 2      |
|  4  |     2^13   |      0.1         | Ceiling (0.04*p*2^13) = 327.68 |
|  8  |     2^29   |    10^-16        | Ceiling (0.04*p*2^29) = 327.68 |
```

## ii. Sets
There are 3 sizes of Sets named after ASCII C0 Codes, File (FS), Group (GS), and Record (RS). All sets use the same interface but use 16, 32, and/or 64-bit data types.

```
using Rs = Set<byte, uint16_t, uint16_t, hash16_t>;
//< Records use the least RAM & run faster than Groups & Files on all systems.
using Gs = Set<uint16_t, uint16_t, uint32_t, hash32_t>;
//< Groups more than enough memory for mosts tasks and run faster than files.
using Fs = Set<uint32_t, uint32_t, uint64_t, hash64_t>;
//< Files are easily mapped to virtual memory, RAM, drives, and networks.
using Superset = File;
//< Supersets are the larget Set that can fit in this Chinese Room's RAM/Memory.
```

Sets can easily be converted to and from the 3 Groups Types so long as they can fit in the memory footprint. This may be useful to compress searches, reflections, metadata, system registries, etc into smaller packages to improve various performance metrics.

## i. Set Configurations and Operations

A Set may be a bag (multiset) or a unique set configured with or without a Keytable or a Hashtable respectively. The Standard Set Data Structure allows for all three configurations. The size of the header strings and collisions table is stored in the portable data structure either is zero it means the following:

### a. Kabuki Toolkit Example
```
#include <chinese_room/include/module.h>
using namespace _;

Record& record = NewRecord<NEW_RECORD_UID, kSetSmall> (record);
/*< C++ magic for statically allocating memory.  Prespecifying commonly used
    sizes aligns the memory automatically. */

if (record->collision_size > record.header_size)
    throw InvalidSetException ();
if (record->header_size == 0) {
    // It's a type-value without hashtable or keys!
}
if (record->collision_size == 0) {
    // It's a bag!
}
```

For situations where an application requires the fastest push-back performance possible, multiset and type-value sets are the fastest, lowest power, and least memory solution because there is no hash.

### a. Books
Books are key-type-value sets that have a hash table. Records use 16-bit hashes, Groups use 32-bit hashes, and Files use 64-bit hashes. For applications that require the fastest unique key searches, the more elements there are in a set the more hash table collisions you will have, so a larger Set size will give you fewer collisions, but vice versa with smaller sets a smaller hash size provides superior performance; Script easily supports both optimizations and they can be optimized automatically at run-time using Library(s).

#### Book Memory Layout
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
    |_______                               State        |
    |_______ ^ State byte N                Byte         |
    |_______ | ...                                      |
    |        | State byte 1                             |
    |___________________________________________________|
    |                                                   |  ^
    |                    Header                         |  |
    |___________________________________________________| 0x0
```

#### Book Memory Overhead 
| #Bits | Max # Members | Max Header Size | Max Data Size | Overhead Per Set | 
|:-----:|:-------------:|:---------------:|:-------------:|:----------------:| 
|   16  |      255      |     2^16        |       2^16    |   6 + 3 per index + buffer.| 
|   32  |     2^16 - 1  |     2^32        |       2^32    |   16 + 4 per index + buffer.| 
|   64  |     2^25 – 1  |     2^32        |       2^64    |   24 + 16 per index + buffer.| 

* All sizes listed in bytes.

##### Book Example 
```
RS 256B 5                                ; Preallocate a pico object of 256 
                                        ; bytes with a maximum of 5 items.
    "Item 1" UI1 23                     ; UI1 just specifies the data size.
    "Item 2" STR "Hello world!"         ; String will be stored with the 
                                        ; default buffer size. 
    "Item 3" 32 STR "Hello world!"      ; Buffer size comes before the type. 
                                        ; Implementations are responsible for
                                        ; memory aligning to a 64-bit word
                                        ; boundary for portability.
    "Item 4" 6 ESC 1 2 3 DEL DEL CR     ; It’s faster to parse script with a
                                        ; preallocated buffer size or it's lot
                                        ; of extra copying else wise.
    RS X N                              ; Creates an RS with X bytes and N items.
        "Item 1" UI4 2,747,572          ; Commas are allowed in numbers in
        "Item 2" UI4 0x0000_0000        ; integers underscores in hex values.
        "Item 3" 23 STR "Hello world!"  ; Numbers after types are always sizes.
        CR                              ; No need for a CR to close 
                                        ; preallocated books.
```

#### Example of Books with Errors 
```
RS 2 
    "Item 1" 256 STR Error!\0 ; Book2 can only store up to 255 members!
    "Item 2" GS               ; Cannot put a larger book in a smaller book!
                              ; ... Pretend there are 63 items here.
    "Item 65" BOL 1           ; Cannot possibly have more than 2^n/4-1 items!
                              ; Did not close book with CR!
``` 

### b. Bags
Bags are identical to Books but they **do not** have a hash table. Bags have a **collision_size** or zero and a non-zero **collision_size**.

#### Bag Memory Layout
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
    |_______ ^ State byte N                Byte         |
    |_______ | ...                                      |
    |        | State byte 1                             |
    |___________________________________________________|
    |                                                   |  ^
    |                    Header                         |  |
    |___________________________________________________| 0x0
```

##### Bag Example 
```
RS BAG 256 X
CR
```

### c. Sequence
Sequences are identical to Bags but they **do not** have keys and they are 64-bit word aligned on all systems for portability reasons. Sequences have a collision_size and keys_size of 0. Functionally they are identical to B-Sequences and the stored data offsets eliminate the need to scan through the header to calculate the offset. Sequences are ideal for situations where fastest possible RW access is needed.

#### Sequence Memory Layout
```

    _____________________________________________________ 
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
    |_______                               Type         |
    |_______ ^ State byte N                Byte         |
    |_______ | ...                                      |
    |        | State byte 1                             |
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

# 3. Chinese Room Abstract Stack Machine
The **Chinese Room Abstract Stack Machine** (**ASM**) is an abstract machine capable of running *Group Automata*, meaning *many robots working as one*. Script was originally designed to run over a serial connection that allows users to hack on devices in real-time with a PC keyboard with a GUI or Console Serial App so Script makes heavy use of ASCII and VK Keyboard Codes.

## i. Operational Overview
Operation of Group Automata is broken down into Chinese Room Group Automata Theory, Operations, Operation Quality of Service, Memory Use, and Portals. The operation is governed by the laws of science and mathematics.

## ii. Chinese Room Group Automata Theorem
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

## iii. Expressions
Everything in Script is one big abstract **A** = **A** * **B** **Expression**. An *Expression* is a set of abstract function calls that must be able to take multiple parameters and a B-Sequence; which is the functional programming equivalent of a return value. If it helps you remember the ESC format, they are terminated with an ASCII CR byte/operation. Operations must be performed by selecting an ASCII or UTF-8 Index followed by the parameters for that function followed by a valid set of Script arguments. A single Operation cannot be processed by itself but must be contained in an ESC. A single function call looks like this in CR Script:

```
; static const uint_t params[]     = { 1, UI4, UI8 }, 
;                     evaluation[] = { 1, NILL, NIL };
; static const Expression* expr = { “hyphenated-key-example”,
;                                   rxHeader, txHeader,
;                                   “Description”, 0 };

64 1 2 CR     ; Index 64 is the first user-definable function index.
```

each Expression must have its own stack some non-zero size. Each Operation must be referenced by a single printable ASCII or Unicode character. Each member must be either an Expression or an Operation. If the member is a device, then it must be pushed onto the top of the device stack, else it must be treated like an operation. The device stack must use the backspace command (BS) to pop devices off the stack. 

### a. B-Sequences

A **B-Sequence** is similar *scanf* and *printf* strings, only they do not mix a string to print with the types to scan or print. B-Sequences are the ideal solution for serializing almost any type of data to save and load from drives, networks, or any serial data stream. They are very easy to earn and nearly impossible to forget.

#### B-Sequence Headers

There are 3 types of B-Sequence Headers, POD and Set Headers, String Header, and Array Headers. **B-Sequences Headers** must be an array of integer types that use a single integer to represent the type, 0-31. Script implementations must scan the **Parameter Argument(s)** from foreign sources and may scan Evaluations. For Parameters, types with specified buffer sizes such as Strings and Sets, etc, the size of the buffer must be specified in the header after the type. Expression Evaluation headers must be arrays of integer and must not contain the size of the prespecified buffer size types because we just want to write to the buffer till it's full (if that ever happens).

#### POD and Set Headers

```
{ n, p_1, ,..., p_n }
```

#### String Headers

```
{ n + 1, STX, max_num_bytes, p_1, ..., p_n }
```

#### Array Headers

```
{ n + 1, ARx, cr_data_type, num_items, p_1, ..., p_n }
```

#### Evaluation Header

```
{ num_params, p_1,..., p_n } 
```

### C++ Header Examples

```
static const uint_t rxHeaderWithoutStrings[] = { 2, UI1, SI2 },   
                    rxHeaderWithStrings[]    = { 2, UI1, STX, 32 },
                    //< We need to specify the max string length.
                    rxHeaderWithArray[]      = { 2, UI1, AR1, 32, UI1 },
                    //< We need ot specifiy the exact number of bytes.
                    txHeaderWithStrings[]    = { 2, UI1, STR };
                    //< We don’t specify the max length for tx output. 
```

#### Operation C++1x Example

```
#include <chinese_room/include/module.h> 
using namespace _;

const Evaluation* Star (char_t index, Expression* expr)  {
    void* params[2]; 
    
    if (index != 'A') return 0;  //< switch statements are normally use used.
    
    static const uint_t params[] = { 2, UI4, STR, 32 }, 
                        result[] = { 2, UI4, STR }; 
    
    static const Evaluation expr = { “expression-name”,
                                     params, result,
                                     “Description”, 0 };
    if (!expr) return expr ; 
     
    uint32_t input_a, 
        input_b, 
        output_a = 1, 
        output_b = 2; 
     
    if (expr->Read (expr.params, args (params, &input_a, &input_b)))
         return ReadError(); 
     
    /// Do Operation logic here.

    return expr->Write (expr.result, args (params, &output_a, &output_b));
}
```

## iv. Room Layout

A Chinese Room in Searle's famous throught experiment is just a plain old office with a man in it who is running a manual pen and paper computer with books, filing cabinets, and *abstract stack machine*. In this room are Doors that lead to other Chinese rooms. Each Door has a Slot (i.e. a socket) that allows people in Chinese Rooms to serially communicate with other rooms with handwritten messages. Beleive it or not, this is exactly how an optimized piece of internet software works. Room layout is split into Slots, Doors, Walls, and Rooms.

## i. Doors

At the root scope of each system lies a device that has DC1, DC2, DC3, and DC4 Script Operations defined.

## ii. Memory Abstraction

Each Chinese Room uses contiguous memory with optional dynamic memory. Memory is abstracted away using c-style pointer offsets rather than pointers. This allows sets to be transferred simply by copying memory blocks; saving a lot of CPU resources and allowing for heterogeneous processing. Memory is implemented into the Room Layout because it defines a standard for sockets.

## a. Memory Usage Levels 

To abstract away the hardware, save memory, and simplify development, Script allows for 4 different memory usage levels (MUL) based upon the size of the unsigned integer used for the buffer. The sizes are 8, 16, 32, and 64-bit labeled MUL 1-4 respectively. Mallows UL(s) are bound by CPU word size. 

#### Memory Usage Level 1

MUL 1 uses an 8-bit unsigned integer for the buffer, must only allow for an 8-bit Book-1. Use MUL1 for systems with approximately 2KB or less memory. 

#### Memory Usage Level 2

MUL 2 uses a 16-bit unsigned integer for the buffer, and must only allow 8 and 16-bit Books and Books. Use MUL2 for systems with more than approximately 2KB RAM. 

#### Memory Usage Level 3

MUL 3 uses a 32-bit unsigned integer for the buffer, and must only allow 8, 16, and 32-bit Books. Use MUL3 for systems with 64KB or more RAM. 

#### Memory Usage Level 4

MUL 4 uses a 64-bit unsigned integer for the buffer and must allow for all Book and Book sizes. Use MUL4 to work with more than 4GB of data, and/or to work with Books with lots of members.

### b. ASCII Operations

All Automatons implement all the non-optional Opeartions and all Automata implemmetn all of the Optional . Printable ASCII C0 characters, VT, HT, CR, ESC, etc. must be treated as **Whitespace Operations". All Operations that are not Interrupts are executed in FIFO order.

All Automata Implement ASCII Operations 32-63, 91-96, and 123-127, and their functions shall change from Automata to Automata. The ASCII:32 Space Operation gets called from C0 operations when a **Whitespace Operation** is performed.

| Id  | ASCII | Result | Param | Description |
|:---:|:-----:|:------:|:-----:|:------------|
| 0   |  NUL  |   NIL  |  NIL  | No op.|
| 1   |  SOH  |   FS1  |  TS   | (VK_LBUTTON).|
| 2   |  STX  |   NIL  |  FS1  | (VK_RBUTTON) Logs a messages to the current log.|
| 3   |  ETX  |   NIL  |  NIL  | (VK_CANCEL) Starts a new log on the selected device.|
| 4   |  EOT  |   NIL  |  NIL  | (VK_MBUTTON) Disconnect from the Portal.|
| 5   |  ENQ  |   NIL  |  STR  | (VK_XBUTTON1) Sends an enquiry string to the requesting device.|
| 6   |  AWK  |   NIL  |  NIL  | (VK_XBUTTON2) Acknowledges system is responding correctly.|
| 7   |  BEL  |   FS1  |  NIL  | Request from an Automaton to open the Door.|
| 8   |  BS   |   NIL  |  NIL  | (VK_BACKSAPCE) Pops a device off the stack.|
| 9   |  HT   |   NIL  |  NIL  | (VK_TAB) Whitespace.|
| 10  |  LF   |   NIL  |  NIL  | Whitespace.|
| 11  |  VT   |   NIL  |  NIL  | Whitespace.|
| 12  |  FF   |   NIL  |  NIL  | (VK_CLEAR) Performs *Clear Operation*.|
| 13  |  CR   |   NIL  |  NIL  | (VK_ENTER) Whitespace.|
| 14  |  SO   |   NIL  |  NIL  | Interrupt shifts out of expression.|
| 15  |  SI   |   NIL  |  NIL  | *Open Expression Operator*.|
| 16  |  DLE  |   NIL  |  NIL  | (VK_SPACE) Undefined.|
| 17  |  DC1  |   NIL  |  NIL  | (VK_SHIFT) Interrupt pushes DC1-XON onto the stack.|
| 18  |  DC2  |   NIL  |  NIL  | (VK_CONTROL) Interrupt pushes DC2-This onto the stack.|
| 19  |  DC3  |   NIL  |  NIL  | (VK_ALT) Interrupt pushes DC3-XOFF onto the stack.|
| 20  |  DC4  |   NIL  |  NIL  | (VK_PAUSE) Pauses the system and pushes the Log onto the stack.|
| 21  |  NAK  |   NIL  |  NIL  | Reports a bad data transfer.|
| 22  |  SYN  |   NIL  |  NIL  | Pings the system and/or responds to a ping.|
| 23  |  ETB  |   NIL  |  NIL  | Undefined.|
| 24  |  CAN  |   NIL  |  NIL  | Interrupt pushes the Cancel operation onto the stack.|
| 25  |  EM   |   NIL  |  NIL  | Signals the input buffer has run out.|
| 26  |  SUB  |   NIL  |  NIL  | Reports that the previous message was an error message.|
| 27  |  ESC  |   NIL  |  ESC  | (VK_ESC) Starts an interrupt ESC.|
| 28  |  FS   |   NIL  |  NIL  | Pushes the interrupt Filesystem onto the stack (optional).|
| 29  |  GS   |   NIL  |  NIL  | Pushes the interrupt Group onto the stack (optional).|
| 30  |  RS   |   NIL  |  NIL  | Pushes the interrupt Record onto the stack (optional).|
| 31  |  US   |   NIL  |  NIL  | Pushes the Superset onto the stack (optional).|
| 32  |  ' '  |   NIL  |  NIL  | *Whitespace Operation*.  |
| 33  |  '!'  |   NIL  |  NIL  | Pre: *Factorial Operation* Post: *Importantce Operation*.  |
| 34  |  '\"' |   NIL  |  NIL  | Starts processing a key or string. |
| 35  |  '#'  |   NIL  |  NIL  | Implementation specific.  |
| 36  |  '$'  |   NIL  |  NIL  | Implementation specific.  |
| 37  |  '%'  |   NIL  |  NIL  | Performs binary bitwise **Division Operation** on A & B.  |
| 38  |  '&'  |   NIL  |  NIL  | Performs binary bitwise **And Operation** on A & B. |
| 39  | '\''  |   NIL  |  NIL  | Implementation specific.  |
| 40  |  '('  |   NIL  |  NIL  | *Expression Open Operation*.  |
| 41  |  ')'  |   NIL  |  NIL  | *Expression Closure Operation**.  |
| 42  |  '*'  |   NIL  |  NIL  | Performs binary *Multiply Operation* on A * B.  |
| 43  |  '+'  |   NIL  |  NIL  | Performs binary *Plus Operation* on A + B.  |
| 44  |  ','  |   NIL  |  NIL  | Separate Ideas Operation.  |
| 45  |  '-'  |   NIL  |  NIL  | *Flag Operation*.  |
| 46  |  '.'  |   NIL  |  NIL  | *Closure Operation*.  |
| 47  |  '/'  |   NIL  |  NIL  | Duplicate DC2 Functionlity.  |
| 48  |  '0'  |   NIL  |  NIL  | Number Parsing Operation.|
| 49  |  '1'  |   NIL  |  NIL  | Number Parsing Operation.|
| 50  |  '2'  |   NIL  |  NIL  | Number Parsing Operation.|
| 51  |  '3'  |   NIL  |  NIL  | Number Parsing Operation.|
| 52  |  '4'  |   NIL  |  NIL  | Number Parsing Operation.|
| 53  |  '5'  |   NIL  |  NIL  | Number Parsing Operation.|
| 54  |  '6'  |   NIL  |  NIL  | Number Parsing Operation.|
| 55  |  '7'  |   NIL  |  NIL  | Number Parsing Operation.|
| 56  |  '8'  |   NIL  |  NIL  | Number Parsing Operation.|
| 57  |  '9'  |   NIL  |  NIL  | Number Parsing Operation.|
| 58  |  ':'  |   NIL  |  NIL  | Performs binary bitwise **XOR Operation** on A : B.  |
| 59  |  ';'  |   NIL  |  NIL  | *Matrix Sepration Operator**.  |
| 60  |  '<'  |   NIL  |  NIL  | Binary **Greater Than Opeartor** 0 if A == B, negative if A < B, and positive if A > B. |
| 61  |  '='  |   NIL  |  NIL  | Performs binary **Equality Operation** on A + B..  |
| 62  |  '>'  |   NIL  |  NIL  | Binary **Greater Than Opeartor** 0 if A == B, negative if A > B, and positive if A < B. |
| 63  |  '?'  |   NIL  |  NIL  | Queries the currently selected Operation for Metadata. |
| 64  |  '@'  |   NIL  |  NIL  | (Automata). |
| 91  |  '['  |   NIL  |  NIL  | (Automata) Start parsing of M x N Matrix. |
| 92  |  '\'  |   NIL  |  NIL  | (Automata). |
| 93  |  ']'  |   NIL  |  NIL  | (Automata) Finishes parsing of M x N Matrix. |
| 94  |  '^'  |   NIL  |  NIL  | Performs **Exponent Operation** on **A**^**B**. | 
| 95  |  '_'  |   NIL  |  NIL  | (Automata). |
| 96  |  '`'  |   NIL  |  NIL  | (Automata). |
| 123 |  '{'  |   NIL  |  NIL  | Implementation specific function that is called before SI. |
| 124 |  '|'  |   NIL  |  NIL  | Performs binary bitwise **Or Operation** on A \| B. |
| 125 |  '}'  |   NIL  |  NIL  | (Automata). |
| 126 |  '~'  |   NIL  |  NIL  | Performs binary bitwise **Not Operation** on A \| B. |
| 127 |  DEL  |   NIL  |  NIL  | (VK_DELETE) Performs **Delete Operation**. |

#### Cache Search Operation

**Cache Search Operation** or **ASCII SOH Operation** is an operation that searches for a locally cached version of an object before consulting the ICAN3 DNS authority.

#### Open Expression Operation

A **Open Expression Operation** or **ASCII SI Operation** is used to open an *Expression Stack Level*. The operation may be hooked using the *ASCII '(' Operation* before calling SI.

#### Close Expression Operation

**ASCII SO Operation** is used to open an *Expression Stack Level*. The operation may be hooked using the *ASCII '(' Operation* before calling SI.

#### Clear Expression Operation

Clears the current Expression without deleting it.

#### Importantce Operation

**Important Operation** performs  Raises the *Importance Level* for each consecutive ASCII '!' byte.

#### Division Operation

*Division Operation* by default performs a mathematical division of the current object and *B-Sequence Operand*. The operation may be overwritten in non-root context.

#### Multiply Operation

*Multiply Operation* or **ASCII '/' Operation** by default performs a mathematical multiplication of the current object and *B-Sequence Operand*. The operation may be overwritten in non-root context.

#### Plus Operation

*Plus Operation* by default performs a mathematical addition of the current object and *B-Sequence Operand*. The operation may be overwritten in non-root context.

#### Subtraction Operation

*Subtraction Operation* by default performs a mathematical subtraction of the current object and *B-Sequence Operand*. The operation may be overwritten in non-root context.

#### Closure Operation

Signals the current automaton to finish processing a word.

#### Separation Operator

*Separation Operator* does nothing by default but may be overridden to allow for faster parsing of *Separation of Ideas*.

#### Cancel Expression Operation

ASCII 24:CAN byte, or CAN Op, is used to for canceling operations. When an error is made on the sender side, they can cancel the operation by sending a stream of CAN bytes. Once a host receives a CAN Op it is 

#### Clear Expression Operation

#### Open Expression Operation

#### Closure Operation

#### Importantce Operation

#### Closure Operation

#### Separation Operator

*Separation Operator* used to separate *Set Elements* and does nothing by default, but may be overridden to perform logic between parsing of elements.

#### Logical AND Operation

**Logical AND Operation** performs a *Logical AND* on the current Evaluation with the next Escape B-Sequence.

#### Bitwise AND Operation

**Bitwise AND Operation** performs a *Bitwise AND* on the current Evaluation with the next Escape B-Science.

#### Logical OR Operation

**Logical Or Operation** performs a *Logical OR* on the current Evaluation with the next Escape B-Sequence.

#### Bitwise OR Operation

**Bitwise Or Operation** performs a *Bitwise OR* on the current Evaluation with the next Escape B-Sequence.

#### Logical XOR Operation

**Logical XOR Operation** performs a *Logical XOR* on the current Evaluation with the next Escape B-Sequence.

#### Bitwise XOR Operation

**Bitwise XOR Operation** performs a *Bitwise XOR* or the current Evaluation with the next Escape B-Sequence.

#### Logical NOT Operation

**Logical NOT Operation** performs a *Logical NOT* on the current Evaluation with the next Escape B-Sequence.

#### Bitwise NOT Operation

**Bitwise NOT Operation** ("~~" Operation), performs a *Bitwise NOT* or the current Evaluation with the next Escape B-Sequence.

#### Exponent Operation

**Exponent Operations** (**Exp Op** or **Exp Ops**) work similarly to math exponents only with A*B operations. **Exp Ops** work by specifying the number of loops **Varint**. If the value of the Varint is **NaN** then it is a **Infinite Exponential Operations** (**IEO**). **IEOs** are functionally identical to while loops. **Loops** are exited prematurely using the **Clear Operation**.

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

### c. Expression Evaluations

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

### d. Interrupt Operations
Interrupt procedures may be initiated using the ESC command. Due to the nature of real-time systems, interrupt procedures must not take any parameters. To regain control a Script system, implementations must be able to stream a series of ESC bytes to the target system.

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

## a. Message delivery retry

Message delivery retry is performed using a special Book that  

### b. Message Receipt 

### c. Message Ordering

Message ordering is performed using a Library and function calls.

### d. Observed Operations

Some Operations may be observed by a list of Observers. When an Operation is Observed, any time any of the operation is called, the Observer will report it's changed to the broker. 

### e. Handling Errors

Errors must be handled before calling automated Operations.

# 3. ASCII Packet Switching Network

The **Automata Standard Code for Information Interchange Packet Switching Network** (**ASCII PSN**) is an Open Source set of hardware, firmware, and software for running the Intergalactic Council of Natural and Artificial Neural Networks (ICAN3) and the Intergalactic Internet.

## i. Hardware and Firmware
All hardware and firmware sources are available for free licensed under *Apache 2.0 License and Compatible Licenses*. All code can be found at [github.com/kabuki-project](github.com/kabuki-project).3-Way Handshake Example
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

## ii. Routing Bytes vs Operations

## iii. Packet Format

An ASCII packet consists of a

## iv. Distributed Name System

# 5. Security

Script is a mid-level protocol that runs on most communication protocols, and security is handled differently for different protocols.

## i. DTLS/SSL
@todo Write me!

## ii. Authentication
@todo Write me!

### a. Automatons by Automatons
@todo Write me!

### b. Automata by Automatons
@todo Write me!

### c. Automatons by Automata
@todo Write me!

### d. Automata by Automata
@todo Write me!

## iii. Detecting Abnormal Behaviors

Abnormal behavior can be recognized by checking the Integrity of ESC

### a. Integrity of ESC

ESC must be checked for integrity before calling the operation if using an insecure transmission line.

### b. Detecting Compromise of Automata and Automatons

Compromised daemons and agents can be detected by monitoring. 

* Invalid Operations.
* Timing out during Operations. 
* Not closing ESC. 
* Losing low-level connection link. 
* Malformed UTF-8 strings. 

It is out of the scope of Script to detect variables that are out of range for parameter inputs in Operations.

### c. Detecting Compromise of Automata and Automata

## iv. Reporting Abnormal Behaviour

### a. Reporting Compromised Automatons

Automatons cannot handle Automata errors and must report them directly to another Automaton.

### b. Reporting Compromised Automata

Compromised Automata shall be reported to the Intergalactic Council of Artifical and Natural Neural Nets (ICAN3) for immediate removal from the Intergalactic Internet Service Providers (IISP) distributed hash table.

## iv. Portals
 
A portal is a connection that connects two rooms. The following is a short list of some of the protocols used in this spec. This is a living document that will be standardized many times thus do not expect this to be the only Portals; as that would be silly.

### i. Room-to-Room Connections 

Room-to-Room (R2R) Connections are connections from one Chinese Room to another without any network in between. SPI and UART are primary examples. In these cases, synchronization is different, and often dependent on the specific UART hardware. Due to Script's ESC, Script can be streamed serially without the need for any special hardware to start the sequence or control traffic. Often is the case with devices with non-ideal electronic components, the connection will sometimes cut out, and junk data will get streamed to the target. In this situation, streaming a stream of NIL commands will. Sometimes a target will be expecting much more data streamed to it, so to snap the device out of it, an interrupt method is required. There is a different interrupt protocol for each communication protocol. 

### ii. UART

UART ports operate like a **Abstract Serial Port** with an *Imperfect Transmission Line*. For UART transmission lines Script uses the same interrupt system as the DMX512 Protocol, the difference being rather than 512 bytes an ESC is sent.

### iii. SPI

#### a. SPI Interrupt

A Chip Select pin is used to interrupt SPI devices. 

### iv. I2C

Devices connected to I2C, Serial, and SPI do not require additional security measures. These are hard-wired devices so they are assumed to be a slave-master relationship. 

#### a. SPI Interrupt

@todo Write me! 

### iv. CAN
Devices connected to I2C, Serial, and SPI do not require additional security measures. These are hard-wired devices so they are assumed to be a slave-master relationship. 

#### a. CAN Interrupt

@todo Write me! 

### iv. Bluetooth
Bluetooth connections operate similarly to **UART Portals**. 

#### a. CAN Interrupt

@todo Write me! 

### iv. UDP
User Datagram Protocol is designed to run over less than ideal network conditions and may have dropped packets. UDP packets have packet size limitations of up to 64KB. UDP does not have an interrupt feature because each packet is considered a **Monoid Packet**.

### v. Interprocess

Inter-process communication is assumed to be a secure connection without data loss, but this behavior is not guaranteed. 

## v. Security Profiles
@todo Write me.

## vi. Slave Profiles
A slave device assumes that there is another Automaton or Automata performing the security role.

## vii. Conformance Targets
Script has two currently supported conformance targets: Automaton and Automata.

### i. Automaton

A target is certified to be a Script Automaton if the requirements for Section one and two are met. Automatons must implement functions 0 through 31.

### ii. Automata
A target is certified as a Script Automata if the requirements of Section One, Two, and Three are meet. Automata must implement functions 32 through 63.
(index 8). For an example, see the Escape Sequence Example below. 

### xi. Escape Sequences
An Escape Sequence (ESC) is a Hierarchical data types (HDT) and finite sequence of atomic stack operations terminated by an (ASCII CR). ESC is composed of sequences of Address(s) that address the next set operation on the stack, and arguments for parameters to Script Expressions.

The expression can be terminated at any point above in the base of the stack using the ASCII CR (Carriage Return) command. When the CR command is used, all of the Expressions are then closed.

### Escape Sequence Example
```
; Hierarchy Description: 
; Let ‘A’ be a device named “A” that contains a single sub-device at index 
; ‘B’ named “dev”. 
; Let ‘B’ be a sub-device of “A” in index ‘B’ that has a function ‘foo’ at 
; index ‘D’ that takes a UI1 and returns NIL. 

DC3 A B D 1 CR           ; DC3 (vk_space) pushes XON ESC onto the stack.
                         ; and CR pops both A and dev off the stack.
 19 DC3                  ; Index 19 also pushes DC3 onto the stack.
                         ; DC3 also used to pop when Alt key is depressed.
 “A” dev DEL             ; “A” with quotes is the string “A”. 
                         ; BS pops A off the stack.
 ESC A DEL               ; ESC can be nested.
  ESC A foo 1 FF         ; FF deletes & overwrites the current ESC.
   A foo 1 DEL           ; foo doesn't need quotes & DEL deletes current ESC.
CR CR                    ; Please note there is one CR per ESC.
0xXXXXXXXX               ; followed by a 16-bit hash to verify data integrity.
```

When writing to the ESC the implementation must keep track of how many bytes have been written, and upon writing the ESC to the Data section of the Set, it must record the length of the set at the beginning of the data section.

## xii. Sets
An Escape Sequence (ESC) is a Hierarchical data types (HDT) that are like Python key-value dictionaries composed of the 32 Script types, only they may or may not have a Table of Content (TOC). A TOC contains key-type-value or type-values tuples. Sets contain Subsets that are offset using signed 2's complement integers. Sets share a standardized portable data structure that facilitates four (intended) configurations: books, bags, sequences, and graphs. Sets use contiguous memory, meaning all of the bytes are side by side and there are no pointers only offsets, with the exception of graphs.

### Set C++ Data Structure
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

## ix. Hash Function and Overhead
16, 32, and 64-bit hashes all use the same formula. You multiply the current byte by the magic prime (i.e. the largest 16, 32, or 64-bit prime) and add it to the current hash.

### a. C Hash Functions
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
### b. Hash Table Overhead
Hash Table overhead can be minized by understand the probablity of the hash table and correlating the that to the minimum acceptable amount of dynamic growing of Sets. It is fastest and best practice to predefine small, medium, large, and big data sizes in order to use object pools for optimal dynamic memory performance.
```
| Bag | Max Values | % Collisions (p) |           Overhead             |
|:---:|:----------:|:----------------:|:------------------------------:|
|  2  |     255    |    0.0001        | Ceiling (0.02*p*2^8)  = 2      |
|  4  |     2^13   |      0.1         | Ceiling (0.04*p*2^13) = 327.68 |
|  8  |     2^29   |    10^-16        | Ceiling (0.04*p*2^29) = 327.68 |
```

## ii. Sets
There are 3 sizes of Sets named after ASCII C0 Codes, File (FS), Group (GS), and Record (RS). All sets use the same interface but use 16, 32, and/or 64-bit data types.

```
using Rs = Set<byte, uint16_t, uint16_t, hash16_t>;
//< Records use the least RAM & run faster than Groups & Files on all systems.
using Gs = Set<uint16_t, uint16_t, uint32_t, hash32_t>;
//< Groups more than enough memory for mosts tasks and run faster than files.
using Fs = Set<uint32_t, uint32_t, uint64_t, hash64_t>;
//< Files are easily mapped to virtual memory, RAM, drives, and networks.
using Superset = File;
//< Supersets are the larget Set that can fit in this Chinese Room's RAM/Memory.
```

Sets can easily be converted to and from the 3 Groups Types so long as they can fit in the memory footprint. This may be useful to compress searches, reflections, metadata, system registries, etc into smaller packages to improve various performance metrics.

## i. Set Configurations and Operations

A Set may be a bag (multiset) or a unique set configured with or without a Keytable or a Hashtable respectively. The Standard Set Data Structure allows for all three configurations. The size of the header strings and collisions table is stored in the portable data structure either is zero it means the following:

### a. Kabuki Toolkit Example
```
#include <chinese_room/include/module.h>
using namespace _;

Record& record = NewRecord<NEW_RECORD_UID, kSetSmall> (record);
/*< C++ magic for statically allocating memory.  Prespecifying commonly used
    sizes aligns the memory automatically. */

if (record->collision_size > record.header_size)
    throw InvalidSetException ();
if (record->header_size == 0) {
    // It's a type-value without hashtable or keys!
}
if (record->collision_size == 0) {
    // It's a bag!
}
```

For situations where an application requires the fastest push-back performance possible, multiset and type-value sets are the fastest, lowest power, and least memory solution because there is no hash.

### a. Books
Books are key-type-value sets that have a hash table. Records use 16-bit hashes, Groups use 32-bit hashes, and Files use 64-bit hashes. For applications that require the fastest unique key searches, the more elements there are in a set the more hash table collisions you will have, so a larger Set size will give you fewer collisions, but vice versa with smaller sets a smaller hash size provides superior performance; Script easily supports both optimizations and they can be optimized automatically at run-time using Library(s).

#### Book Memory Layout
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
    |_______                               State        |
    |_______ ^ State byte N                Byte         |
    |_______ | ...                                      |
    |        | State byte 1                             |
    |___________________________________________________|
    |                                                   |  ^
    |                    Header                         |  |
    |___________________________________________________| 0x0
```

#### Book Memory Overhead 
| #Bits | Max # Members | Max Header Size | Max Data Size | Overhead Per Set | 
|:-----:|:-------------:|:---------------:|:-------------:|:----------------:| 
|   16  |      255      |     2^16        |       2^16    |   6 + 3 per index + buffer.| 
|   32  |     2^16 - 1  |     2^32        |       2^32    |   16 + 4 per index + buffer.| 
|   64  |     2^25 – 1  |     2^32        |       2^64    |   24 + 16 per index + buffer.| 

* All sizes listed in bytes.

##### Book Example 
```
RS 256B 5                                ; Preallocate a pico object of 256 
                                        ; bytes with a maximum of 5 items.
    "Item 1" UI1 23                     ; UI1 just specifies the data size.
    "Item 2" STR "Hello world!"         ; String will be stored with the 
                                        ; default buffer size. 
    "Item 3" 32 STR "Hello world!"      ; Buffer size comes before the type. 
                                        ; Implementations are responsible for
                                        ; memory aligning to a 64-bit word
                                        ; boundary for portability.
    "Item 4" 6 ESC 1 2 3 DEL DEL CR     ; It’s faster to parse script with a
                                        ; preallocated buffer size or it's lot
                                        ; of extra copying else wise.
    RS X N                              ; Creates an RS with X bytes and N items.
        "Item 1" UI4 2,747,572          ; Commas are allowed in numbers in
        "Item 2" UI4 0x0000_0000        ; integers underscores in hex values.
        "Item 3" 23 STR "Hello world!"  ; Numbers after types are always sizes.
        CR                              ; No need for a CR to close 
                                        ; preallocated books.
```

#### Example of Books with Errors 
```
RS 2 
    "Item 1" 256 STR Error!\0 ; Book2 can only store up to 255 members!
    "Item 2" GS               ; Cannot put a larger book in a smaller book!
                              ; ... Pretend there are 63 items here.
    "Item 65" BOL 1           ; Cannot possibly have more than 2^n/4-1 items!
                              ; Did not close book with CR!
``` 

### b. Bags
Bags are identical to Books but they **do not** have a hash table. Bags have a **collision_size** or zero and a non-zero **collision_size**.

#### Bag Memory Layout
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
    |_______ ^ State byte N                Byte         |
    |_______ | ...                                      |
    |        | State byte 1                             |
    |___________________________________________________|
    |                                                   |  ^
    |                    Header                         |  |
    |___________________________________________________| 0x0
```

##### Bag Example 
```
RS BAG 256 X
CR
```

### c. Sequence
Sequences are identical to Bags but they **do not** have keys and they are 64-bit word aligned on all systems for portability reasons. Sequences have a collision_size and keys_size of 0. Functionally they are identical to B-Sequences and the stored data offsets eliminate the need to scan through the header to calculate the offset. Sequences are ideal for situations where fastest possible RW access is needed.

#### Sequence Memory Layout
```

    _____________________________________________________ 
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
    |_______                               Type         |
    |_______ ^ State byte N                Byte         |
    |_______ | ...                                      |
    |        | State byte 1                             |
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

# 3. Chinese Room Abstract Stack Machine
The **Chinese Room Abstract Stack Machine** (**ASM**) is an abstract machine capable of running *Group Automata*, meaning *many robots working as one*. Script was originally designed to run over a serial connection that allows users to hack on devices in real-time with a PC keyboard with a GUI or Console Serial App so Script makes heavy use of ASCII and VK Keyboard Codes.

## i. Operational Overview
Operation of Group Automata is broken down into Chinese Room Group Automata Theory, Operations, Operation Quality of Service, Memory Use, and Portals. The operation is governed by the laws of science and mathematics.

## ii. Chinese Room Group Automata Theorem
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

## iii. Expressions
Everything in Script is one big abstract **A** = **A** * **B** **Expression**. An *Expression* is a set of abstract function calls that must be able to take multiple parameters and a B-Sequence; which is the functional programming equivalent of a return value. If it helps you remember the ESC format, they are terminated with an ASCII CR byte/operation. Operations must be performed by selecting an ASCII or UTF-8 Index followed by the parameters for that function followed by a valid set of Script arguments. A single Operation cannot be processed by itself but must be contained in an ESC. A single function call looks like this in CR Script:

```
; static const uint_t params[]     = { 1, UI4, UI8 }, 
;                     evaluation[] = { 1, NILL, NIL };
; static const Expression* expr = { “hyphenated-key-example”,
;                                   rxHeader, txHeader,
;                                   “Description”, 0 };

64 1 2 CR     ; Index 64 is the first user-definable function index.
```

each Expression must have its own stack some non-zero size. Each Operation must be referenced by a single printable ASCII or Unicode character. Each member must be either an Expression or an Operation. If the member is a device, then it must be pushed onto the top of the device stack, else it must be treated like an operation. The device stack must use the backspace command (BS) to pop devices off the stack.

### a. B-Sequences

A **B-Sequence** is similar *scanf* and *printf* strings, only they do not mix a string to print with the types to scan or print. B-Sequences are the ideal solution for serializing almost any type of data to save and load from drives, networks, or any serial data stream. They are very easy to earn and nearly impossible to forget.

#### B-Sequence Headers

There are 3 types of B-Sequence Headers, POD and Set Headers, String Header, and Array Headers. **B-Sequences Headers** must be an array of integer types that use a single integer to represent the type, 0-31. Script implementations must scan the **Parameter Argument(s)** from foreign sources and may scan Evaluations. For Parameters, types with specified buffer sizes such as Strings and Sets, etc, the size of the buffer must be specified in the header after the type. Expression Evaluation headers must be arrays of integer and must not contain the size of the prespecified buffer size types because we just want to write to the buffer till it's full (if that ever happens).

#### POD and Set Headers

```
{ n, p_1, ,..., p_n }
```

#### String Headers

```
{ n + 1, STX, max_num_bytes, p_1, ..., p_n }
```

#### Array Headers

```
{ n + 1, ARx, cr_data_type, num_items, p_1, ..., p_n }
```

#### Evaluation Header

```
{ num_params, p_1,..., p_n } 
```

### C++ Header Examples

```
static const uint_t rxHeaderWithoutStrings[] = { 2, UI1, SI2 },   
                    rxHeaderWithStrings[]    = { 2, UI1, STX, 32 },
                    //< We need to specify the max string length.
                    rxHeaderWithArray[]      = { 2, UI1, AR1, 32, UI1 },
                    //< We need ot specifiy the exact number of bytes.
                    txHeaderWithStrings[]    = { 2, UI1, STR };
                    //< We don’t specify the max length for tx output. 
```

#### Operation C++1x Example

```
#include <chinese_room/include/module.h> 
using namespace _;

const Evaluation* Star (char_t index, Expression* expr)  {
    void* params[2]; 
    
    if (index != 'A') return 0;  //< switch statements are normally use used.
    
    static const uint_t params[] = { 2, UI4, STR, 32 }, 
                        result[] = { 2, UI4, STR }; 
    
    static const Evaluation expr = { “expression-name”,
                                     params, result,
                                     “Description”, 0 };
    if (!expr) return expr ; 
     
    uint32_t input_a, 
        input_b, 
        output_a = 1, 
        output_b = 2; 
     
    if (expr->Read (expr.params, args (params, &input_a, &input_b)))
         return ReadError(); 
     
    /// Do Operation logic here.

    return expr->Write (expr.result, args (params, &output_a, &output_b));
}
```

### b. Expression Scanner FSM

Finite State Machine uses a stack of state indexes for all states that have bidirectional arrows. States without bidirectional arrows do not use a stack because they have no nested states. Once the B-Sequence has been scanned and hash verfied, the data has thought to be in the correct format but has not been verified to be bounded in determinant ranges (@see Bounding Escape Sequences).

![Expression Scanner FSM](https://github.com/kabuki-starship/kabuki-toolkit/wiki/expression-scanner-fsm.jpg)

## iv. Room Layout

A Chinese Room in Searle's famous thought experiment is just a plain old office with a man in it who is running a manual pen and paper computer with books, filing cabinets, and *abstract stack machine*. In this room are Doors that lead to other Chinese rooms. Each Door has a Slot (i.e. a socket) that allows people in Chinese Rooms to serially communicate with other rooms with handwritten messages. Beleive it or not, this is exactly how an optimized piece of internet software works. Room layout is split into Slots, Doors, Walls, and Rooms.

## i. Doors

At the root scope of each system lies a device that has DC1, DC2, DC3, and DC4 Script Operations defined.

## ii. Memory Abstraction

Each Chinese Room uses contiguous memory with optional dynamic memory. Memory is abstracted away using c-style pointer offsets rather than pointers. This allows sets to be transferred simply by copying memory blocks; saving a lot of CPU resources and allowing for heterogeneous processing. Memory is implemented into the Room Layout because it defines a standard for sockets.

## a. Memory Usage Levels 

To abstract away the hardware, save memory, and simplify development, Script allows for 4 different memory usage levels (MUL) based upon the size of the unsigned integer used for the buffer. The sizes are 8, 16, 32, and 64-bit labeled MUL 1-4 respectively. Mallows UL(s) are bound by CPU word size. 

#### Memory Usage Level 1

MUL 1 uses an 8-bit unsigned integer for the buffer, must only allow for an 8-bit Book-1. Use MUL1 for systems with approximately 2KB or less memory. 

#### Memory Usage Level 2

MUL 2 uses a 16-bit unsigned integer for the buffer, and must only allow 8 and 16-bit Books and Books. Use MUL2 for systems with more than approximately 2KB RAM. 

#### Memory Usage Level 3

MUL 3 uses a 32-bit unsigned integer for the buffer, and must only allow 8, 16, and 32-bit Books. Use MUL3 for systems with 64KB or more RAM. 

#### Memory Usage Level 4

MUL 4 uses a 64-bit unsigned integer for the buffer and must allow for all Book and Book sizes. Use MUL4 to work with more than 4GB of data, and/or to work with Books with lots of members.

### b. C0 Operations

All Automatons rely on the first 32 ASCII C0 Operations 0-32. Printable ASCII C0 characters, VT, HT, CR, ESC, etc. must be treated as **Whitespace Operations". All Operations that are not Interrupts are executed in FIFO order.

| Id  | ASCII | Result | Param | Description |
|:---:|:-----:|:------:|:-----:|:------------|
| 0   |  NUL  |   NIL  |  NIL  | No op.|
| 1   |  SOH  |   FS1  |  TS   | (VK_LBUTTON) Starts a *Cache Search Operation*.|
| 2   |  STX  |   NIL  |  STX  | (VK_RBUTTON) Logs a messages to the current log.|
| 3   |  ETX  |   NIL  |  NIL  | (VK_CANCEL) Starts a new log on the selected device.|
| 4   |  EOT  |   NIL  |  NIL  | (VK_MBUTTON) Disconnect from the Portal.|
| 5   |  ENQ  |   NIL  |  STR  | (VK_XBUTTON1) Sends an enquiry string to the requesting device.|
| 6   |  AWK  |   NIL  |  NIL  | (VK_XBUTTON2) Acknowledges system is responding correctly.|
| 7   |  BEL  |   FS1  |  NIL  | Request from an Automaton to open the Door.|
| 8   |  BS   |   NIL  |  NIL  | (VK_BACKSAPCE) Pops a device off the stack.|
| 9   |  HT   |   NIL  |  NIL  | (VK_TAB) Whitespace.|
| 10  |  LF   |   NIL  |  NIL  | Whitespace.|
| 11  |  VT   |   NIL  |  NIL  | Whitespace.|
| 12  |  FF   |   NIL  |  NIL  | (VK_CLEAR) Performs **Clear Operation**.|
| 13  |  CR   |   NIL  |  NIL  | (VK_ENTER) Whitespace.|
| 14  |  SO   |   NIL  |  NIL  | Interrupt shifts out of expression.|
| 15  |  SI   |   NIL  |  NIL  | Interrupt shifts into expression.|
| 16  |  DLE  |   NIL  |  NIL  | (VK_SPACE) Undefined.|
| 17  |  DC1  |   NIL  |  NIL  | (VK_SHIFT) Interrupt pushes DC1-XON onto the stack.|
| 18  |  DC2  |   NIL  |  NIL  | (VK_CONTROL) Interrupt pushes DC2-This onto the stack.|
| 19  |  DC3  |   NIL  |  NIL  | (VK_ALT) Interrupt pushes DC3-XOFF onto the stack.|
| 20  |  DC4  |   NIL  |  NIL  | (VK_PAUSE) Pauses the system and pushes the Log onto the stack.|
| 21  |  NAK  |   NIL  |  NIL  | Reports a bad data transfer.|
| 22  |  SYN  |   NIL  |  NIL  | Pings the system and/or responds to a ping.|
| 23  |  ETB  |   NIL  |  NIL  | Undefined.|
| 24  |  CAN  |   NIL  |  NIL  | Interrupt pushes the Cancel operation onto the stack.|
| 25  |  EM   |   NIL  |  NIL  | Signals the input buffer has run out.|
| 26  |  SUB  |   NIL  |  NIL  | Reports that the previous message was an error message.|
| 27  |  ESC  |   NIL  |  ESC  | (VK_ESC) Starts an interrupt ESC.|
| 28  |  FS   |   NIL  |  NIL  | Pushes the interrupt Filesystem onto the stack (optional).|
| 29  |  GS   |   NIL  |  NIL  | Pushes the interrupt Group onto the stack (optional).|
| 30  |  RS   |   NIL  |  NIL  | Pushes the interrupt Record onto the stack (optional).|
| 31  |  US   |   NIL  |  NIL  | Pushes the Superset onto the stack (optional).|

### c. ASCII  Operations

All Automata Implement ASCII Operations 32-63, 91-96, and 123-127, but not all Automatons. The implementation of some features may change from Automata to Automata when not in *Root Scope*. The ASCII:32 Space Operation gets called from C0 operations when a **Whitespace Operation** is performed.

| Index | ASCII | Description |
|:-----:|:-----:|:------------|
|  32   |  ' '  | **Whitespace Operation**.  |
|  33   |  '!'  | Pre: **Factorial Operation** Post: **Importantce Operation**.  |
|  34   |  '\"' | Starts processing a key or string. |
|  35   |  '#'  | Implementation specific.  |
|  36   |  '$'  | Implementation specific.  |
|  37   |  '%'  | Performs binary bitwise **Division Operation** on A & B.  |
|  38   |  '&'  | Performs binary bitwise **And Operation** on A & B. |
|  39   | '\''  | Implementation specific.  |
|  40   |  '('  | **Expression Open Operation**.  |
|  41   |  ')'  | **Expression Closure Operation**.  |
|  42   |  '*'  | Performs binary **Multiply Operation** on A * B.  |
|  43   |  '+'  | Performs binary **Plus Operation** on A + B.  |
|  44   |  ','  | Separate Ideas Operation.  |
|  45   |  '-'  | **Flag Operation**.  |
|  46   |  '.'  | **Closure Operation**.  |
|  47   |  '/'  | Duplicate DC2 Functionlity.  |
|  48   |  '0'  | Number Parsing Operation.|
|  49   |  '1'  | Number Parsing Operation.|
|  50   |  '2'  | Number Parsing Operation.|
|  51   |  '3'  | Number Parsing Operation.|
|  52   |  '4'  | Number Parsing Operation.|
|  53   |  '5'  | Number Parsing Operation.|
|  54   |  '6'  | Number Parsing Operation.|
|  55   |  '7'  | Number Parsing Operation.|
|  56   |  '8'  | Number Parsing Operation.|
|  57   |  '9'  | Number Parsing Operation.|
|  58   |  ':'  | Performs binary bitwise **XOR Operation** on A : B.  |
|  59   |  ';'  | **Separation Operator** separates **Ideas**.  |
|  60   |  '<'  | Binary **Greater Than Opeartor** 0 if A == B, negative if A < B, and positive if A > B. |
|  61   |  '='  | Performs binary **Equality Operation** on A + B..  |
|  62   |  '>'  | Binary **Greater Than Opeartor** 0 if A == B, negative if A > B, and positive if A < B. |
|  63   |  '?'  | Queries the currently selected Operation for Metadata. |
|  64   |  '@'  | Scan key. |
|  91   |  '['  | (Optional) Starts parsing an **ASCII Matrix**. |
|  92   |  '\'  | Implementation specific. |
|  93   |  ']'  | (Optional) Finishes parsing an **ASCII Matrix**specific. |
|  94   |  '^'  | Performs **Exponent Operation** on **A**^**B** and used for performing for and while loops. | 
|  95   |  '_'  | Implementation specific. |
|  96   |  '`'  | Implementation specific. |
|  123  |  '{'  | Implementation specific. |
|  124  |  '|'  | Performs binary bitwise **Or Operation** on A \| B. |
|  125  |  '}'  | Implementation specific. |
|  126  |  '~'  | Performs binary bitwise **Not Operation** on A \| B. |
|  127  |  DEL  | (VK_DELETE) Performs stac. |

#### Cache Search Operation

A *Cache Search Operation* is an operation that searches for a locally cached version of an object before consulting the ICAN3 DNS authority.

#### Clear Expression Operation

Clears the current Expression without deleting it.

#### Open Expression Operation

*ASCII SI Operation* is used to open an *Expression Stack Level*. The operation may be hooked using the *ASCII '(' Operation* before calling SI.

#### Close Expression Operation

**ASCII SO Operation** is used to open an *Expression Stack Level*. The operation may be hooked using the *ASCII '(' Operation* before calling SI.

#### Importantce Operation

**Importantce Operation** performs  Raises the *Importance Level* for each consecutive ASCII '!' byte.

#### Division Operation

*Division Operation* by default performs a mathematical division of the current object and *B-Sequence Operand*. Operation may be overwritten in non-root context.

#### Multiply Operation

*Multiply Operation* by default performs a mathematical multiplication of the current object and *B-Sequence Operand*. Operation may be overwritten in non-root context.

#### Plus Operation

*Plus Operation* by default performs a mathematical addition of the current object and *B-Sequence Operand*. Operation may be overwritten in non-root context.

#### Subtraction Operation

*Subtraction Operation* by default performs a mathematical subtraction of the current object and *B-Sequence Operand*. Operation may be overwritten in non-root context.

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

### c. Expression Evaluations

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

### d. Interrupt Operations
Interrupt procedures may be initiated using the ESC command. Due to the nature of real-time systems, interrupt procedures must not take any parameters. To regain control a Script system, implementations must be able to stream a series of ESC bytes to the target system.

#### Single Byte Interrupt Operations

| ASCII | Formal Name         | Description |
|:-----:|:-------------------:|:-----------:|
|  EOT  | End of transmission | Single byte closes the current Terminal.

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

## a. Message delivery retry

Message delivery retry is performed using a special Book that  

### b. Message Receipt 

### c. Message Ordering

Message ordering is performed using a Library and function calls.

### d. Observed Operations

Some Operations may be observed by a list of Observers. When an Operation is Observed, any time any of the operation is called, the Observer will report it's changed to the broker. 

### e. Handling Errors

Errors must be handled before calling automated Operations.

# 3. ASCII Packet Switching Network

The **Automata Standard Code for Information Interchange Packet Switching Network** (**ASCII PSN**) is an Open Source set of hardware, firmware, and software for running the Intergalactic Council of Natural and Artificial Neural Networks (ICAN3) and the Intergalactic Internet.

## i. Hardware and Firmware
All hardware and firmware sources are available for free licensed under *Apache 2.0 License and Compatible Licenses*. All code can be found at [github.com/kabuki-project](github.com/kabuki-project).3-Way Handshake Example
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

## ii. Routing Bytes vs Operations


## iii. Packet Format

## iv. Distributed Name System

# 5. Security
Script is a mid-level protocol that runs on most communication protocols, and security is handled differently for different protocols.

## i. DTLS/SSL
@todo Write me!

## ii. Authentication
@todo Write me!

### a. Automatons by Automatons
@todo Write me!

### b. Automata by Automatons
@todo Write me!

### c. Automatons by Automata
@todo Write me!

### d. Automata by Automata
@todo Write me!

## iii. Detecting Abnormal Behaviors

Abnormal behavior can be recognized by checking the Integrity of ESC

### a. Integrity of Escape Sequences

ESC must be checked for integrity before calling the operation if using an insecure transmission line.

### b. Detecting Compromise of Automata and Automatons

Compromised daemons and agents can be detected by monitoring. 

* Invalid Operations.
* Timing out during Operations. 
* Not closing ESC. 
* Losing low-level connection link. 
* Malformed UTF-8 strings. 

It is out of the scope of Script to detect variables that are out of range for parameter inputs in Operations.

### c. Detecting Compromise of Automata and Automata

## iv. Reporting Abnormal Behaviour

### a. Reporting Compromised Automatons

Automatons cannot handle Automata errors and must report them directly to another Automaton.

### b. Reporting Compromised Automata

Compromised Automata shall be reported to the Intergalactic Council of Artifical and Natural Neural Nets (ICAN3) for immediate removal from the Intergalactic Internet Service Providers (IISP) distributed hash table.

## iv. Portals
 
A portal is a connection that connects two rooms. The following is a short list of some of the protocols used in this spec. This is a living document that will be standardized many times thus do not expect this to be the only Portals; as that would be silly.

### i. Room-to-Room Connections 

Room-to-Room (R2R) Connections are connections from one Chinese Room to another without any network in between. SPI and UART are primary examples. In these cases, synchronization is different, and often dependent on the specific UART hardware. Due to Script's ESC, Script can be streamed serially without the need for any special hardware to start the sequence or control traffic. Often is the case with devices with non-ideal electronic components, the connection will sometimes cut out, and junk data will get streamed to the target. In this situation, streaming a stream of NIL commands will. Sometimes a target will be expecting much more data streamed to it, so to snap the device out of it, an interrupt method is required. There is a different interrupt protocol for each communication protocol. 

### ii. UART

UART ports operate like a **Abstract Serial Port** with an *Imperfect Transmission Line*. For UART transmission lines Script uses the same interrupt system as the DMX512 Protocol, the difference being rather than 512 bytes an ESC is sent.

### iii. SPI

#### a. SPI Interrupt

A Chip Select pin is used to interrupt SPI devices. 

### iv. I2C

Devices connected to I2C, Serial, and SPI do not require additional security measures. These are hard-wired devices so they are assumed to be a slave-master relationship. 

#### a. SPI Interrupt

@todo Write me! 

### iv. CAN
Devices connected to I2C, Serial, and SPI do not require additional security measures. These are hard-wired devices so they are assumed to be a slave-master relationship. 

#### a. CAN Interrupt

@todo Write me! 

### iv. Bluetooth
Bluetooth connections operate similarly to **UART Portals**. 

#### a. CAN Interrupt

@todo Write me! 

### iv. UDP
User Datagram Protocol is designed to run over less than ideal network conditions and may have dropped packets. UDP packets have packet size limitations of up to 64KB. UDP does not have an interrupt feature because each packet is considered a **Monoid Packet**.

### v. Interprocess

Inter-process communication is assumed to be a secure connection without data loss, but this behavior is not guaranteed. 

## v. Security Profiles
@todo Write me.

## vi. Slave Profiles
A slave device assumes that there is another Automaton or Automata performing the security role.

## vii. Conformance Targets
Script has two currently supported conformance targets: Automaton and Automata.

### i. Automaton

A target is certified to be a Script Automaton if the requirements for Section one and two are met. Automatons must implement functions 0 through 31.

### ii. Automata
A target is certified as a Script Automata if the requirements of Section One, Two, and Three are meet. Automata must implement functions 32 through 63.


# 6. Universal Addressing and Polar IP Addressing

**Universal Polar IP Addressing**, **Universal IP Addressing**, **UIP Addressing**, or **UIPA** is the Telemetry aspect of Script; it is a method of Addressing physical and Internet Protocol Addressing that works identically on every planet and can be used to route internet signals around the universe. Before we talk about a UP Addressing it helps to see a map of the internet wires on Earth. Here is Earth's Internet Superhighway in the year 2017 center about 0 degrees longitude.

![Earth's Internet Superhighway in the year 2017](http://img.labnol.org/di/undersea_cable_map.png)

The method uses a minimum of a 5 to 40 byte IP Address that conveys latitude, longitude, and height above or below sea level in the minimum unit of one-degree longitude and latitude. Exact precision is possible using varints and the **Least Significant Longitudinal Unit**, a standard metric unit used to represent the height above or below sea-level in terms of one-degree longitude at the equator.

## i.  Longitude and Latitude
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

### a Haversine Formula

Haversine Formula's is used to calculate 3D arc lengths using polar coordinates with a known radius.

* Let power be a function that takes two real number parameters (a, b), and returns *a to the power of b*.
* Let L = degrees_longitude = L_2- L_1
* Let l = degrees_latitude = l_2 - l_1
* Let a = power (power ((sin (l / 2), 2) + cos (l_1) * cos(l_2) * (sin(L / 2), 2)
* Let c = 2 * atan2 ( sqrt(a), sqrt(1 - a) ) 
* Let d = R * c

## ii. Most Longitudinal bit

A Most Longitudinal bit (MLb) is a metric unit measured in meters per Most Significant bit (M/MSb) and defined by the arc length of one-degree longitude at the equator per MSb. The MLb is used to route signals to orbiting satellites, aircraft, ground, and submarine Script Networks. It is used to compress the addresses height above or below sea level into classes such as orbiting spacecraft, ground networks, and submarines.

## ii. Universal Address Format

The Universal Address Format (UAF) consists of a 5 integer values for **Longitude, latitude, Height, Radius, and Angle** (**LlHRA**) above or below sea level. The *UAF* uses a data compression technique called *MSb Variant Encoding* to create a **Varint**, which uses the *Most Significant bit* to signal whether to load another octet consisting of 7 more MSb plus one stop bit in the MSb. Varints are used to give exact precision with up to address length cap, and can also be used for transmitting ultra-precise laser signals and receiving sub-centimeter level accurate GPS coordinates.

Polar coordinates are used in 2D polar subnets in order to sort systems based on fastest to slowest connections in a *Star Configuration*. The closest you are to the center of the circles, the faster the internet runs by the natures of light speed electrical signal propagation. Varints allow for up to 64-bits for *LlHRA*.

### a. Universal Address Format Packet

|  b39  | b38-b32 |  b31  | b30-b24 |  b23  | b22-b12  |  b14  |  b13-b5   |  b_4  | b_3-b_0 |
|:-----:|:-------:|:-----:|:-------:|:-----:|:--------:|:-----:|:---------:|:-----:|:-------:|
|   0   | Radians |   0   |  Radius |   0   | Latitude |   0   | Longitude |   0   | Height  |
|       |   (-)   |       |   (+)   |       |   (-)    |       |   (-)     |       |   (-)   |
|       |    A    |       |    R    |       |    l     |       |    L      |       |    H    |
|       | Varint  |       |  Varint |       |  Varint  |       |  Varint   |       | Varint  |
| 1 bit | 7 bits  | 1 bit |  7 bits | 1 bit |  9 bits  | 1 bit |  8 bits   | 1 bit | 4 bits  |

* Key: (+) means unsigned and (-) means signed.

### b. Address Ranges

All address ranges with (longitude greater than +180 or less than -180) and (latitude greater than +90 or less than -90) are reserved for authoritative endpoints. All address ranges with hight equal to -32 and height_varint_bit belong to *off-planet addresses*. Most *off-planet address* require very precise coordinates, so each *Interstellar Internet Route* shall have a minimum number of varint bytes required of each type.

## iii. Off-planet Signals

All off-planet signs are routed using the UAF Height Value of all logic level 1(s). For a 5-byte packet, this is a value of -16. When this Height is detected, the signal gets routed to one of 64800 possible directions based on 360 degrees longitude times 180 latitude. Currently, no starships exist for this task but they are being designed by the Kabuki Starship team; the open-source organization behind Script.

# 7. ASCII Distributed Nomination System

The **ASCII Distributed Nomination Systems** (**ASCII DNS**) is a technology for the fair promotion of unique key domains to the **Planetary Namespace** (i.e. ".com websites"). It's designed to make .com a thing of the past. In ASCII DNS, keys without and .tags are Planetary in scopes, meaning they go to the DNS Authorities for that planet.

## i. ASCII Internet Guilds

The ASCII  Internet Guilds (IG or IGs) are close or loosely associated groups of people who provide the internet. It is designed to be an equalizing flexible structure that does not discriminate against people based on income. The ASCII IG System is built around the concept of a *registered entity*, which could be a human, business, organization, government, alien, AI, etc; it is an entity that is legally able to sign a legally binding contract under a Government. Every registered entity is a **ASCII Guild Member** that operates under the **me DNS Service**.

### a. Government

A tree structure of one or more levels of hierarchies of *ICAN3 Recognized Governments* that provide the **gov DNS Service**. A *registered gov entity* must be a member of one or more Guilds and may not be a member of an Organization. The top-level DNS is "ican3.gov". ICAN3 more like a free open-source engineering consultant board for *Guild Members* than an elected government. ICAN3 has no political power other than as a technology infrastructure advisor and provider role.

### b. School

An accredited school that provides the **edu DNS Service**. A *registered edu entity* must be a member of a *Guild*.

### c. Organization

A tree hierarchy of one or more levels of hierarchies of Organizations of **registered entities** that provide DNS and uses the **org DNS Service**. Every Organization is required to be a member of a Government but entities of *Governments* may not be members of *Organizations*. *Organizations* that exist without *Governments* are by definition a *Government*. An IISP is an example of an organization.

## ii. Geographic Coordinate Grid Guild
There is one **Geographic Coordinate Grid (GCG) Guild** per one-degree longitude and latitude. There is a maximum of 2,008,800 (= (360 longitudes * 180 latitudes) * 32 heights) GCG Guilds on every planet, most of which are **uninhabited** meaning there is no internet there.

### a. GCG Guild Example

There is an imaginary single boat running the only Script network an Ocean on some planet. This boat automatically becomes the *Local GCG Guild* and *Local DNS Authority* with UP IP address 0.0.0.0.1. An assault craft comes with the slower internet than the boats. This assault craft then becomes 0.0.0.0.0.2 A starship shows up with a **Intergalactic Internet Hub** (**IIH**) that is much faster. This starship then becomes 0.0.0.0.0.1, the boat becomes 0.0.0.0.0.3, and the assault craft becomes 0.0.0.0.3. A second boat then comes with a Script Network that is the same speed as the boats. This boat then becomes 0.0.0.0.0.3 the assault craft becomes 0.0.0.0.4. A second starship shows up with an IIH. This ship then becomes 0.0.0.0..2, shifting all of the addresses above them up one. This process continues with each network self-optimizing in priority of fastest connections.

In order to keep track of the change in IP Addresses, each Script Network must keep a **UPI Address Forwarding Table**. This is a table used for forwarding packets to the correct destination when there is peer churn and nodes come in and out of the system. *Guild Keys* are then used to ensure the identity of the correct recipient.

## iv. ICAN3 DNS Authority Hierarchy

The *Intergalactic Council of Artifical and Natural Neural Nets (ICAN3) DNS Authority* operates under the key **ican3.gov**. ICAN3 is a massively parallel AI supercomputer Chinese Room and Group Automata distributed around the universe. ICAN3 uses Artificial Intelligence and Machine Learning (AIML) to optimize the internet and provide free and democratized AIML to the world through *Intergalactic Internet Service Providers (IISP)*. *IISPs* provide supercomputer time for the **ICAN3 Authorities**. Each *IISP* and it's subscribers are a member of an *Internet Guild* as well as the *ICAN3 Governance*, which is in turn governed by the local government in that *GCG Guild*. If multiple governments have land claims in that grid, all governments will be part of that *GCG Guild*.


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

## v. Registering an Internet Guild

Registering an *Internet Guild* requires a server computer with fixed *UP IP Address*. This server is responsible for resolving DNS Queries for the *guild*.

## vi. Key Promotion

Keys are promoted through the *Internet Guilds*. Each registered entity gets a free web page that is used by free open-source ad-free social networking software. There can only be a single unique key per *ASCII Guild* and *Guild Member*. Keys are promoted to the *Planetary Namespace* on a *Most Unique Hits Basis*. Hitcounts are tracked through the *Local ICAN3 Authority*.

## vii. DNS Caching

The **Local DNS Authority** (**LDNSA**) is located at address 0.0.0.0.1. In Chinese Rooms expressions are indexed with printable Unicode characters and 0 is a no-op command. 0.0.0.0.1 gets turned into 4 no-ops and a single ASCII SOH Operation that pushes the Library onto the *Expression Stack*. If the key doesn't exist in the Local Cache, the DNS Query is passed on to a *Superior DNS Authority*, if the key does not exist in its cache it will be passed on to the next highest up authority until it is either resolved or returns a **Key Not Found Error**. All Automata have a cache and *Script Automata* shall regularly check with *Superior DNS Authorities* to update and remove keys.

DNS Caching is built into the Script Protocol using Libraries and Books in the Chinese Room, which are like Python dictionaries that can contain nested Books. Script defines for 64-bit, 32-bit, and 16-bit Book sizes to optimize cache performance and query performance. Libraries are a special data structure that allows data to be hot-swapped to cache-aligned pages. The Chinese Room runs on any computer using the Group Automata Theorem and Kabuki Toolkit. The inner workings of the DNS cache are beyond the scope of this document and will be detailed in further Script Manuals.
