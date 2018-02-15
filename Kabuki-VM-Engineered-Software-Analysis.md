**Incomplete Draft.**

# 1 Introduction

Kabuki Virtual Machine (KVM) is a compliant [SCRIPT Specification](https://github.com/kabuki-starship/script/wiki/SCRIPT-Specification-RFC) constructed from the Kabuki Toolkit (KT). Current work is occurring on the Chinese Room Abstract Stack Machine (Crabs), which is a light-weight VM you build into your app that allows you to remotely control. @see [SCRIPT Specification](https://github.com/kabuki-starship/script/wiki/SCRIPT-Specification-RFC)This document is intended to be viewed online, is hosted at [https://github.com/kabuki-starship/kabuki-toolkit/wiki/Kabuki-VM-Engineered-Software-Analysis](https://github.com/kabuki-starship/kabuki-toolkit/wiki/Kabuki-VM-Engineered-Software-Analysis), and wherever possible contains web links to related information that will be excluded in a paper copy of this document.

Functionally of KVM is similar to JavaScript. Rooms are constructed that pass messages through slots in doors, faithful to [John Searle's famous Chinese Rooms Thought Experiment](https://en.wikipedia.org/wiki/Chinese_room). These Slots are ring buffer sockets that may be used to to network sockets.

VM created using the Kabuki Application Framework, which is then wrapped with Crabs Script, at which point the code is ready to run on distributed systems.

## 1.1 Content Table

1. [Introduction](#1-introduction)
    1. [Content Table](#11-content-table)
    2. [System Purpose](#12-system-purpose)
    3. [System](#13-system-scope)
    4. [Mission and Vision](#14-mission-and-vision)
    5. [Definitions](#15-definitions)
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



## 1.3 System Scope



## 1.4 Mission and Vision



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

* Script Specification RFC - [https://github.com/kabuki-starship/script/wiki/SCRIPT-Specification-RFC](https://github.com/kabuki-starship/script/wiki/SCRIPT-Specification-RFC)

# 2 Current System

The current system is an alpha version of the [Kabuki Toolkit](https://github.com/kabuki-starship/kabuki-toolkit).

# 3 Proposed System



## 3.1 Overview



## 3.2 Functional Requirements



## 3.3 Nonfunctional Requirements

### 3.3.a Usability

1. Users shall be able to use the system without an account.

### 3.3.b Reliability

1. The system shall ensure that files were reliably downloaded.

### 3.3.c Performance

1. KVM software shall be able to slot source code API in parallel.

### 3.3.d Supportability

1. Kabuki Starship shall provide end-user support in the form of an automated system for reporting bugs.

### 3.3.e. Implementation

1. Slot shall be implemented using any generic Operating System console and the internet.

### 3.3.f Operation

1. KVM shall operate...

2. KVM shall operate...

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

1. A Developer needs to add a new module to the KVM.

#### Flow of Events

* 1. The Developer opens the Script Console.
    * 2. Script Console prints intro message.
* 3. The Developer opens the config file for the Project that looks like

```
/*               +-------- Operation "+=DIC4" creates a 32-bit dictionary and 
                 |         pushes it onto the stack.
                 |     +-- 64 * 1024 = 64KB
                 |     |        +-- Maximum of 
                 |     |        |
                 v     v        v   */
let project = +=DIC4<64 * 1024, 16> {
    +=DIC4 aiml<1024, 2> {
        +=STR repo 23 "https://www.example.com"
    }
    +=DIC4 aiml<1024, 3> {
        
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


