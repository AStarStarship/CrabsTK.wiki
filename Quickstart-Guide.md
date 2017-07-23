# Overview
Most third-party modules have been integrated into Kabuki Theater, but there are
a few dependencies that get updated and we just want to link against them.

## Kabuki Theater Modules
```
+ global namespace
    - _: Chinese room
    - __: System
    - _io: Input-Output
        - audio: Audio IO.
        - file: File IO.
        - process: Interprocess communication.
        + serial: UART devices.
            -DMX: DMX lighting adapters.
            - MIDI: MIDI adapters.
        - net: Networking.
        - window : Rendering contexts.
    - _audio: Audio utilities.
    - _g: Graphics library.
        - vector: Vector Graphics.
    - _gui: Graphical User Interface.
    + _hmi: Human-Machine Interface.
        - buttons: HMI Buttons.
        - devices: HMI devices.
    - _id: Identification
    - _math: Math
    + _play: Audio-Visual utilities.
        - dmx: DMX lighting controllers.
        - midi: MIDI controllers.
        - mixer: Signal mixers.
```

## Setup
Right now the Visual Studio projects are mapped to "D:\Workspace" at the
moment. Please feel free to remap the include and library directories to
relative paths. It's a todo.

### Step 1
Download and install [Visual Studio 2017](https://www.visualstudio.com/) with
all of the C++ tools, and create folder "D:\Workspace".

### Step 2
```
cd d:\workspace
git clone https://github.com/cpputest/cpputest.git
```

### Step 2B
You might need to recompile CppUTest if your compiler complains. Open up the
solution file in the cpputest root director and build it or run the make file.

### Step 3
```
git clone https://github.com/google/angle.git
```

### Step 4
Add the "/.../Workspace/cpputest/include", and "/.../Workspace/angle/include" to
your project's "Additional include directories" and add
"/.../cpputest/lib/cpputest.lib" to the linker input.

### Step 5
Copy "/.../Source/\_/assembly_settings.hpp" into your source code root for your
project and modify the assembly settings to suit your needs using the
instructions in the file.

# Step 6
Once you've gotten your project setup, please check out the [Example projects]
(https://github.com/Kabuki-Toolkit/Kabuki-Theater/tree/master/Examples).

## Development
Whatever questions you have other people no doubt will also have. Please see and
modify the [[FAQ]].
