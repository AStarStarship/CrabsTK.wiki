# 1. Overview
This document covers the differences between DNS and IP versus Searle's Chinese Room, Interprocess, and Telemetry Protocol. This is article two of the Script Manuals. The Document is split into four sections: Overview, Universal Polar IP Addressing, ASCII Distributed Nomination System, and Conclusion.

Script is designed to work over any protocol because the Chinese Room is a machine that can run all Abstract Automata by the nature of the *Group Automata Theorem*. This gives the Chinese Room the inherent ability to run any normal computer software and hardware. One cannot have created the Chinese Room without having the perfect networking protocol that all the aliens and interstellar AI use.

## i. Author
* [Cale McCollough](https://calemccollough.github.io) <[cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com)>

# 2. Universal Polar Addressing and IP Addresses

**Universal Polar Addressing** or **Universal Addressing** is a method of Addressing physical and Internet Protocol Addressing that works identically on every planet and can be used to route internet signals around the universe. The method uses MSB Variant Encoding to transmit latitude, longitude, and height above or below sea level to pinpoint any physical location on any planet to an exact location and IP address. Exact precision is possible using 64-bit varints. The **Least Significant Longitudinal Unit** is a standard SI unit used to represent the height above or below sea-level in terms of one-degree longitude of any spherical object.

Before we talk about a UP Addressing it helps to see a map of the internet wires on Earth. Here is Earth's Internet Superhighway in the year 2017.

![Earth Submarine Internet Cables](http://img.labnol.org/di/undersea_cable_map.png)

UP Addressing uses a technique called MSB Variant Encoding, which uses the Most Significant bit (MSb with a lowercase b) of a set of bytes to determine whether to load another set of bytes. For more information on Varints, please see the [Script Protocol RFC](https://github.com/kabuki-starship/kabuki-toolkit/wiki/Script-Protocol-RFC). UP Addressing uses a non-standard length packet to fit everything into 3 bytes.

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

###. Haversine Formula

Haversine Formula's is used to calculate 3D arc lengths using polar coordinates with a known radius.

* Let power be a function that takes two real number parameters (a, b), and returns *a to the power of b*.
* Let L = degrees_longitude = L_2- L_1
* Let l = degrees_latitude = l_2 - l_1
* Let a = power (power ((sin (l / 2), 2) + cos (l_1) * cos(l_2) * (sin(L / 2), 2)
* Let c = 2 * atan2 ( sqrt(a), sqrt(1 - a) ) 
* Let d = R * c

## ii. Most Longitudinal bit

A Most Longitudinal bit (MLb) is a metric unit measured in meters per Most Significant bit (M/MSb) and defined by the arc length of one-degree longitude at the equator per MSb. The MLb is used to route signals to orbiting satellites, aircraft, ground, and submarine Script Networks. It is used to compress the addresses height above or below sea level into classes such as orbiting spacecraft and submarines.

## ii. Universal Address Format

The Universal Address Format (UAF) consists of a signed variable length integer values for latitude and signed 2's complement integers for both latitude and sea-level height, and is based on the following requirements:

* Minimum Number of binary values for 360 degrees of Longitude is 512 or 2^9.
* Minimum Number of binary values for 180 degrees of latitude is 256 2^8 or 2^8.
* Maximize data bandwidth and minimize power usage through smart IP Addressing and routing.

### a. UP Address Header Examples

| b_31-b22 |  b_21-b12 | b_11-b_8 |  b_7-b_0  |
|:--------:|:---------:|:--------:|:---------:|
| Latitude | Longitude |  Height  |  Length   |
| Unsigned |  Signed   |  Signed  |  Unsigned |
|  Varint  |   Varint  |  Varint  |  Varint   |
|  9 bits  |  8 bits   |  5 bits  |   8 bits  |

#### 6-byte varint example

| b_56-b_48 | b_47-b32 | b_31-b23 |  b_22-b14 | b_13-b_8 | b_7-b_0  |
|:---------:|:--------:|:--------:|:---------:|:--------:|:--------:|
|  Radians  |  Radias  | Latitude | Longitude |  Height  |  Length  |
|  Unisgned |  Signed  |  Signed  |  Singed   |  Signed  | Unsigned |
|           |          |  Varint  |  Varint   |  Varint  |  Varint  |
|  9 bits   |  8 bits  |  9 bits  |  8 bits   |  5 bits  |  8 bits  |

### f. Address Ranges

All address ranges with longitude greater 359 or latitude greater than 90 or less than -90 are reserved for authoritative servers. All address ranges with hight equal to -128 belong to off-planet addresses.

# 3. ASCII Distributed Nomination System

The Automata Standard Code for Distributed Nomination Systems (ASCII DNS) is a code for the fair promotion of unique key domains to the **Global Namespace** and **Universal Namespaces**. It's designed to make .com, .net, .edu a thing of the past. For each planet, there is one set of global keys that gets automatically nominated, hence the name, from the most popular keys in the **Constituency of Organizations**. The ASCII DNS works using three organizational structures: Governments, Organizations, and Guilds.

## i. ASCII Caste System

The ASCII Caste System is designed to be an equalizing flexible structure that does not discriminate against people based on income. There are only four Castes: *Governments*, *Schools*, *Organizations*, and *Guilds*. The caste system is built around the concept of a *registered entity*, which could be a human, organization, government, alien, or AI; it is an entity that is legally able to sign a legally binding contract under a Government.

### a. Government

A tree hierarchy of one or more levels of hierarchies of ICAN3 recognized Governments that provide the **gov DNS Service**. A *registered gov entity* must be a member of one or more Guilds and may not be a member of an Organization. The top-level DNS is "ican3.gov". ICAN3 more like a free engineering consultant board for Guild members than a government that can lock you up. ICAN3 has no political power other than a technology infrastructure advisor and provider role. ICAN3 is tantamount to the governing laws of physics than a country's government.

### b. School

An accredited school that provides the **edu DNS Service**. A *registered edu entity* must be a member of a *Guild*.

### c. Organization

A tree hierarchy of one or more levels of hierarchies of Organizations of **registered entities** that provide DNS and uses the **org DNS Service**. Every Organization is required to be a member of a Government but entities of *Governments* may not be members of *Organizations*. *Organizations* that exist without *Governments* are by definition a *Government*.

### d.Guilds

A tree hierarchy of one or more levels of Guilds of **registered entities** that provide the **me DNS**. A person may be a member of one or more *Guilds*, and each person is automatically enrolled in their *UP Address Guild* through their IISP.  Every Guild and Entity is required to be a member of a Government but a Guild may not be a member of an Organization.

## ii. ICAN3 DNS Authority

**ICAN3 DNS Authority**

## iii. UP Address Guild
There is one UP Polar Guild per one byte one-degree longitude and latitude parabola, 2,008,800 (= (360 longitudes * 180 latitudes) * 32 heights) in total by default with many being **uninhabited**, which means no humans or networks live there. For instance, say a single boat running the only Script network in the Ocean. This boat automatically gets registered as the local Guild and is the default fastest routing node in the at *UP Address Guild* and provides internet for that Parabolic Grid. This guild is given the IP address 1.1.1, which is the address of the Local DNS Authority.

## iv. Local DNS Authority
The **Local DNS Authority** (**LDA**) is the central ICAN3 DNS Service located at address 0.0.0. Each time a DNS query is made it goes to the *LDA*. If it cannot resolve the query, the message is then passed to the Supernet DNS Authority.

## v. Supernet DNS Authority
The **Supernes DNS Authority** (**SDA**) is a DNS Server with higher authority than a local DNS authority unless it is the only DNS in which case it is the *ICAN3 DNS Authority*.

## vi. ICAN3 DNS

*Intergalactic Council of Artifical and Natural Neural Nets DNS System* does not operate under a key is governed by distributed AI because the laws of physics govern our universe, all entities in Script exist inside of a Universal Government called the , or ICAN3. ICAN3 is a massively parallel supercomputer AI distributed around the universe. ICAN3 uses Artificial Intelligence and Machine Learning (AIML) to optimize the internet and provide free and democratized AIML to the world through *Intergalactic Internet Service Providers (IISP)*. Each IISP and it's subscribers are a member of an ASCII Caste as well as the ICAN3 Governance, which is also under the governance of your local government supported by the people through the open-source Apache License.

## vii. Registering an ASCII Caste

Registering an *ASCII Caste* requires a server computer with fixed *UP IP Address*. This server is responsible for resolving DNS Queries for the *caste*.

## viii. Key Promotion

Keys are promoted through the *ASCII Castes*. Each registered entity gets a free web page that is used by free open-source ad-free social networking software. There can only be a single unique key per *ASCII Caste Entity*. In order to register an Organization, you must submit a business license or nonprofit license. In order to join an *ASCII Caste*, it must exist or you must create it.

## vi. Recursive Caching

Script is built on Kabuki Toolkit: a powerful Apache 2.0 Licensed SDK and Firmware development kit. Script uses 

## 4. Conclusion.

