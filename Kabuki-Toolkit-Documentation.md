# 1. Introduction

Kabuki Toolkit (KT) is a modern cross-platform software and firmware toolkit with Embedded-C++1x core for making just about anything. KT is a compliant implementation of the [Script Protocol](https://github.com/kabuki-starship/kabuki-toolkit/wiki). This document contains the engineering requirements analysis, specifications, design details, and Script compliance documentation for the Kabuki Cards app, a demo client-server app that contains everything you need to know to get started with KT and Script.

## A. Table of Content

1. Introduction
    A. Table of Content.
    B. Purpose of the system
    C. Scope of the system
    D. Objectives and success criteria of the project
    E. Definitions, acronyms, and abbreviations
    F. References
2. Current System
3. Kabuki Toolkit System
    A. System Overview
    B.         3.3 Nonfunctional Requirements
3. Proposed system
    A. Overview
    B. Functional requirements
    C. Nonfunctional requirements
        a. Usability
        b. Reliability
        c. Performance
        d. Supportability
        e. Implementation
        f. Interface
        g. Packaging
        h. Legal
    D. System models
        a. Scenarios
        b. Use case model
        c. Object model
        d. Dynamic model
        e. User interface—navigational paths and screen mock-ups
4. Glossary

# 2. Abstract Card Game
    
# 3. Server

# 4. Client

# 5. Conclusion

# 3. Kabuki Toolkit System

## A. System Overview
## B. Nonfunction Requirements


###  a. Usability

1. Example: Spectators must be able to access games in progress without prior registration and without prior knowledge of the Game. Reliability • Crashes due to software bugs in game components should interrupt at most one Tournament using the Game. The other Tournaments in progress should proceed normally.

2. Example: When a Tournament is interrupted because of a crash, its LeagueOwner should be able to restart the Tournament. At most, only the last move of each interrupted Match can be lost.

### c. Performance

1.Example: The system must support the kick-off of many parallel Tournaments (e.g., 10), each involving up to 64 Players and several hundreds of simultaneous Spectators.

2. Example: Players should be able to play matches via an analog modem. Supportability • The Operator must be able to add new Games and new TournamentStyles. Such additions may require the system to be temporarily shut down and new modules (e.g., Java classes) to be added to the system. However, no modifications of the existing system should be required.

### e. Implementation

1. Example: All users should be able to access an Arena with a web browser
supporting cookies, Javascript, and Java applets. Administration
functions used by the operator are not available through the web.

2. Example: ARENA should run on any Unix operating system (e.g., MacOS X, Linux, Solaris).

### f. Operation

1. Example: An Advertiser should not be able to spend more advertisement money than a fixed limit agreed beforehand with the Operator during the registration.

### g. Legal

1. Example: Offers to and replies from Advertisers require secure authentication, so that agreements can be built solely on their replies.

• Example: Advertisers should be able to cancel sponsorship agreements within a fixed period, as required by local laws.