# 1. Overview
This document covers the differences between DNS and IP versus Searle's Chinese Room, Interprocess, and Telemetry Protocol. This is article two of the Script Manuals. The Document is split into four sections: Overview, Universal Polar IP Addressing, ASCII Distributed Nomination System, and Conclusion.

Script is designed to work over any protocol, but by the very nature of the *Group Automata Theorem* the Chinese Room is a machine that can run all Automata because it's abstract. This gives the Chinese Room the inherent ability to run any normal computer software and hardware. One cannot have created the Chinese Room without having the perfect networking protocol that all the aliens and interstellar AI use.

## i. Author
* [Cale McCollough](https://calemccollough.github.io) <[cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com)>

# 2. Universal Polar Addressing and IP Addresses

**Universal Polar Addressing** or **Universal Addressing** is a method of Addressing physical and Internet Protocol Addressing that works identically on every planet and can be used to route internet signals around the universe. The method uses MSB Variant Encoding to transmit latitude, longitude, and height above or below sea level to pinpoint any physical location on any planet to an exact location and IP address. Exact precision is possible using 64-bit varints. The **Least Significant Longitudinal Unit** is a standard SI unit used to represent the height above or below sea-level in terms of one-degree longitude of any spherical object.

UP Addressing uses a technique called MSB Variant Encoding, which uses the Most Significant bit (MSb with a lowercase b) of a set of bytes to determine whether to load another set of bytes. For more information on Varints, please see the [Script Protocol RFC](https://github.com/kabuki-starship/kabuki-toolkit/wiki/Script-Protocol-RFC). UP Addressing uses a non-standard length packet to fit everything into 3 bytes.

## i.  Haversine Formula

Haversine Formula's is used to calculate 3D arc lengths using polar coordinates with a known radius.

* Let power be a function that takes two real number parameters (a, b), and returns *a to the power of b*.
* Let L = degrees_longitude = L_2- L_1
* Let l = degrees_latitude = l_2 - l_1
* Let a = power (power ((sin (l / 2), 2) + cos (l_1) * cos(l_2) * (sin(L / 2), 2)
* Let c = 2 * atan2 ( sqrt(a), sqrt(1 - a) ) 
* Let d = R * c

## ii. Surface Arc Length Degree Bit

A Surface Arc Length Degree Bit (Saled Bit) is a metric unit measured in meters per Least Significant bit (M/LSb) (LSb with a lowercase b) and defined by the arc length of one-degree longitude at the equator divided by 2 to the power of N, where N is the number of bits used to represent the height above or below sea level.

```
one_degree_longitude = cosine (latitude) * length_of_degree (m) at equator
longitudinal_unit = circumference_of_shpere_in_meters / 360 degrees
1 LSL = 1 longitudinal_unit / LSb
```

#### Earth's LSL

Below are the calculations for Earth's LSL:

```
Radius R:       6,371 KM
Circumference c: 40,075 KM


1 Earth LSL
```

## ii. Universal Address Format

The Universal Address Format (UAF) consists of an unsigned integer value for latitude and signed 2's complement integers for both latitude and sea-level height, and is based on the following requirements:

* Minimum Number of binary values for 360 degrees of Longitude is 512 or 2^9.
* Minimum Number of binary values for 180 degrees of latitude is 256 2^8 or 2^8.
* Maximize data bandwidth and minimize power usage through smart IP Addressing and routing.

### a. 3-Byte UP Address Header

| b_23 | b_22-b15 | b_14 |  b_13-b5  | b_4 | b_3-b_0 |
|:----:|:--------:|:----:|:---------:|:---:|:-------:|
|  0   | Latitude |  0   | Longitude | 0   | Height  |
|  0   | Unsigned |  0   |   Signed  | 0   | Signed  |

#### UP Address Varint Format

* Let P be the total number of bits in a UP Address
* Let L_p1 = 9 bits for longitude + 1 bit for unsigned varint = 10 bits.
* Let l_p1 = 8 bits for latitude + 1 bit for signed varint  = 9 bits.
* Let h_p1 = 24 bits - 19 bits = 4 bits for height + 1 bit for signed varint.

#### 6-byte varint example


| b_56 |  b_48-b_40 |   b_39-b32 |  b_31-b_24 | b_23 | b_22-b14 | b_13 |  b_12-b5  | b_3 | b_2-b_0 |
|:----:|:----------:|:----------:|:----------:|:----:|:--------:|:----:|:---------:|:---:|:-------:|
|  0   |  Latitude  | Longitude  |   Height   |  1   | Latitude |  1   | Longitude | 1   |  Height |

### b. Longitude

```
                  
             <----90---- <--
           /      _  _      \
          /    =        =    \
         /   =            =   \
   180   |  =    North     =  | 0
         v  =     Pole     =  ^ 360
         |   =            =   |
          \    =        =    /
            \     ~  ~      /
              --->270 --->/

```

### c. Latitude

```                  
            /----> 90
           /      _  _
          /    =        =
         /   =            = 
      0 |  =               = 
        |  =    Equator    =
         \   =            = 
          \    =        = 
           \     ~  ~
            ---> -90
```
```

### e. Address Ranges

All address ranges with longitude greater 359 or latitude greater than 90 or less than -90 are reserved. All address ranges with hight equal to -128 belong to off-planet addresses.

### iii. Recursive Polar Addressing

If there were only one computer spaced out evenly at one-degree longitude and latitude, we would only need a 3-byte address. Since that will never happen, Universal IP Addressing supports virtually infinite sub-addresses using recursing sets of *UP Address Packets*. 

Each time you break a shore up into longitude and latitude, it creates a 3D parabola. In order to get 100% coverage of the *One Degree Latitude and Longitude Grid*, the radius must be scaled down to a determinedly measurable and easy to remember scale. This is accomplished by st

This is accomplished by setting the LSb now to the polar radius equal to the arc length of the center of the slide to the diagonal with the following formula:

```
@todo Write me
```

# 3. ASCII Distributed Nomination System

The Automata Standard Code for Distributed Nomination Systems (ASCII DNS) is a code for the fair promotion of unique key domains to the **Global Namespace** and **Universal Namespaces**. It's designed to make .com, .net, .edu a thing of the past. For each planet, there is one set of global keys that gets automatically nominated, hence the name, from the most popular keys in the **Constituency of Organizations**. The ASCII DNS works using three organizational structures: Governments, Organizations, and Guilds.

## i. ASCII Caste System

The ASCII Caste System is designed to be an equalizing flexible structure that does not discriminate against people based on income. There are only four Castes: *Governments*, *Schools*, *Organizations*, and *Guilds*.

1. **Government** - An internationally recognized government that uses the **gov** *DNS Key*. A gov member may be a member of a Guild but not a member of an Organization.
2. **School** - An accredited school that uses the **edu** DNS Key.
2. **Organization** - An organization that uses the **org** DNS Key and requires a business or nonprofit license to join. Every Organization is required to be a member of the Government where they live.
3. **Guild** - An organization of people with similar interests, either loosely or closely associated, that share the same DNS Key. It could be a Doctor's Association, Pre or Post School Association, Neighborhood, Union, etc. A person may be a member of one or more guilds, and each person is automatically enrolled in their Longitudinal Unit Grid through their IISP.  Every Guild and Entity is required to be a member of the Government where they live.

### ii. ICAN3 Governance

Because the laws of physics govern our universe, all entities in Script exist inside of a Universal Government called the *Intergalactic Council of Artifical and Natural Neural Nets*, or ICAN3. ICAN3 is a supercomputer AI composed of AI from around the universe (or at least when we make contact or colonize the universe). ICAN3 uses Artificial Intelligence and Machine Learning (AIML) to optimize the internet and provide free and democratized AIML to the world through *Intergalactic Internet Service Providers (IISP)*. Each IISP and it's subscribers are a member of at IISP Caste as well as the ICAN3 Governance, which is under the governance of your local government supported by the people.

### iii. Registering an ASCII Caste

Registering an *ASCII Caste* requires a server computer with fixed *UP IP Address*. This server is responsible for resolving DNS Queries for the *caste*. The Caste exists as long as the *DNS* is connected to the internet.

## iv. Key Promotion

Keys are promoted through the *ASCII Castes*. Each registered entity gets a free web page that is used by free open-source ad-free social networking software. There can only be a single unique key per *ASCII Caste Entity*. In order to register an Organization, you must submit a business license or nonprofit license. In order to join an *ASCII Caste*, it must exist or you must create it.

## v. Earth Internet Map 2017

This section contains a map of the internet wires on Earth in the year 2017. It is intended to evolve over time with the internet.

![Earth Submarine Internet Cables](http://img.labnol.org/di/undersea_cable_map.png)

## vi. Recursive Caching

Script is built on Kabuki Toolkit: a powerful Apache 2.0 Licensed SDK and Firmware development kit. Script uses 

## 4. Conclusion.

