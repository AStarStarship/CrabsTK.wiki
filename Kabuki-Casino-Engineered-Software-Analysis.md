# 1. Introduction

Kabuki Toolkit (KT) is a modern cross-platform software and firmware toolkit with Embedded C++1x core for making just about anything. KT is a compliant implementation of the [Script Protocol](https://github.com/kabuki-starship/kabuki-toolkit/wiki). This document contains the engineered software analysis for the Kabuki Casino client-server app built in KT. that contains everything you need to know to get started with KT and Script. This document is intended to be viewed online at [https://github.com/kabuki-starship/kabuki-toolkit/wiki/Kabuki-Toolkit-Engineered-Software-Analysis](https://github.com/kabuki-starship/kabuki-toolkit/wiki/Kabuki-Toolkit-Engineered-Software-Analysis) and wherever possible contains web links to related information that will be excluded in a paper copy of this document.

## A. Table of Content

1. Introduction
    1. Table of Content.
    2. Purpose of the system
    3. Scope of the system
    4. Objectives and success criteria of the project
    5. Definitions, acronyms, and abbreviations
    6. References
2. Current System
3. Proposed system
    1. Overview
    2. Functional requirements
    3. Nonfunctional requirements
        1. Usability
        2. Reliability
        3. Performance
        4. Supportability
        5. Implementation
        6. Interface
        7. Packaging
        8. Legal
    4. System models
        1. Scenarios
        2. Use Case Model
        3. Object Model
        4. Dynamic Model
        5. User interface—navigational paths and screen mock-ups
4. Glossary

## 1.2: Purpose of the system

KT is engineered to make C++ competitive with Python for web programming and to provide a free commercial-friendly C++ SDK for making touchscreen widget plugins for audio-visual and IoT products.

## 1.3: Scope of the system

KT is for making software and hardware products.

## 1.4: Objectives and Success Criteria

The objective of KT is to provide a free commercial-friendly royalty-free world-class modern C++ SDK based on an Embedded C++ 1x core. The success of KT is defined by the number of systems KT is implemented on. KT is designed to run faster with less memory 

## 1.5: Definitions, Acronyms, and Abbreviations

Requirements are linked to specifications using #Hashtag format, where Hashtags use UppercaseCamel or snake_case formatting. All multi-word definitions are also spelled in UppercaseCamel

|    Object Class| Description |
|---------------:|:------------|
| EmbeddedSystem | A device with a resource-constrained microprocessor (i.e. has very little memory).|
|    EmbeddedC++ | A dialect of C++ for use on embedded systems.|
|          C++1x | Refers to C++ language versions C++11, C++ 14, and C++17.|
|            Nil | Nothing/null, or the number zero.|
|          Token | A group of characters without any spaces or nil chars between them.|
| UppercaseCamel | Token composed of multiple words each starting with a capital letter.|
|     snake_case | Token composed of multiple words all in lowercase separated by underscores.|
|            UTF | [Unicode Text Format](https://en.wikipedia.org/wiki/UTF).|
|         Script | [Searle's Chinese Room, Interprocess, and Telemetry Protocol.|
|         Handle | A token with more than two and less than some given number of characters.|
|         Client | A kabuki.cards.Client object.|
|         Server | A kabuki.cards.Server object.|
|    ClientCrash | A hardware or software crash that occurs on the Server.|
|    ServerCrash | A hardware or software crash that occurs on the Client.|
| ServerOperator | An administrative operator of a Server.|
|   GuestAccount | An anonymous guest account that can be created by any app user.|
|   EmailAddress | An email address.|

## 1.6: References



# 2: Current System

Kabuki Toolkit currently contains a Script Compliant Implementation and tools for creating web apps.

# 3: Proposed system
## 3.1: Overview
## 3.2: Functional Requirements
## 3.3: Nonfunctional Requirements

###  3.3.a. Usability

1. Users shall be able to use the system using a GuestAccount.
2. Users shall be able to use the system by logging in with a Handle or EmailAddress.

### 3.3.b. Reliability

1. Crashes due to software bugs in Client shall not cause crashes on the Server.
2. Crashes due to software bugs on Server shall affect only users logged into that Server.
3. When a Game is interrupted because of a ServerCrash the games currently being played on that Server are the only games that may be affected.

### 3.3.c. Performance

1. KT Server implementations shall perform responsively under server situations under heavy load.

### 3.3.d Supportability

1. ServerOperator "must be able to add new Games and new TournamentStyles. Such additions may require the system to be temporarily shut down and new modules (e.g., Java classes) to be added to the system. However, no modifications of the existing system should be required" (1).

### e. Implementation

1. "All users should be able to access an Arena with a web browser supporting cookies, Javascript, and Java applets. Administration functions used by the operator are not available through the web" (1).

2. kabuki.cards.Server shall be able to run on almost any Linux server.

### f. Operation

1. "An Advertiser should not be able to spend more advertisement money than a fixed limit agreed beforehand with the Operator during the registration." (1)

### 3.3.g. Legal

1. All toolkit contents shall be licensed under an Apache 2.0 Compatible License so that that the developers may use the toolkit royalty free (#business).

## 3.4: System models
## 3.4.a: Scenarios
## 3.4.b: Use case model
## 3.4.c: Object model
## 3.4.d: Dynamic model
## 3.4.e: User interface—navigational paths and screen mock-ups
# 4: Glossary
