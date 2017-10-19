# Overview
This paper is a comparison of the Transmission Control Protocol to Searle’s Chinese Room, Interprocess, and Telemetry Protocol (Script). This is split into three sections describing the Design Philosophy, End-to-End Design, and Governance.
Script was invented in the Summer of 2015 to create consumer electronics with. The author (me) was fascinated by how the Chinese Room works and had to figure out if the room could be functionally artificially intelligent. It was originally thought the project would just take a few weeks, but as it turns out, it’s not so simple to transfer data across an inherently imperfect transmission line. The project took many pivots using various mimicry and biomimicry techniques, and finally settling on the name Searle’s Chinese Room, Interprocess, and Telemetry Protocol, named after MQTT; only with real mathematics based telemetry.

## Author
* [Cale McCollough](https://calemccollough.github.io) <[cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com)>

## Overview
This paper is a comparison of the Transmission Control Protocol to Searle’s Chinese Room, Interprocess, and Telemetry Protocol (Script). This is split into three sections describing the Design Philosophy, End-to-End Design, and Governance.
Script was invented in the Summer of 2015 to create consumer electronics with. The author (me) was fascinated by how the Chinese Room works and had to figure out if the room could be functionally artificially intelligent. It was originally thought the project would just take a few weeks, but as it turns out, it’s not so simple to transfer data across an inherently imperfect transmission line. The project took many pivots using various mimicry and biomimicry techniques, and finally settling on the name Searle’s Chinese Room, Interprocess, and Telemetry Protocol, named after MQTT; only with real mathematics based telemetry.

## i. Table of Content
0. Overview
   i. Table of Content
1. Chinese Room Group Automata Theorem
2. Design Philosophy
3. End-to-End Design
   i. Script Packet Format
   ii. 3-Way Handshake Example
4. Governance
5. Conclusion

# 1. Chinese Room Group Automata Theorem
Group Automata, all formal intelligence, and all formal languages can be recursively defined as follows:

* Let an **automata** be composed of **automatons**.
* Let a **Chinese Room** be an *Abstract Stack Machine (ASM)* able to reset to the **initial state** and run **automata** with **Script Operations** indexed by a single *Unicode character*.
* Let **A** be a set of states in a state machine that composes a **Chinese Room**.
* Let **B** be a set of abstract parameters in the form of a byte stream of **Script Data Types**.
* Let * be an abstract binary operation on sets **A** and **B**.
* Let **on** be a set of states where a **Chinese Room** is accepting **words**.
* While in the **on** state, **A** = **A** * **B**.
* Syntax changes semantics, thus **A** has no *commutative property*.
* **A** has an *inverse*, **A^(-1)**, in the form of a **Reset Operation**, thus (**A** * **B**)(**A^(-1)**) = **A**.
* All *ASMs* have *total function*.
* **Conclusion**: **A** has *totality*, *associative*, *identity*, *inverse* *properties* but no *commutative* *property*, thus **A** is **group** in structure concluding that the **Chinese Room** is a **group automata**, or **Many Robots**:
    * *Group Automata*
        * **组自动机**
        * *Zǔ zìdòng jī*
    * *Many Robots*
        * **许多机器人**
        * *Xǔduō jīqìrén*

# 2. Design Philosophy
One common design philosophy of TCP and Script is they are designed to make use of existing networks, however, the two philosophies are very different. The design philosophy of Script is as follows:

1. Ensure safety of operator with fast priority interrupts.
2. Reliability.
3. Minimize cost of engineering, manufacturing, and maintenance.
4. Maximize data throughput.
5. Minimize CPU/Memory overhead.
6. Facilitate all serial communication methods.
7. Facilitate natural language processing.
8. Facilitate all data types.
9. Expose public resources, and hide and protect private resources.
10. Facilitate human-readable keyboard-friendly interface hacking.
11. Facilitate interoperability with all software.
12. Facilitate the Monad and Monoids.
13. Facilitate data and search caching and cache page optimization.
14. Facilitate the creation humanoid androids.
15. Facilitate internet aboard Spaceship Earth.
16. Make systems accountable to their AI overlords.

Script was invented for extracting DNA with high-powered electromagnets that could kill the operator; a clumsy doctor. The only way to ensure operator safety is to prove ultra-fast software definable interrupts. Reliability is intrinsic to this, but preventing death is more important than reliability. Given the first product was for the low-profit piece of lab equipment, minimizing costs was the other primary objective. In order to minimize costs, the RAM, ROM, and CPU resources had to minimize, bandwidth maximized, and it was a necessity to be able to use any IO port available to chose the cheapest hardware option. Given that it is the Chinese Room, it has to intrinsically support natural language processing, as well as supporting all data types.

Given that the project took so many man-hours, the only way to justify the labor was to save money on server bills; that and the author is from Eugene Oregon and actually, cares about not breathing polluted air. Artificial intelligence became a natural design philosophy at every pivot, and it makes a suiting home for the technology.

# 3. End-to-End Design
Occam's Razor: a switch doesn’t need to be smart, it just has to contain the minimum amount of logic to perform the functional task. The End-to-End argument starts with the right assumption but ends on the wrong conclusion. A TCP does not need to be dumb, it can be artificially intelligent and still fit in the same memory and power footprint. The protocol just needs to implement the Group Automata Theory where the TCP is mathematically defined and every datagram is an abstract algebra A*B operation on a set of finite states A with arguments B and where * is an abstract procedure call on a single or distributed system.

In order to minimize the protocol overhead, there are two options, Occam's Razor or integrating some common sense data compression, mainly MSB Variant Encoding or Varints. MSB Variant Encoding is a technique where the MSB of each byte is used to signal there is another byte in the 0-n bit word; typically an asserted bit.
A router is composed of a multiplexed (MUX) tree of transistors and fiber optic buffers that route one source to a destination using some control signals. There is absolutely no need for the MUX to have a microprocessor in it, as microprocessors are composed of MUX(s) so the cart is before the horse; with exception of FPGAs in Data Centers to hot swapping data for power purposes; of which the Chinese Rooms are an ideal solution.
Script’s end-to-end system is similar to TCP, only that routing addresses are different than function call addresses. Script supports natural language processing, so it only uses printable ASCII or Unicode characters 31 and above for function indexes. This rule does not apply to rounding. Routing bytes in Script may use indexes 0 – 31.


## i. Script Packet Format
[Packet Size Varint][IP Address][Stack Address][Data][Source Stack Address][Hash][Source Address][Source Hash]

Scripts packets are limited to 64KB or less and use a varints to store the length of the packet as well as a 16-bit prime multiple hash knows as the Script Hash Function. The Source and Destination addresses are both the same length as they are a routing address tacked on each router the packet flows through, each stage hashing the current char byte by byte.

## ii. 3-Way Handshake Example
1. Let **host_a** and **host_b** be *Chinese Rooms* connected through a serial connection or package switched network.
2. Let **host_a** and **host_b** exchange packets of size 1 byte and ** be a 16-bit prime multiple hash of the packets with single bytes.
3. Let └¿�☺ be the IPv4 address 192.168.0.1 of **host_a** and ☻�¿└ be the address from **host_b** to host_a**.
4. Let └¿�☻  be the IPv4 address 192.168.0.1 of **host_b** and ☺�¿└ be the address from **host_a** to **host_b**.
5. Let **A**, **B**, and **C** be a generic 3-way handshake on a generic application in some generic upper-level communication protocol over Script.
5. **host_a** initiates a connection handshake by sending the sequence of bytes:
```   
☺└¿�☻A**
```
6. **Script Router** automatically adds the inverse router return address, each stage executing the Script Hash Function to create the final byte sequence:
```   
☺└¿�☻A**☺�¿└**
```
7. **host_b** response from the handshake with the sequence of bytes:
```   
☺└¿�☺B☻�¿└**
```
8. **Script Router** adds return address and hash:
```   
☺└¿�☺B**☻�¿└**
```
9. **host_a responds with the connection response with the sequence of bytes:
```
☺└¿�☻C**
```
10. **Script Router** adds return address and hash:
```   
☺└¿�☺B**☻�¿└**
```
11. **host_a** and **host_b** are now connected.

As one can see, the IPv4 address, and also IPv6 address, is just a sequence of bytes with 4+ stack pushes or 1-to-8 MUX addresses. The only difference between IPv4, IPv6, and Script routing is that Script has no globally enforced address length cap beyond the packet size, leaving that up to the implementation. Each Endpoint is responsible for ensuring the packet is in the correct format and function arguments in the correct range. It is easy to use Script to bound parameters to ensure they are in valid ranges. All software needed to created endpoints is supplied with the official SDK, Kabuki Toolkit.

# 4. Governance
Script is part of Kabuki Starship, a technology to create Heaven in a supercomputer and colonize the universe with androids. This gives Script a much more demanding Governance policy. Script is governed exclusively by Functional AI and working hardware people rent to vote with their money (with free access for all indigents), eliminating the need for ICANN.

Each Internet Service Provider is responsible for providing some supercomputer time for the Intergalactic Council of Artificial and Natural Neural Nets (ICANNN or ICAN3); pun intended. ICAN3 is responsible for ensuring compliance of Intergalactic Internet Service Providers (IISP or I2SP). All agents are mandated by mathematically perfect AI code to minimize power consumption and latency and maximize bandwidth.

Script by its stack oriented nature is governed by the most recent ISO Numeric Country Codes and Abbreviations, and Unicode character set, which intrinsically federalizes the internet domains upon language character sets. Each I2SP is responsible for routing packets to the correct country through a minimal spanning graph. Each country is responsible for ensuring bad actors are shut down immediately.

# 5. Conclusion
Script shares many similarities with TCP, mainly that it can be used to control a packet switching network and to implement other protocols over; though it does not need any other protocols.  There is potential for Script to gain traction because it works over TCP and most other communication protocols, it will no doubt be popular in China, and it also can replace all communication protocols with massively-parallel Group Automatas running on photonic neural nets with temporally infinite DNA memory.  If you are interested in contributing to Script, please join us as a contributor at [https://github.com/kabuki-starship/kabuki-toolkit](https://github.com/kabuki-starship/kabuki-toolkit). Please feel free to email comments and suggestions to [cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com).
