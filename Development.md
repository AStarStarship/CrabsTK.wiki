# Development
This page is intended for Kabuki SDK users and developers and assumes you understand the SDK basics. If you would like to learn most about how the Kabuki SDK works, please read the [[Quick Start Guide]]

## Project Status: Alpha
Project has good form, but there are lots of code that doesn't compile at the moment. It was originally written in Java, the C#, then most of the code got wiped out in a hard-drive crash and this is what is left.

## Slack Channel


## Project Requirements and Strategy
The development

### Unit Testing and Mocking
Unit testing and mocking is done exclusively in [CppUTest](https://cpputest.github.io/). Please read the [manual](https://cpputest.github.io/manual.html).

## To Do List
1. Each folder in the KabukiToolkit-Impl folder needs to get a TESTS directory, and that directory shall contain all of the unit tests. There are some unit tests still in the .cpp impl files. 
2. Every class needs to have a void Print (I2P::Terminal& Slot) function.
3. Everything needs to have a C interface for wrapping into C#/Python/etc.
4. Demo apps need to work.
5. Documentation needs to be updated/written.
6. Doxygen API References need to be updated with better info.
7. Cleaning up crap: There is still some junk from converting from Java to C# then to C++. There can be no templates in 
    the library due to DLL hell.
