# Overview
Kabuki Theater is built on top of the Chinese Room and SFML. For right now, 
development of Kabuki Theater is done Visual Studio using [Symmetry Station]
(https://github.com/Kabuki-Toolkit/SymmetryStation). Please see the 
[Quick Start Guide](https://github.com/Kabuki-Toolkit/SymmetryStation/wiki/Quick-Start-Guide)
for setup instructions.

## Kabuki Theater Tree
```
root+ __: System
        + IO: Input-Ouput
            - Audio: Audio IO.
            - File: File IO.
            - Interprocess: Interprocess communication.
            + Serial: UART devices.
                -DMX: DMX lighting adapters.
                - MIDI: MIDI adapters.
        - Net: Networking.
        - Window : Rendering contexts.
    - _Audio: Audio utilities.
    - _G: Graphics library.
        - Vector: Vector Graphics..
    - _GUI: Graphical User Ineterface.
    + _HMI: Human-Machine Interface.
        - Buttons: HMI Buttons.
        - Devices: HMI devices.
    - _Id: Identification
    - _Math: Math
    + _Theater: Audio-Visual utilities.
        - DMX: DMX lighting controllers.
        - MIDI: MIDI controllers.
        - Mixer: Signal mixers.
```

## Setup
Right now the Visual Studio projects are mapped to "D:\Workspace" at the moment. Please feel free to remap the include and library directories to relative paths. It's a todo.

### Step 1
Download and install [Visual Studio 2017](https://www.visualstudio.com/) with
all of the C++ tools, and create folder "D:\Workspace".

### Step 2
```
cd d:\workspace
git clone https://github.com/cpputest/cpputest.git
```

### Step 3
```
git clone https://github.com/Kabuki-Toolkit/ChineseRoom.git
```

### Step 4
Add the "/.../cpputest/include" and "/.../ChineseRoom/Source" to your project's
"Additional include directories" and add "/.../cpputest/lib/cpputest.lib" to the
linker input.

### Step 3
Copy "/.../Source/AssemblySettings.hpp" into your source code root for your
project and modify the assembly settings to suit your needs.

### Step 5
Configure the Chinese Room assembly build using the "AssemblySettings.hpp" file.

# Demo Projects
Once you've gotten your project setup, please check out the
[Demo project](https://github.com/Kabuki-Toolkit/Kabuki-Theater/tree/master/Examples)
