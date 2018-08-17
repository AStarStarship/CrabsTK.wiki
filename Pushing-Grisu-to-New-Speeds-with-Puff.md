# Do Not Pay Attention to the Man Behind the Curtain

**@warning** You have entered the construction zone and this article is not ready to read yet. Please come back in the future until this warning is gone. Thanks.

![Under Construction Image](https://github.com/kabuki-starship/kabuki-toolkit/wiki/under_construction.png)

1 Overview

The Grisu algorithm is the fastest floating-point-to-string algorithm, and the Script ItoS is the fastest integer-to-string algorithm, put them together with some other minor tweaks and you get Puff. The algorithm is named Puff, as in Puff the Magic Dragon, because of Grisu, the algorithm that obsoleted the Dragon4 algorithm is a cartoon dragon so Puff is an appropriate name for an incrementally faster version of Grisu. The primary performance increase from comes from manual modulo, and a faster integer-to-string algorithm, the original research paper can be found at.

## 1.1 Content Table

1.  [Overview](#1-overview)
    1. **Content Table**
    2. [Author](#11-author)
    3. [License](#12-license)
    4. [State of the Art](#13-state-of-the-art)
2.  [Optimizations](#2-optimizations)
3. GrisuX Algorithm
4. Conclusion

## 1.2 Author
* [Cale McCollough](https://calemccollough.github.io) <[cale.mccollough@gmail.com](mailto:cale.mccollough@gmail.com)>

## 1.3 License

Copyright 2018 (C) [Cale McCollough](mailto:calemccollough@gmail.com) and contributors. All rights reserved (R).

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License [here](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

# 1.4 Grisu2 Algorithm

# 2 Optimizations

The optimizations stated in this section are currently being implemented and will be completed within the week.

List of Puff Optimizations:

* Script Integer-to-String algorithm.
* Packed Look-up Tables with optional cache-line alignment.
* Global shared LUT using inter-process pipes to share one copy of the LUT between all applications in the system.
* Faster floating-point string standardization.

# 3 Puff Algorithm

# 4 Conclusion
