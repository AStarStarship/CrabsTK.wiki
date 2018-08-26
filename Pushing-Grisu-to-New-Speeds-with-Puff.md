# Do Not Pay Attention to the Human Behind the Curtain

**@warning** You have entered the construction zone and this article is not ready to read yet. Please come back in the future until this warning is gone. Thanks.

![Under Construction Image](https://github.com/kabuki-starship/kabuki-toolkit/wiki/under_construction.png)

1 Overview

The Grisu algorithm is the fastest floating-point-to-string algorithm, the Kabuli Toolkit Memory Alignment Algorithm is the fastest pointer alignment algorithm, and the Script ItoS Algorithm is the fastest integer-to-string algorithm; put them together with some other minor tweaks and you get Puff, the fastest floating-point-to-string algorithm.

The algorithm is named Puff, as in Puff the Magic Dragon, because of Grisu, the algorithm that obsoleted the Dragon4 algorithm is a cartoon dragon so Puff is an appropriate name for an incrementally faster version of Grisu.

## 1.1 Content Table

1.  [Overview](#1-overview)
    1. **Content Table**
    2. [Author](#11-author)
    3. [License](#12-license)
    4. [State of the Art](#13-state-of-the-art)
2. [Optimizations](#2-optimizations)
3. [Puff Algorithm](#3-puff-algorihm)
    1. [Benchmarks](#31-benchmarks)
4. Conclusion

## 1.2 Author
* [Cale McCollough](https://calemccollough.github.io) <[cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com)>

## 1.3 License

Copyright 2018 (C) [Cale McCollough](mailto:calemccollough@gmail.com) and contributors. All rights reserved (R).

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License [here](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

# 1.4 State of the Art

There are three Grisu algorithms, Grisu1, Grisu2, and Grisu3 but Grisu1 is unused. Grisu2 is the fastest floating-point to string algorithm that works for 99.9% of printed numbers but 0.1% of floating-point numbers won't print right due to rounding math and for those cases one uses Grisu3. For the originial research paper Printing Floating-Point Numbers Quickly and Accurately at:

[https://www.cs.indiana.edu/~dyb/pubs/FP-Printing-PLDI96.pdf](https://www.cs.indiana.edu/~dyb/pubs/FP-Printing-PLDI96.pdf)

The State of the Art implementation of Grisu was chosen from searching on GitHub for "grisu language:c++" and "double to string benchmark". The most comprehensive benchmark available in 2018 was from Milo Yip (miloyip@gmail.com) at [https://github.com/miloyip/dtoa-benchmark](https://github.com/miloyip/dtoa-benchmark).

# 2 Optimizations

The optimizations stated in this section are currently being implemented and will be completed soon as of 08/26/2018.

## 2.1 Script Integer-to-String Algorithm

Our first optimization comes from the Script Integer-to-String algoihrm to print integers with.

* Opimized Lookup Tables (LUTS or LUT)
    * Packed LUTS  with optional cache-line alignment.
    * Global shared LUT using inter-process pipes to share one copy of the LUT between all applications in the system.
* Fasterest floating-point string standardization.

# 3 Puff Algorithm

# 4 Conclusion
