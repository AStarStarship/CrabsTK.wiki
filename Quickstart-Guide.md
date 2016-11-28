#Kabuki SDK Overview
The Kabuki SDK consists of a cross-platform API called the Kabuki Toolkit, the FreeI2P for performing remote procedure calls and inter-process communication, and mbedBunk.

## Kabuki Toolkit Modules
| Name    | Description |
|:-------:|:------------|
| _       | Core foundation.|
| _2D     | 2D geometry.|
| _3D     | 3D geometry.|
| _Data   | Data structures.|
| _Id     | Identification.|
| _Math   | Math.|
| _Search | Search.|
| _UI     | Abstract user interfaces.|

## Development Machine Setup
Kabuki SDK is organized using the following directory structure:

+ Workspace Root
  - boost
  - cpputest
  - FreeI2P
  - Kabuki-SDK

If you do not organize your workspace in this structure, you will have to manual relink the project include folders, but you are welcome to do so if it works for you. Right now, the primary dev environment in D:\Workspace, but we need to make that drive agnostic.

### Git Repos Setup Script

```
cd d:\Workspace
git pull https://github.com/cpputest/cpputest.git
git pull https://github.com/Kabuki-Project/FreeI2P.git
git pull https://github.com/Kabuki-Project/Kabuki-SDK.git
```

## FreeI2P and mbedBunk
Kabuki SDK works cross-platform using FreeI2P and mbedBunk to abstract away the hardware. FreeI2P contains two configuration file named "FreeI2P-Config.h" and "System-Config.h".

# Creating a New Application
We are currently primarilly developing in Visual Studio 2015, but Eclipse support will come when we get more Eclipse users. You will want to install the cross-platform C++ options for VS2015.

## Step 1
Go into the KabukiSDK-Examples folder, and look for an example app that is similar to yours, and copy that folder into your workspace.

## Step 2
Open the Visual Studio solution file, right click on the Kabuki SDK example project, and click on the VC++ Directories. You will want to adjust the Include Directories to match where the headers exist on your development machine. Repeat process for addition projects in the solution.

## Step 3
Edit the <FreeI2P/System-Config.h> and <FreeI2P/FreeI2P-Config.h> files and follow the directions in those files.

## Step 4
Delete the code for the demo, and insert your code.

# Hungarian Notation and C++11 Aliases
32 and 64 bit handling is not done using C++ templates like most APIs in order to pass code accross assembly boundaries (@search "C++ DLL programming"). Code in the host application must be able to work on points, rectangles, and common data structures in OpenGLES/Angle shared libraries. The method we use for this is the much hated "Hungarian notation", only it doesn't suck with C++11.

Hungarian notation is where rather than using a template, the underlying data type is marked with _i, _f, _s, etc for the types int, float, short, etc respectively.

|   Name   | Description |
|:--------:|:------------|
|    _i    | Singed integer. |
|    _l    | 64-bit signed integer. |
|    _f    | 32-bit floating point. |
|    _d    | 64-bit floating point. |

## C++ Example
```
#include <_2D/Point.h>
using  Point = _2D::Point_f;   //< Creates a C++11 alias, which is like a typedef that works with namespaces.
Point p (1, 2);                //< Now the Hungarian notation goes away and Point can use a word-sized type!
```

