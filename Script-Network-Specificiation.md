# 1. Overview

The Searle's Chinese Room, Interposes, and Telemetry (**SCRIPT**) Specification is split into seven sections that define this *Overview*, *ASCII Data Types*, *SCRIPT Protocol and Language*, *Chinese Room Abstract Stack Machine* (**CRABS**), *Universal Polar IP Address*, *ASCII DNS*, *ASCII Packet Switching Network*, all collectively referred to as Script. Script is suitable for embedded purposes and is portable to almost any microprocessor and pen and paper automata. Script works over almost any serial communication protocol and encryption method and has its own multi-master physical bus using a series-parallel RS-485 connection over grounded 9-wire Ethernet cable.

The Script Language is a Socket-based Object-oriented Language that is designed to be parsed with one pass using sockets and run on embedded systems. The language facilitates math and controls logic by reading and writing ASCII Data to and from sockets.

Please note that this RFC is not an ISO Specification but is a living document; your comments and criticism are welcome. If you would like to contribute to this RFC, please email [Cale McCollough](https://calemccollough.github.io) at [cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com).

### 1.1. Content Table

1.  [Overview](#1-overview)
    1.  [Content Table](#11-content-table)
    2.  [Author](#12-overview)
    3.  [License](#13-license)
    4.  [Terminology](#14-terminology)
2.  [Universal Polar IP Addressing](#2-universal-polar-ip-addressing)
    1. [Longitude and Latitude](#21-longitude-and-latitude)
    2. [Universal Address Format](#22-universal-address-format)
    3. [Off-planet Signals](#23-off-planet-signals)
3.  [ICAN3 Domain Nomination System](#3-ican3-domain-nomination-system)
    1. [ASCII Internet Guilds](#31-ascii-internet-guilds)
    2. [Geographic Coordinate Grid Guild](#32-geographic-coordinate-guild)
    3. [ICAN3 DNS Authority Hierarchy](#33-ican3-dns-authority-hierachy)
    4. [Registering an Internet Guild](#34-registering-an-internet-guild)
    5. [Key Promotion](#35-key-promotion)
    6. [DNS Caching](#36-dns-caching)
4.  [ASCII Packet Switching Network](#4-ascii-packet-switching-network)
    1. [Hashed Route Address Tacking](#41-hashed-route-address-tracking)
    2. [Congestion Control](#42-congestion-control)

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
|              Natural Number | An integer greater than or equal to zero. |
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

## 2. Universal Addressing and Polar IP Addressing

**Universal Polar IP Addressing**, **Universal IP Addressing**, **UIP Addressing**, or **UIPA** is the Telemetry aspect of Script; it is a method of Addressing physical and Internet Protocol Addressing that works identically on every planet and can be used to route internet signals around the universe. Before we talk about a UP Addressing it helps to see a map of the internet wires on Earth. Here is Earth's Internet Superhighway in the year 2017 center about 0 degrees longitude.

![Earth's Internet Superhighway in the year 2017](http://img.labnol.org/di/undersea_cable_map.png)

The method uses a minimum of a 5 to 40 byte IP Address that conveys latitude, longitude, and height above or below sea level in the minimum unit of one-degree longitude and latitude. Exact precision is possible using varints and the **Least Significant Longitudinal Unit**, a standard metric unit used to represent the height above or below sea-level in terms of one-degree longitude at the equator.

## 6.1  Longitude and Latitude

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

### 2.1.a Haversine Formula

Haversine Formula's is used to calculate 3D arc lengths using polar coordinates with a known radius.

* Let power be a function that takes two real number parameters (a, b), and returns *a to the power of b*.
* Let L = degrees_longitude = L_2- L_1
* Let l = degrees_latitude = l_2 - l_1
* Let a = power (power ((sin (l / 2), 2) + cos (l_1) * cos(l_2) * (sin(L / 2), 2)
* Let c = 2 * atan2 ( sqrt(a), sqrt(1 - a) ) 
* Let d = R * c

## 2.2 Most Longitudinal bit

A Most Longitudinal bit (MLb) is a metric unit measured in meters per Most Significant bit (M/MSb) and defined by the arc length of one-degree longitude at the equator per MSb. The MLb is used to route signals to orbiting satellites, aircraft, ground, and submarine Script Networks. It is used to compress the addresses height above or below sea level into classes such as orbiting spacecraft, ground networks, and submarines.

## 2.3 Universal Address Format

The Universal Address Format (UAF) consists of a 5 integer values for **Longitude, latitude, Height, Radius, and Angle** (**LlHRA**) above or below sea level. The *UAF* uses a data compression technique called *MSb Variant Encoding* to create a **Varint**, which uses the *Most Significant bit* to signal whether to load another octet consisting of 7 more MSb plus one stop bit in the MSb. Varints are used to give exact precision with up to address length cap, and can also be used for transmitting ultra-precise laser signals and receiving sub-centimeter level accurate GPS coordinates.

Polar coordinates are used in 2D polar subnets in order to sort systems based on fastest to slowest connections in a *Star Configuration*. The closest you are to the center of the circles, the faster the internet runs by the natures of light speed electrical signal propagation. Varints allow for up to 64-bits for *LlHRA*.

### 2.3.a Universal Address Format Packet

|  b39  | b38-b32 |  b31  | b30-b24 |  b23  | b22-b12  |  b14  |  b13-b5   |  b_4  | b_3-b_0 |
|:-----:|:-------:|:-----:|:-------:|:-----:|:--------:|:-----:|:---------:|:-----:|:-------:|
|   0   | Radians |   0   |  Radius |   0   | Latitude |   0   | Longitude |   0   | Height  |
|       |   (-)   |       |   (+)   |       |   (-)    |       |   (-)     |       |   (-)   |
|       |    A    |       |    R    |       |    l     |       |    L      |       |    H    |
|       | Varint  |       |  Varint |       |  Varint  |       |  Varint   |       | Varint  |
| 1 bit | 7 bits  | 1 bit |  7 bits | 1 bit |  9 bits  | 1 bit |  8 bits   | 1 bit | 4 bits  |

* Key: (+) means unsigned and (-) means signed.

### 2.3.b Address Ranges

All address ranges with (longitude greater than +180 or less than -180) and (latitude greater than +90 or less than -90) are reserved for authoritative endpoints. All address ranges with hight equal to -32 and height_varint_bit belong to *off-planet addresses*. Most *off-planet address* require very precise coordinates, so each *Interstellar Internet Route* shall have a minimum number of varint bytes required of each type.

## 2.4 Off-planet Signals

All off-planet signs are routed using the UAF Height Value of all logic level 1(s). For a 5-byte packet, this is a value of -16. When this Height is detected, the signal gets routed to one of 64800 possible directions based on 360 degrees longitude times 180 latitude. Currently, no starships exist for this task but they are being designed by the Kabuki Starship team; the open-source organization behind Script.

---

# 3. ASCII Distributed Nomination System

The **ASCII Distributed Nomination Systems** (**ASCII DNS**) is a technology for the fair promotion of unique key domains to the **Planetary Namespace** (i.e. ".com websites"). It's designed to make .com a thing of the past. In ASCII DNS, keys without and .tags are Planetary in scopes, meaning they go to the DNS Authorities for that planet.

## 3.1 ASCII Internet Guilds

The ASCII  Internet Guilds (IG or IGs) are close or loosely associated groups of people who provide the internet. It is designed to be an equalizing flexible structure that does not discriminate against people based on income. The ASCII IG System is built around the concept of a *registered entity*, which could be a human, business, organization, government, alien, AI, etc; it is an entity that is legally able to sign a legally binding contract under a Government. Every registered entity is a **ASCII Guild Member** that operates under the **me DNS Service**.

### 3.1.a Government

A tree structure of one or more levels of hierarchies of *ICAN3 Recognized Governments* that provide the **gov DNS Service**. A *registered gov entity* must be a member of one or more Guilds and may not be a member of an Organization. The top-level DNS is "ican3.gov". ICAN3 more like a free open-source engineering consultant board for *Guild Members* than an elected government. ICAN3 has no political power other than as a technology infrastructure advisor and provider role.

### 3.1.b School

An accredited school that provides the **edu DNS Service**. A *registered edu entity* must be a member of a *Guild*.

### 3.1.c Organization

A tree hierarchy of one or more levels of hierarchies of Organizations of **registered entities** that provide DNS and uses the **org DNS Service**. Every Organization is required to be a member of a Government but entities of *Governments* may not be members of *Organizations*. *Organizations* that exist without *Governments* are by definition a *Government*. An IISP is an example of an organization.

## 3.2 Geographic Coordinate Grid Guild
There is one **Geographic Coordinate Grid (GCG) Guild** per one-degree longitude and latitude. There is a maximum of 2,008,800 (= (360 longitudes * 180 latitudes) * 32 heights) GCG Guilds on every planet, most of which are **uninhabited** meaning there is no internet there.

### 3.2.a GCG Guild Example

There is an imaginary single boat running the only Script network an Ocean on some planet. This boat automatically becomes the *Local GCG Guild* and *Local DNS Authority* with UP IP address 0.0.0.0.1. An assault craft comes with the slower internet than the boats. This assault craft then becomes 0.0.0.0.0.2 A starship shows up with a **Intergalactic Internet Hub** (**IIH**) that is much faster. This starship then becomes 0.0.0.0.0.1, the boat becomes 0.0.0.0.0.3, and the assault craft becomes 0.0.0.0.3. A second boat then comes with a Script Network that is the same speed as the boats. This boat then becomes 0.0.0.0.0.3 the assault craft becomes 0.0.0.0.4. A second starship shows up with an IIH. This ship then becomes 0.0.0.0..2, shifting all of the addresses above them up one. This process continues with each network self-optimizing in priority of fastest connections.

In order to keep track of the change in IP Addresses, each Script Network must keep a **UPI Address Forwarding Table**. This is a table used for forwarding packets to the correct destination when there is peer churn and nodes come in and out of the system. *Guild Keys* are then used to ensure the identity of the correct recipient.

## 3.3 ICAN3 DNS Authority Hierarchy

The *Intergalactic Council of Artificial and Natural Neural Nets (ICAN3) DNS Authority* operates under the key **ican3.gov**. ICAN3 is a massively parallel AI supercomputer Chinese Room and Group Automata distributed around the universe. ICAN3 uses Artificial Intelligence and Machine Learning (AIML) to optimize the internet and provide free and democratized AIML to the world through *Intergalactic Internet Service Providers (IISP)*. *IISPs* provide supercomputer time for the **ICAN3 Authorities**. Each *IISP* and it's subscribers are a member of a *Internet Guild* as well as the *ICAN3 Governance*, which is in turn governed by the local government in that *GCG Guild*. If multiple governments have land claims in that grid, all governments will be part of that *GCG Guild*.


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

## 3.4 Registering an Internet Guild

Registering a *Internet Guild* requires a server computer with fixed *UP IP Address*. This server is responsible for resolving DNS Queries for the *guild*.

## 3.5 Key Promotion

Keys are promoted through the *Internet Guilds*. Each registered entity gets a free web page that is used by free open-source ad-free social networking software. There can only be a single unique key per *ASCII Guild* and *Guild Member*. Keys are promoted to the *Planetary Namespace* on a *Most Unique Hits Basis*. Hitcounts are tracked through the *Local ICAN3 Authority*.

## 3.6 DNS Caching

The **Local DNS Authority** (**LDNSA**) is located at address 0.0.0.0.1. In Chinese Rooms expressions are indexed with printable Unicode characters and 0 is a no-op command. 0.0.0.0.1 gets turned into 4 no-ops and a single ASCII SOH Operation that pushes the Library onto the *Expression Stack*. If the key doesn't exist in the Local Cache, the DNS Query is passed on to a *Superior DNS Authority*, if the key does not exist in its cache it will be passed on to the next highest up authority until it is either resolved or returns a **Key Not Found Error**. All Automata have a cache and *Script Automata* shall regularly check with *Superior DNS Authorities* to update and remove keys.

DNS Caching is built into the Script Protocol using Libraries and Books in the Chinese Room, which are like Python dictionaries that can contain nested Books. Script defines for 64-bit, 32-bit, and 16-bit Book sizes to optimize cache performance and query performance. Libraries are a special data structure that allows data to be hot-swapped to cache-aligned pages. The Chinese Room runs on any computer using the Group Automata Theorem and Kabuki Toolkit. The inner workings of the DNS cache are beyond the scope of this document and will be detailed in further Script Manuals.

# 4. Script Network

The **Script Networks* are composed of only open-source hardware, firmware, and software for running the *ICAN3*. All hardware and firmware are 100% open-source; licensed under *Apache 2.0 License and Compatible Licenses*. Source code can be found at [https://github.com/kabuki-starship](https://github.com/kabuki-starship) and [https://github.com/kabuki-starship/kabuki-toolkit](https://github.com/kabuki-starship/kabuki-toolkit).

## 4.1. Packet Exchange Protocol

All ASCII Packet Switching Networks use Script Escape Sequences (ESC). When a Router is ready to receive an ESC it sends a notification of how many bytes are available in it's window to the endpoint.

### 4.1.a. Example

1.) Let **router** be a Script Router.
2.) Let **host** be a *Script Endpoint*.
3.) The example begins by router opening up a *Window* between the router and host and the router sending a *Varint*.

## 4.2. Hashed Route Addressing

ASCII Routers use **Hashed Route Addressing** that enforce each *ASCII Router* to tack on it's routing address to the end of the packet along with multiplying the *16-bit Prime Multiple Hash*.

### 4.2.a. 3-Way Handshake Example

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

## 4.4. Congestion Control Table

The **Congestion Control Table** (**CCT**) is an array of 2^16 (65536) time slices of 15-bit integers per day offset from midnight. Each value represents the average load of the network from 0 through 32767. This value is then translated directly into the maximum length of a *ASCII Packet*. Endpoints may request a copy of the CCT using the *ENQ Operation*.

Upon opening a *Packet Portal* between a *ASCII Router* and *ASCII Endpoint* the router sends the endpoint the 15-bit maximum packet size. The end-point then readjusts it's *US Book Header Entries* once per time slice.

### 4.4.a. Memory Footprint

* *60 (seconds/minute) × 60 (minutes/hour) × 24 (hours/day)* = ***86400 (seconds/day)***
* *(86400 seconds/day) / 2^16(samples/day* = ***1.318359375 (seconds/sample)***

| One Day's Memory | One Week's Memory | One Year's Memory |
|:----------------:|:-----------------:|:-----------------:|
|      128KB       |        1MB        |      46.976MB     |


