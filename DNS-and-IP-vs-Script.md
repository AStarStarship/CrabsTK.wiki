# 1. Overview
This is article two of the Script Manuals and covers the major differences between DNS and IP and Searle's Chinese Room, Interprocess, and Telemetry Protocol. Script is designed to work over any protocol because the Chinese Room is an abstract machine that can run all Automata by the nature of the *Group Automata Theorem*. This gives the Chinese Room vastly superior networking performance than TCP, DNS, and IPv6.

## i. Author
* [Cale McCollough](https://calemccollough.github.io) <[cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com)>

# 2. Universal Addressing and Polar IP Addressing

**Universal Polar IP Addressing**, **Universal IP Addressing**, **UIP Addressing**, or **UIPA** is a method of Addressing physical and Internet Protocol Addressing that works identically on every planet and can be used to route internet signals around the universe. Before we talk about a UP Addressing it helps to see a map of the internet wires on Earth. Here is Earth's Internet Superhighway in the year 2017.

![Earth's Internet Superhighway in the year 2017](http://img.labnol.org/di/undersea_cable_map.png)

The method uses a minimum of a 5-byte IP Address with an infinite number of 14-bit **Recursive Polar Subnetworks** to transmit latitude, longitude, and height above or below sea level in the minimum unit of one-degree longitude and latitude. Exact precision is possible using varints and the **Least Significant Longitudinal Unit**, a standard metric unit used to represent the height above or below sea-level in terms of one-degree longitude at the equator.

## i.  Latitude and Longitude
Latitude and longitude are useful to know in an IP Address because it helps the system route signals to the fastest possible routes through the network.

```
|        /----> 90            |            /----> 90
|       /      _  _           |           /      _  _
|      /    =        =        |          /    =        =
|     /   =            =      |         /   =            = 
|  0 |  =     North     =     |      0 |  = _____________ = 
|    |  =     Pole      =     |        |  =    Equator    =
|     \   =            =      |         \   =            = 
|      \    =        =        |          \    =        = 
|       \     ~  ~            |           \     ~  ~
|        ---> -90             |            ---> -90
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

The Universal Address Format (UAF) consists of a signed variable length integer values for latitude, longitude, height above or below sea level, and 14-bit polar coordinate recursive subnets. The *UAF* uses a data compression technique called *MSb Variant Encoding* to create a **Varint**, which uses the *Most Significant bit* to signal whether to load another 7-bit Octet with Most Significant Sextet (meaning 7-bits with one flag MSb). Varints are used to give exact precision without any address width cap, and can also be used for ultra-precise GPS coordinates.

Polar coordinates are used to subnets in order to sort systems based on fastest to slowest connections. The closest you are to the center of the circles, the faster the internet runs by the natures of light speed electrical signal propagation.

### a. Universal Address Format Packet

|  b39  | b38-b32 |  b31  | b30-b24 |  b23  | b22-b12  |  b14  |  b13-b5   |  b_4  | b_3-b_0 |
|:-----:|:-------:|:-----:|:-------:|:-----:|:--------:|:-----:|:---------:|:-----:|:-------:|
|   0   | Radians |   0   |  Radius |   0   | Latitude |   0   | Longitude |   0   | Height  |
|       |   (+)   |       |   (-)   |       |  Signed  |       |  Signed   |       | Signed  |
|       | Varint  |       |  Varint |       |  Varint  |       |  Varint   |       | Varint  |
| 1 bit | 7 bits  | 1 bit |  7 bits | 1 bit |  9 bits  | 1 bit |  8 bits   | 1 bit | 4 bits  |

### b. Address Ranges

All address ranges with longitude or latitude greater than +90 or less than -90 are reserved for authoritative endpoints. All address ranges with hight equal to -128 belong to *off-planet addresses*.

## iii. Off-planet Signals

All off-planet signs are routed using the UAF Height Value of all logic level 1(s). For a 5-byte packet, this is a value of -16. When this Height is detected, the signal gets routed to one of 64800 possible directions based on 360 degrees longitude times 180 latitude. Currently, no starships exist for this task but they are being designed by the Kabuki Starship team; the open-source organization behind Script.

# 3. ASCII Distributed Nomination System

The Automata Standard Code for Distributed Nomination Systems (ASCII DNS) is a code for the fair promotion of unique key domains to the **Planetary Namespace**. It's designed to make .com a thing of the past. In ASCII DNS, keys without and .tags are Planetary in scopes, meaning they go to the DNS Authorities for that planet.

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

There is an imaginary single boat running the only Script network and the Ocean. This boat automatically becomes the *Local GCG Guild* and is the default fastest routing node in the at *UP Address Guild* and provides internet for that Parabolic Grid. This guild is given the IP address 0.0.0, which is the address of the *Local DNS Authority*.

## iv. Local DNS Authority
The **Local DNS Authority** (**LDA**) is the central *ICAN3 Highest-Level DNS Service* located at address 0.0.0.0.0. In Script all Expressions must be printable Unicode characters and this gets turned into 5 no-ops. Each time a DNS query is made it goes to the *LDA*. If it cannot resolve the query, the message is then passed to the Superior DNS Authority.

## v. Superior and ICAN3 DNS Authorities
The **Superior DNS Authority** (**SDNSA**) is a DNS Server with higher authority than a local DNS authority; unless it is the only DNS Server in which case it is the *Local ICAN3 DNS Authority*.

```     
                    _________
                    | ICAN3 |
                    |_______|
           _____________|____________
          |                         |
      _________                 _________   
      | SDNSA |                 | SDNSA |
      |   L1  |                 |   L1  |
      |_______|                 |_______|
    ______|_______           ______|_______
   |              |         |              |
_________   _________   _________   _________
| LDNSA |   | LDNSA |   | LDNSA |   | LDNSA |
|   L2  |   |   L2  |   |   L2  |   |   L2  |
|_______|   |_______|   |_______|   |_______|
    |           |           |           |
   ...         ...         ...         ...
```

## vi. ICAN3 DNS

*Intergalactic Council of Artifical and Natural Neural Nets DNS System* operates under the key **ican3.gov**. ICAN3 is a massively parallel AI supercomputer distributed around the universe. ICAN3 uses Artificial Intelligence and Machine Learning (AIML) to optimize the internet and provide free and democratized AIML to the world through *Intergalactic Internet Service Providers (IISP)* that provide supercomputer time for the *Local ICAN3 Authorities*. Each IISP and it's subscribers are a member of an ASCII IG as well as the ICAN3 Governance, which is in turn governed by the local government in that *UP Grid Guild*. If multiple governments have land claims in that grid, all governments will be part of that *GDG Guild*.

## vii. Registering an ASCII IG

Registering an *ASCII IG* requires a server computer with fixed *UP IP Address*. This server is responsible for resolving DNS Queries for the *guild*.

## viii. Key Promotion

Keys are promoted through the *ASCII IGs*. Each registered entity gets a free web page that is used by free open-source ad-free social networking software. There can only be a single unique key per *ASCII IG Member*. In order to register an Organization, you must submit a business license or nonprofit license. In order to join an *ASCII IG*, it must exist or you must create it.

## vi. DNS Caching

DNS Caching is built into the Script Protocol using Libraries. Libraries are a special data structure that allows data to be hot-swapped to cache-aligned pages. It runs on any computer using the Chinese Room Group Automata and Kabuki Toolkit. The inner workings of the DNS cache are beyond the scope of this document.

# 4. Conclusion

This document lays out the basis for The Universal Polar IP Addressing System and ASCII DNS. The benefits of the system are that it is very easy to route internet signals anywhere in the universe. The system includes MSb Variant Encoding for lossless lossy data compression that allows for the exact precision of both GPS addresses and virtually infinite 14-bit MSb Variant Encoded Subnetworks. The code is ultra-high performance and free for commercial purposes under the open-source Apache License at Kabuki Toolkit at [https://github.com/kabuki-starship/kabuki-toolkit](https://github.com/kabuki-starship/kabuki-toolkit).

