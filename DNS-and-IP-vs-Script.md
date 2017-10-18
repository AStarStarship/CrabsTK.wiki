*by Cale McCollough*

# 1. Overview
This document covers the differences between DNS and IP versus Searle's Chinese Room, Interprocess, and Telemetry Protocol. This is article two of the Script Manuals. The Document is split into four sections: Overview, Universal Polar IP Addressing, ASCII Distributed Name System, and Conclusion.

# 2. Universal Polar Addressing and IP Addresses

**Universal Polar Addressing** or **Universal Addressing** is a method of Addressing physical and Internet Protocol Addressing that works identically on every planet and can be used to route internet signals around the universe. The method uses recursive 3-byte packets to store latitude, longitude, and sea-level height to pinpoint any physical location on any planet to an exact location and IP address. Exact precision is possible using additional sets of 3 bytes to recursively define the location with 3D polar coordinates the desired precision is achieved. The **Global Longitudinal Unit** used to represent the height above or below sea-level.

### i. Global Longitudinal Unit
A Global Longitudinal Unit (GLU) is a standard metric unit measured in kilometers per least significant bit (KM/LSb), defined as the arc length of one-degree longitude of a planet at sea level; which equals the circumference of the planet in kilometers divided by 360.

```
universal_addresses_unit = circumference_of_planet_in_km / 360
```

#### Earth's Global Longitudinal Unit

Below are the calculations for Earth's Global Longitudinal Unit:

```
Radius:       6,371
Circumference 40,075

1 Earth GLU = (40,075 KM) / (360 LSb) = 111.3194 KM/LSb
```


## ii. Universal Address Format
The Universal Address Format (UAF) consists of an unsigned integer value for latitude and signed 2's complement integers for both latitude and sea-level height, and is based on the following requirements:

* Minimum Number of binary values for 360 degrees of Longitude is 512 or 2^9.
* Minimum Number of binary values for 180 degrees of latitude is 256 2^8 or 2^8.
* Maximize data bandwidth and minimize power usage through smart IP Addressing and routing.

| b_23-b15 |  b_14-b8  |  b_7-b_0 |
|:--------:|:---------:|:--------:| 
| Latitude | Longitude |  Height  | 
| Unsigned |   Signed  |  Signed  |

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
_______ +127 GLU above sealevel
|
~
~
|_______ 0 GLU = sealevel
|
~
~
|______ - 127 GLU below sea level
```

### e. Recursive GLU Calculations
If there were only one computer spaced out evenly at one-degree longitude and latitude, we would only need a 3-byte address. Since that will never happen, Universal IP Addressing supports virtually infinite sub-addresses using recursing sets of UP Address Packets. For the first recursive UPIP Addressing, the grid is delta_lsb (which is 111.3194 KM/LSb on Earth). The second recursion then becomes 1/360 the size of the first recursion, dividing by 360 each iteration until the desired precision is attained.

### f. Global and Universal Address Ranges

**Universal Address Ranges** (UAR) are *UPIP Addresses* that aren't polar coordinates: addresses with longitude greater than 359 or height equal to -128. If the height is equal to -128 then it is a **Global Address Range** (GAR), else it is a **Universal Address Range** (UAR). *GARs* and *UARs* are used for *ASCII DNS*, as outlined in Section 3.

#### Calculations

```
num_gars = 152
num_uars = num_gars
num_uars_total = 2 * 152 = 304
```

### i. Interstellar Addresses

Script was engineered to run the internet for the entire universe, not just Earth. In order to route signals from earth, signals must be routed the direction of the planet or spaceship of interest. This is accomplished with UPIP Addresses with a latitude of -128. This then routes the signal to one of 64,800 (= 360 * 180) nodal directions. The exact location of spacecraft or planet will not be that exact radial direction, but it is enough information to get the signal to where it needs to go with Script Packets.

# 3. ASCII Distributed Nomination System

The Automata Standard Code for Distributed Nomination Systems (ASCII DNS) is a code for the fair promotion of unique key domains to the **Global Namespace** and **Universal Namespaces**. It's designed to make .com, .net, .edu a thing of the past. For each planet, there is one set of global keys that gets automatically nominated, hence the name, from the most popular keys in the **Constituency of Organizations**. The ASCII DNS works using three organizational structures: Governments, Organizations, and Guilds.

### a. ASCII Government

A **ASCII Organization** use the org key and have a hierarchical organization of one or more levels 

### b. ASCII Organization

A **ASCII Organization** use the org key and have a hierarchical organization of one or more levels that is not a Government. An Organization may not be part of a Government and vice versa.

### c. ASCII Guild

A **ASCII Guild** is an association of people with similar interests. This could be Doctor's Association, Neighborhood, Union, etc. A person may be a member of one or more guilds, and each person is automatically enrolled in their neighborhood guild through their ISP.

## iv. Conclusion.

