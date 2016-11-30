# Development
This page is intended for Kabuki SDK users and developers and assumes you understand the SDK basics. Please read the [[Quick Start Guide]] before doing any development.

## Project Status: Alpha
Project has good form, but there are lots of code that doesn't compile at the moment. It was originally written in Java, the C#, then most of the code got wiped out in a hard-drive crash and this is what is left.

## Slack Channel
The slack channel is kabuki-toolkit.slack.com. If you would like to get added, email an administrator via github.

### Unit Testing and Mocking
Unit testing and mocking is done exclusively in [CppUTest](https://cpputest.github.io/). Please read the [manual](https://cpputest.github.io/manual.html). There are still some unit tests written in JUCE (www.juce.com), and those need to get ported ASAP.

## To Do List
1. Each folder in the KabukiToolkit-Impl folder needs to get a TESTS directory, and that directory shall contain all of the unit tests. There are some unit tests still in the .cpp impl files. They need to get copied into a file with a name like "ExampleClassTests.hpp"
1. Each module folder should have a ReadMe.md file in it. These files should get updated with useful info about the module or subfolder. Please feel free to add info that is not clear to you.
1. Every class needs to have an inline void print (I2P::Terminal& slot) function.
1. Everything needs to have a C interface for wrapping into C#/Python/etc.
1. Demo apps need to work.
1. Documentation needs to be updated/written.
1. Doxygen API References need to be updated with better info.
1. Cleaning up crap: There is still some junk from converting from Java to C# then to C++. There can be no templates in the library due to DLL hell.
1. Due to DLL hell, it would be optmial to write the code using a template, and then use a templating tool to automatically generate the hungarian notion permiations.
