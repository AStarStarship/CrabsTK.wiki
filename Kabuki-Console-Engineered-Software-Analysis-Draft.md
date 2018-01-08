# 1 Introduction

Kabuki Toolkit (KT) is a modern cross-platform software and firmware toolkit with Embedded C++1x core for making just about anything. KT is a compliant implementation of the [Script Protocol](https://github.com/kabuki-starship/kabuki-toolkit/wiki). This document contains the engineered software analysis for the Kabuki Console, a client-server-web app built with KT that contains every requirement of the [Script Specification](https://github.com/kabuki-starship/kabuki-toolkit/wiki/Script-Specification-RFC). This document is intended to be viewed online, is hosted at [https://github.com/kabuki-starship/kabuki-toolkit/wiki/Kabuki-Toolkit-Engineered-Software-Analysis](https://github.com/kabuki-starship/kabuki-toolkit/wiki/Kabuki-Casino-Engineered-Software-Analysis), and wherever possible contains web links to related information that will be excluded in a paper copy of this document.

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

The purpose of Kabuki Casino is the same as KT. KT is for the purpose of creating connected touchscreen widget plugins for audio-visual and IoT products in C++1x.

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

## 1.6 References

* Script Specification RFC - [https://github.com/kabuki-starship/kabuki-toolkit/wiki/Script-Specification-RFC](https://github.com/kabuki-starship/kabuki-toolkit/wiki/Script-Specification-RFC)

# 2 Current System

The current system is [Kabuki Starship Script API](https://github.com/kabuki-starship), a compliant implementation of the Script Protocol.

# 3 Proposed System

The proposed system is a multi-player casino application that has a cross-platform Kabuki Casino Client mobile app that works in a web browser, the Kabuki Casino Server with the console interface, kabuki.Data.Client and kabuki.data.Server, and kabuki.cards.Client and kabuki.cards.Server, and a modular interface for adding new games to the Casino.

## 3.1 Overview



## 3.2 Functional Requirements



## 3.3 Nonfunctional Requirements



### 3.3.a Usability

1. Users shall be able to use the system using a GuestAccount.
2. Users shall be able to use the system by logging in with a Handle or EmailAddress.

### 3.3.b Reliability

1. Crashes due to software bugs in Client shall not cause crashes on the Server.
2. Crashes due to software bugs on Server shall affect only users logged into that Server.
3. When a Game is interrupted because of a ServerCrash the games currently being played on that Server are the only games that may be affected.

### 3.3.c Performance

1. KT Server implementations shall perform responsively under server situations under heavy load.

### 3.3.d Supportability

1. ServerOperator "must be able to add new Games and new TournamentStyles. Such additions may require the system to be temporarily shut down and new modules (e.g., Java classes) to be added to the system. However, no modifications of the existing system should be required" (1).

### 3.3.e. Implementation

1. "All users should be able to access an Arena with a web browser supporting cookies, Javascript, and Java applets. Administration functions used by the operator are not available through the web" (1).

2. kabuki.cards.Server shall be able to run on almost any Linux server.

### 3.3.f Operation

1. "An Advertiser should not be able to spend more advertisement money than a fixed limit agreed beforehand with the Operator during the registration." (1)

### 3.3.g Legal

1. All toolkit contents shall be licensed under an Apache 2.0 Compatible License so that that the developers may use the toolkit royalty free (#business).

## 3.4 System Models



## 3.4.a Scenarios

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

#### Use Case: UseCaseManageEmployees

#### Entry Condition

1. The SystemAdmin needs sets up a kabuki::store server and needs to add himself and another employee to the EmployeeDatabase.

#### Flow of Events

2. SystemAdmin opens the console manager.
    1. 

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


