# 1. Overview

The Intergalactic Council of Natural and Neural Nets Domain Nomination System (ICAN3 DNS) Specification is split into four sections that define this *Overview* and the *ICAN3 Domain Domination System* (ICAN3 DNS). The Intention of ICAN3 DNS is to democratize the .com domain, making it the common domain where common domains are the most commonly visited Internet Guild sites from individual users.

Please note that this RFC is not an ISO Specification but is a living document; your comments and criticism are welcome. If you would like to contribute to this RFC, please email [Cale McCollough](https://calemccollough.github.io) at [cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com).

### 1.1. Content Table

1.  [Overview](#1-overview)
    1.  [Content Table](#11-content-table)
    2.  [Author](#12-overview)
    3.  [License](#13-license)
    4.  [Terminology](#14-terminology)
2.  [ICAN3 Domain Nomination System](#2-ican3-domain-nomination-system)
    1. [Internet Guilds](#21-ascii-internet-guilds)
    2. [Geographic Coordinate Grid Guild](#22-geographic-coordinate-guild)
    3. [ICAN3 DNS Authority Hierarchy](#23-ican3-dns-authority-hierachy)
    4. [Registering an Internet Guild](#24-registering-an-internet-guild)
    5. [Key Promotion](#25-key-promotion)
    6. [DNS Caching](#26-dns-caching)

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

# 2. ICAN3 Distributed Nomination System

The **ICAN3 Distributed Nomination Systems** (**ASCII DNS**) is a technology for the fair promotion of unique key domains to the **Planetary Namespace** (i.e. ".com websites"). It's designed to make .com a thing of the past. In ICAN3 DNS, keys without and .tags are Planetary in scopes, meaning they go to the DNS Authorities for that planet.

## 2.1 Internet Guilds

Internet Guilds (IG or IGs) are closely or loosely associated groups of people who provide the internet and form the **Internet Guild System** (**IG System**). It's designed to be an equalizing flexible structure that doesn't discriminate against people based on income or lack of preemptive domain registration ability. The IG System is built around the concept of a *registered entity*, which could be a human, business, organization, government, alien, AI, etc; it is an entity that is legally able to sign a legally binding contract under a Government. Every registered entity is a **ASCII Guild Member** that operates under the **me DNS Service**.

### 2.1.a Government

A tree structure of one or more levels of hierarchies of *ICAN3 Recognized Governments* that provide the **gov DNS Service**. A *registered gov entity* must be a member of one or more Guilds and may not be a member of an Organization. The top-level DNS is "ican3.gov". ICAN3 more like a free open-source engineering consultant board for *Guild Members* than an elected government. ICAN3 has no political power other than as a technology infrastructure advisor and provider role.

### 2.1.b School

An accredited school that provides the **edu DNS Service**. A *registered edu entity* must be a member of a *Guild*.

### 2.1.c Organization

A tree hierarchy of one or more levels of hierarchies of Organizations of **registered entities** that provide DNS and uses the **org DNS Service**. Every Organization is required to be a member of a Government but entities of *Governments* may not be members of *Organizations*. *Organizations* that exist without *Governments* are by definition a *Government*. An IISP is an example of an organization.

## 2.2 Geographic Coordinate Grid Guild
There is one **Geographic Coordinate Grid (GCG) Guild** per one-degree longitude and latitude. There is a maximum of 2,008,800 (= (360 longitudes * 180 latitudes) * 32 heights) GCG Guilds on every planet, most of which are **uninhabited** meaning there is no internet there.

### 2.2.a GCG Guild Example

There is an imaginary single boat running the only Script network an Ocean on some planet. This boat automatically becomes the *Local GCG Guild* and *Local DNS Authority* with UP IP address 0.0.0.0.1. An assault craft comes with the slower internet than the boats. This assault craft then becomes 0.0.0.0.0.2 A starship shows up with a **Intergalactic Internet Hub** (**IIH**) that is much faster. This starship then becomes 0.0.0.0.0.1, the boat becomes 0.0.0.0.0.3, and the assault craft becomes 0.0.0.0.3. A second boat then comes with a Script Network that is the same speed as the boats. This boat then becomes 0.0.0.0.0.3 the assault craft becomes 0.0.0.0.4. A second starship shows up with an IIH. This ship then becomes 0.0.0.0..2, shifting all of the addresses above them up one. This process continues with each network self-optimizing in priority of fastest connections.

In order to keep track of the change in IP Addresses, each Script Network must keep a **UPI Address Forwarding Table**. This is a table used for forwarding packets to the correct destination when there is peer churn and nodes come in and out of the system. *Guild Keys* are then used to ensure the identity of the correct recipient.

## 2.3 ICAN3 DNS Authority Hierarchy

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

## 2.4 Registering an Internet Guild

Registering a *Internet Guild* requires a server computer with fixed *UP IP Address*. This server is responsible for resolving DNS Queries for the *guild*.

## 2.5 Key Promotion

Keys are promoted through the *Internet Guilds*. Each registered entity gets a free web page that is used by free open-source ad-free social networking software. There can only be a single unique key per *ASCII Guild* and *Guild Member*. Keys are promoted to the *Planetary Namespace* on a *Most Unique Hits Basis*. Hitcounts are tracked through the *Local ICAN3 Authority*.

## 2.6 DNS Caching

The **Local DNS Authority** (**LDNSA**) is located at address 0.0.0.0.1. In Chinese Rooms expressions are indexed with printable Unicode characters and 0 is a no-op command. 0.0.0.0.1 gets turned into 4 no-ops and a single ASCII SOH Operation that pushes the Library onto the *Expression Stack*. If the key doesn't exist in the Local Cache, the DNS Query is passed on to a *Superior DNS Authority*, if the key does not exist in its cache it will be passed on to the next highest up authority until it is either resolved or returns a **Key Not Found Error**. All Automata have a cache and *Script Automata* shall regularly check with *Superior DNS Authorities* to update and remove keys.

DNS Caching is built into the Script Protocol using Libraries and Books in the Chinese Room, which are like Python dictionaries that can contain nested Books. Script defines for 64-bit, 32-bit, and 16-bit Book sizes to optimize cache performance and query performance. Libraries are a special data structure that allows data to be hot-swapped to cache-aligned pages. The Chinese Room runs on any computer using the Group Automata Theorem and Kabuki Toolkit. The inner workings of the DNS cache are beyond the scope of this document and will be detailed in further Script Manuals.
