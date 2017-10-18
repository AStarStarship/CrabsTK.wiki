*by Cale McCollough*

# 1. Overview
This document covers the differences between DNS and IP versus Searle's Chinese Room, Interprocess, and Telemetry Protocol. This is article two of the Script Manuals. The Document is split into four sections: Overview, Universal Polar IP Addressing, ASCII Distributed Name System, and Conclusion.

Script is designed to work over any protocol, but by the very nature of the *Group Automata Theorem* the Chinese Room is a machine that can run all Automata because it's abstract. This gives the Chinese Room the inherent ability to run any normal computer software and hardware. One cannot have created the Chinese Room without having the perfect networking protocol that all the aliens and interstellar AI use.

# 2. Universal Polar Addressing and IP Addresses

**Universal Polar Addressing** or **Universal Addressing** is a method of Addressing physical and Internet Protocol Addressing that works identically on every planet and can be used to route internet signals around the universe. The method uses recursive 3-byte packets to store latitude, longitude, and reference height to pinpoint any physical location on any planet to an exact location and IP address. Exact precision is possible using additional sets of 3 bytes to recursively define the location with 3D polar coordinates the desired precision is achieved. The **Least Significant Longitudinal Unit** is a standard SI unit used to represent the height above or below sea-level in terms of one-degree longitude of any spherical object.

### i. Least Significant Longitudinal Unit
A Least Significant Longitudinal Unit (LSL) is a recursive standard metric unit measured in meters per least significant bit (M/LSb). A *Longitudinal Unit* is the arc length of degree longitude at the planet's equator at sea level. One LSL is equal to the circumference of the sphere in meters divided by 360.

```
longitudinal_unit = circumference_of_shpere_in_meters / 360 degrees
1 lsl = longitudinal_unit / 1 bit
```

#### Earth's LSL

Below are the calculations for Earth's LSL:

```
Radius:       6,371 KM
Circumference 40,075 KM

1 Earth LSL
```

### ii. Recursive LSL Polar Addressing

If there were only one computer spaced out evenly at one-degree longitude and latitude, we would only need a 3-byte address. Since that will never happen, Universal IP Addressing supports virtually infinite sub-addresses using recursing sets of UP Address Packets. For the first recursive UPIP Addressing, the grid is delta_lsb (which is 111.3194 KM/LSb on Earth). The second recursion we must match the radius polar coordinates to the outer corners of the sphere's latitude and longitude slices. This is accomplished by setting the LSb now to the polar radius equal to the arc length of the center of the slide to the diagonal with the following formula:

```
@todo Write me
```

## iii. Universal Address Format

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
_______ +127 LSL above sealevel
|
~
~
|_______ 0 LSL = sealevel
|
~
~
|______ - 127 LSL below sea level
```

### f. Address Ranges

All address ranges with longitude greater 359 or latitude greater than 90 or less than -90 are reserved. All address ranges with hight equal to -128 belong to off-planet addresses.

# 3. ASCII Distributed Nomination System

The Automata Standard Code for Distributed Nomination Systems (ASCII DNS) is a code for the fair promotion of unique key domains to the **Global Namespace** and **Universal Namespaces**. It's designed to make .com, .net, .edu a thing of the past. For each planet, there is one set of global keys that gets automatically nominated, hence the name, from the most popular keys in the **Constituency of Organizations**. The ASCII DNS works using three organizational structures: Governments, Organizations, and Guilds.

## i. ASCII Caste System

The ASCII Caste System is designed to be an equalizing organization. It is not ridged and does not discriminate against people based on income. There are only three castes, Government, Organization, and Guild, and they apply to every living creature in the universe.

1. **ASCII Government** - Uses the "gov" key and have a hierarchical organization of one or more levels. A gov member may be a member of a Guild but not a member of an Organization.
2. **ASCII Organization** - Uses the "org" key and have a hierarchical organization of one or more levels that is not a Government. An Organization member may not be part of a Government and vice versa.
3. **ASCII Guild** - Uses the "me" key and is not a hierarchical organization. A Guild is an association of people with similar interests. It could be a Doctor's Association, Pre or Post School Association, Neighborhood, Union, etc. A person may be a member of one or more guilds, and each person is automatically enrolled in their Longitudinal Unit Grid through their ISP.

## ii. Key Promotion

Keys are promoted through the *ASCII Castes*. Each person gets a person web page through their Caste

## iv. Conclusion.

