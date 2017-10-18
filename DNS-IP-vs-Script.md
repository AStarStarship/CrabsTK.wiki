# DNS-IP vs Script
*by Cale McCollough*

## i. Overview
This document covers the differences between DNS and IP versus Searle's Chinese Room, Interprocess, and Telemetry Protocol. This is article two of the Script Manuals. The Document is split into four sections: Overview, Universal Polar IP Addressing, ASCII Distributed Name System, and Conclusion.

## ii. Universal Polar IP Addressing

**Universal Polar IP Addressing**, or **Universal Addressing**, or UP-IP Address, is a method of Addressing physical and virtual Internet Protocol that works identically on every planet and can be used to route internet signals around the universe. The method uses recursive 3-byte packets to store latitude, longitude, and radius to pinpoint any physical location on any planet to an exact location and IP address.

### a. Universal Address Format


| b_23-b15 |  b_14-b8  |  b_7-b_0 |
|:--------:|:---------:|:--------:| 
| Latitude | Longitude |  Radius  | 
| Unsigned |   Signed  |  Signed  |
| <------- |  3 bytes  | -------> |

#### Universal Earth Addresses

```
Radius:       6,371
Circumference 40,075

Delta LSb = (40,075 KM) / (360 LSb) = 111.3194 KM/LSb
```

## iii. ASCII Distributed Name System

## iv. Conclusion.