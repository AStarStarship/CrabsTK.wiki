*by Cale McCollough*

# 1. Overview
This document covers the differences between DNS and IP versus Searle's Chinese Room, Interprocess, and Telemetry Protocol. This is article two of the Script Manuals. The Document is split into four sections: Overview, Universal Polar IP Addressing, ASCII Distributed Name System, and Conclusion.

Script is designed to work over any protocol, but by the very nature of the *Group Automata Theorem* the Chinese Room is a machine that can run all Automata because it's abstract. This gives the Chinese Room the inherent ability to run any normal computer software and hardware. One cannot have created the Chinese Room without having the perfect networking protocol that all the aliens and interstellar AI use.

# 2. Universal Polar Addressing and IP Addresses

**Universal Polar Addressing** or **Universal Addressing** is a method of Addressing physical and Internet Protocol Addressing that works identically on every planet and can be used to route internet signals around the universe. The method uses recursive 3-byte packets to store latitude, longitude, and reference height to pinpoint any physical location on any planet to an exact location and IP address. Exact precision is possible using additional sets of 3 bytes to recursively define the location with 3D polar coordinates the desired precision is achieved. The **Least Significant Longitudinal Unit** is a standard SI unit used to represent the height above or below sea-level in terms of one-degree longitude of any spherical object.

## i. Pros and Cons

With every design, there are trade-offs. Please feel submit comments if you can think of any.

### a. Pros

* It's next to impossible to disguise your UP Address.
* Longitude and Latitude are already in 1-degree increments.
* Easy for a human to read it.
* 360 works better for integer math.
* Easier to track hackers.
* You can already kind of tell the source of TCP packets already, this is just better.

### b. Cons

* We've got some reserved addresses that have not been specified; this is an unknown and a con.
* Is it really better to have a more logical IP Config or is it smoke and mirrors?

## ii. Least Significant Longitudinal Unit
A Least Significant Longitudinal Unit (LSL) is a recursive standard metric unit measured in meters per least significant bit (M/LSb). A *Longitudinal Unit* is the arc length of degree longitude at the planet's equator at sea level. One LSL is equal to the circumference of the sphere in meters divided by 360.

```
longitudinal_unit = circumference_of_shpere_in_meters / 360 degrees
1 LSL = 1 longitudinal_unit / LSb
```

#### Earth's LSL

Below are the calculations for Earth's LSL:

```
Radius:       6,371 KM
Circumference 40,075 KM

1 Earth LSL
```

## ii. Universal Address Format

The Universal Address Format (UAF) consists of an unsigned integer value for latitude and signed 2's complement integers for both latitude and sea-level height, and is based on the following requirements:

* Minimum Number of binary values for 360 degrees of Longitude is 512 or 2^9.
* Minimum Number of binary values for 180 degrees of latitude is 256 2^8 or 2^8.
* Maximize data bandwidth and minimize power usage through smart IP Addressing and routing.

| b_* |  b_*-b_* |  b_*-b*  |  b_*-b_* | SS | b_23 | b_22-b14 |  b_13-b9  | b_8-b_0 |
|:---:|:--------:|:--------:|:--------:|:--:|:----:|:--------:|:---------:|:-------:|
|  0  | LaLSbs_n | LoMSbs_n | HiMSbs_n | SS |  1   | Latitude | Longitude | Height  |
|     | Unsigned | Unsigned | Unsigned | SS |      | Unsigned |  Signed   | Signed  |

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

### d. Sea-Level Height

```
_______ +1 Longitudinale Unit above sealevel
|
|_______ 0 Longitudinale Units above sealevel
|
|______ -1 Longitudinale Unit below sea level
```

### f. Address Ranges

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

