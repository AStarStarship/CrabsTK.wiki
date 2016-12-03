# Development
This page is intended for Kabuki SDK users and developers and assumes you understand the SDK basics. Please read the [[Quick Start Guide]] before doing any development.

## Contributors
We are looking for contributors, and also for feedback on what is useful and what is not. Please email [Cale McCollough](mailto:cale.mccollough@gmail.com).

## Slack Channel
The slack channel is kabuki-toolkit.slack.com. If you would like to get added, email an administrator via github.

### Unit Testing and Mocking
Unit testing and mocking is done exclusively in [CppUTest](https://cpputest.github.io/). Please read the [manual](https://cpputest.github.io/manual.html).

### Smart Pointers
C++1x smart pointers have a small function dereference penalty so manual memory management is prefered if it's easy and safe.

## To Do List
1. Each folder in the KabukiToolkit-Impl folder needs to get a TESTS directory, and that directory shall contain all of the unit tests. There are some unit tests still in the .cpp impl files. They need to get copied into a file with a name like "ExampleClassTests.hpp"
1. Each module folder should have a ReadMe.md file in it. These files should get updated with useful info about the module or subfolder. Please feel free to add info that is not clear to you.
1. Every class has a sub for an inline void print (I2P::Terminal& slot) function. They need to get detailed.
1. Everything needs to have a C interface for wrapping into C#/Python/etc.
1. Demo apps need to work.
1. Documentation needs to be updated/written. What are you confused about?
1. Doxygen API References need to be updated with better info.
1. This software was originally written in Java and C#, and there is some some stuff that needs to get fixed; please inspect the destructors.
1. There are still some unit tests written in JUCE (www.juce.com) in the _UI modeule, and those need to get ported ASAP.

## GUI Toolkit
We are not trying to reinvent the wheel, but rather put together a good packaged for Google Angle/Native Widgets development. Event with native widgets, there is still a need for video game style GUIs. Most of the C++ GUI toolkits are developed in a certain style and have a certian look and feel to them. The goal of the toolkit is to combine multiple sytles of GUI toolkits, abstract away the UI elements into the _UI module, and have a configurable GUI rendering layer with a raster and vector graphics style.
