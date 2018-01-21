**Rough Draft**

# 1 Introduction

Kabuki Toolkit (KT) is a modern cross-platform software and firmware toolkit with Embedded C++1x core for making intelligent connected devices. KT is a compliant implementation of the [Script Specification](https://github.com/kabuki-starship/kabuki-toolkit/wiki/Script-Specification-RFC). This document is intended to be viewed online, is hosted at [https://github.com/kabuki-starship/kabuki-toolkit/wiki/Kabuki-Sloth-Engineered-Software-Analysis](https://github.com/kabuki-starship/kabuki-toolkit/wiki/Kabuki-Sloth-Engineered-Software-Analysis), and wherever possible contains web links to related information that will be excluded in a paper copy of this document.

## 1.1 Content Table

1. [Introduction](#1-introduction)
    1. [Content Table](#11-content-table)
    2. [System Purpose](#12-system-purpose)
    3. [System](#13-system-scope)
    4. [Mission and Vision](#14-mission-and-vision)
    5. [External Definitions](#15-external-definitions)
    6. [References](#16-references)
2. [Current System](#2-current-system)
3. [Proposed System](#3-proposed-system)
    1. [Overview](#)
    2. [Functional requirements](#32-functional-requirements)
    3. [Nonfunctional requirements](#33-nonfunctional-requirements)
        1. [Usability](#33a-usability)
        2. [Reliability](#33b-reliability)
        3. [Performance](#33c-performance)
        4. [Supportability](#33d-supportability)
        5. [Implementation](#33e-implementation)
        6. [Interface](#33f-interface)
        7. [Packaging](#33g-packaging)
        8. [Legal](#33h-legal)
    4. [System models](#4-system-models)
        1. [Scenarios](#41-scenarios)
        2. [Use case model](#42-use-case-models)
        3. [Object model](#42-object-models)
        4. [Dynamic model](#44-dynamic-models)
        5. [Mock-ups](#45-mock-ups)
4. [Glossary](#4-glossary)

## 1.2 System Purpose

The purpose of Kabuki Sloth is to automate the process of downloading and refactoring source code to comply with common popular conventions like Google C++ Style Guide. The substantial pain that Sloth provides customers solutions to are the same problem it solves for KT. KT a C++ SDK that is composed of multiple open-source API, each having a different coding convention, directory structure, and frequently get updated. This presents a substantial barrier to integrate libraries in a common style and directory structure. Because each API is so different, each SDK must have its own custom script.

## 1.3 System Scope

The scope of Kabuki Casino is defined by having a working version of Script over TCP, kabuki.data, kabuki.id, and kabuki.cards modules. Please see [https://github.com/kabuki-starship/kabuki-toolkit](https://github.com/kabuki-starship/kabuki-toolkit) for details.

## 1.4 Mission and Vision

The mission of Kabuki Casino is to provide an engineered software demo for the Kabuki Toolkit that provides user management, cookies, login, redundant data backup, client need-to-know proxies, an online store, and Datagram Transport Layer Security (DTLS). The success of Kabuki Casino is defined by having a working client and Server apps. The vision is that we are able to provide an open-source product that interfaces with a closed-source server that allows for profits to be made off of open-source software leveraging branding tied to their website that can't easily be cloned as opposed to only using closed-source software.

## 1.5 Definitions

Requirements are linked to specifications using #Hashtag format, where Hashtags use UppercaseCamel or snake_case formatting. All multi-word definitions are also spelled in UppercaseCamel

|            Key | Description |
|---------------:|:------------|
| EmbeddedSystem | A device with a resource-constrained microprocessor (i.e. has very little memory).|
|    EmbeddedC++ | A dialect of C++ for use on embedded systems.|
|          C++1x | Refers to C++ language versions C++11, C++ 14, and C++17, though only C++11 is currently in use.|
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
|          sloth | The act of snagging all the code and making it the way you like it.|

## 1.6 References

* Script Specification RFC - [https://github.com/kabuki-starship/kabuki-toolkit/wiki/Script-Specification-RFC](https://github.com/kabuki-starship/kabuki-toolkit/wiki/Script-Specification-RFC)

# 2 Current System

The current system is an alpha version of the [Kabuki Toolkit](https://github.com/kabuki-starship/kabuki-toolkit).

# 3 Proposed System

The proposed system is a Script Console App that takes a filename for a Script file that includes an individual Script file for each slothed source repository. Script is used to map existing third-party utilities in the Kabuki Toolkit to the Script Console. The Sloth shall modify the directory structure of the copy, update file references, and format the source code to popular or user-customizable formats. Sloth shall then generate an automated build script and projects for popular IDEs. After an API has been slothed, Sloth shall check for source code updates using the originally downloaded source code repository by checking for repository updates. If an updated is detected, sloth shall then run the sloth script again to provide an automatically updated API with new build scripts and ready-to-go IDE projects formatted just the way you like it. If users wish to change the source code format from one format to another, an automated process shall be used to convert from one format to another using an intermediary format that takes less time to convert.

## 3.1 Overview



## 3.2 Functional Requirements



## 3.3 Nonfunctional Requirements

### 3.3.a Usability

1. Users shall be able to use the system without an account.

### 3.3.b Reliability

1. The system shall ensure that files were reliably downloaded.

### 3.3.c Performance

1. KT software shall be able to slot source code API in parallel.

### 3.3.d Supportability

1. Kabuki Starship shall provide end-user support in the form of an automated system for reporting bugs.

### 3.3.e. Implementation

1. Slot shall be implemented using any generic Operating System console and the internet.

### 3.3.f Operation

1. Sloth shall operate in a non-destructive manner by making a copy of the third-party APIs on the local system before modifying the copy.

2. Slot shall operate without interruption while the slothing process is being performed.

### 3.3.g Legal

1. All toolkit contents shall be licensed under an Apache 2.0 Compatible License so that that the developers may use the toolkit royalty free (#business).

## 3.4 System Models



## 3.4.a Scenarios

#### Scenario

##### Participating Actor Instances

1. actor_1:ActorClass1
2. actor_2:ActorClass2
2. ...
2. actor_N:ActorClassN

##### Flow of Events

3. Episode 1.
4. Episode 2.
5. ...
6. Episode N.

#### Scenario: ScenarioName

##### Participating Actor Instances

1. actor_1:ActorClass1
2. actor_2:ActorClass2
2. ...
2. actor_N:ActorClassN

##### Flow of Events

3. Episode 1.
4. Episode 2.
5. ...
6. Episode N.


## 3.4.b Use Case Model

#### UseCaseAddNewApi

#### Entry Condition

1. A Developer needs to add a new API to their SDK.

#### Flow of Events

* 1. The Developer opens the Script Console.
    * 2. Script Console prints intro message.
* 3. The Developer opens the config file for the Project that looks like

```
/*                    +-------- Operation "UI2" pushes 
                      |  +---- Initial value of 0.
                      |  |  +- No funciton name before 64 means Operation ""
                      |  |  |        +-- 64 * 1024 = 64KB
                      |  |  |        |
                      v  v  v        v   */
let project = +DIC4 (UI2 { 64 * 1024 }, 16) {
    +=DIC4 "aiml" *UI2 { + 2, + 1024 }{
        +STX "repo" 23 "https://www.example.com"
    }
    +DIC4 "aiml" *UI2 { + 2, + 1024 }{
        
    }
}
```

#### Exit condition

#### Quantity Requirements

* What are the min and max bounds?

#### Use Case: UseCaseManageInventory

#### Entry Condition

1. Who initiated the use case?

#### Flow of Events

2. What are the flow of events?

#### Exit condition

#### Quantity Requirements

* What are the min and max bounds?

#### Use Case: UseCaseShopRegistration

#### Entry Condition

1. Who initiated the use case?

#### Flow of Events

2. What are the flow of events?

#### Exit condition

#### Quantity Requirements

* What are the min and max bounds?

#### Use Case: UseCaseShopPurchase

#### Entry Condition

1. Who initiated the use case?

#### Flow of Events

2. What are the flow of events?

#### Exit condition

#### Quantity Requirements

* What are the min and max bounds?

#### Use Case: UseCaseShopRefund

#### Entry Condition

1. Who initiated the use case?

#### Flow of Events

2. What are the flow of events?

#### Exit condition

#### Quantity Requirements

* What are the min and max bounds?

### Store



## 3.4.c Object Model



## 3.4.d Dynamic Model



## 3.4.e Mock-ups



# 4 Glossary


