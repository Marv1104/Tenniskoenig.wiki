# Tenniskönig

Version \<1.0\>

Revision History

| **Date**      | **Version** | **Description** | **Author** |
|---------------|-------------|-----------------|------------|
| \<dd/mmm/yy\> | \<x.x\>     | \<details\>     | \<name\>   |
|               |             |                 |            |
|               |             |                 |            |
|               |             |                 |            |

Table of Contents

1. Introduction 4

1.1 Purpose 4

1.2 Scope 4

1.3 Definitions, Acronyms, and Abbreviations 4

1.4 References 4

1.5 Overview 4

2. Overall Description 4

3. Specific Requirements 5

*3.1* Functionality - Website 5

*3.2* Usability 5

3.3 Reliability 5

3.4 Performance 5

3.5 Supportability 5

3.6 Design Constraints 5

3.7 On-line User Documentation and Help System Requirements 5

3.8 Purchased Components 5

3.9 Interfaces 5

3.9.1 User Interfaces 5

3.9.2 Hardware Interfaces 5

3.9.3 Software Interfaces 5

3.9.4 Communications Interfaces 5

3.10 Licensing Requirements 6

3.11 Legal, Copyright, and Other Notices 6

3.12 Applicable Standards 6

4. Supporting Information 6

Introduction
============

Purpose
-------

>   The purpose of this document is to provide a general overview and a detailed
>   description of the Tenniskönig project. In order of achieving this, it
>   explains the general vision or rather the purpose and all the features of
>   the product. This document offers insights into the system, its interfaces
>   and the constraints of the product.

Scope
-----

>   This document is designed for internal use only and will outline the
>   development process of the project. An overview of the features and modules
>   of the product are documented in the use case diagram (Overall Description).

Definitions, Acronyms, and Abbreviations
----------------------------------------

References
----------

| Blog   | <https://tenniskoenig.blogspot.com/>       |
|--------|--------------------------------------------|
| GitHub | <https://github.com/Marv1104/Tenniskoenig> |

Overview
--------

>   The following chapters contain our vision and perspective in the Overall
>   Description based on the use case diagram as well as more detailed software
>   requirements.

Overall Description
===================

>   The Website is developed for a tennis-club. The kids can insert their games,
>   than they get points. At the moment the kids write their games in tables and
>   somebody must calculate the highscore-table. This table should be built
>   automatically and every visitor of the website could see it. The rules for
>   the competition are given by the tennis-club. If somebody write down an
>   incorrect game, the result is a downgrade of his points. So the website need
>   an admin which have the right to give those downgrade.

>   (Viele Fehler… das ist ungefähr was ich hier schreiben würde. Nochmals
>   Prüfen bitte.)

>   Product perspective

>   (Hier vllt das komische Schaubild)

>   Product functions

>   (Die funktionen wie wir sie nach einander implementieren wollen)

>   Technologies

>   IDE: IntellijID

>   Version-Control: GitHub

>   Projekt-Management(kein besseres wort gefunden): Jira

>   User characteristics

>   The user must be a children under the age of ?? And must be a member of the
>   tennis-club.

Specific Requirements 
======================

Functionality - Website
-----------------------

-   Entry score

-   Score overview

-   Edit scores (Admins)

-   Register player

-   Instruction (?)

Usability 
----------

>   The user should know how to use a website. No additional requirements are
>   needed as the website is more self-explanatory.

Reliability 
------------

Performance
-----------

Supportability
--------------

Design Constraints
------------------

On-line User Documentation and Help System Requirements
-------------------------------------------------------

*As the whole website will be built in an intuitive design, it should be
self-explanatory. But if there are any question we will have an separate blog
where users can find information.*

Purchased Components
--------------------

(n/a)

Interfaces
----------

### User Interfaces

-   *Dashboard, (startpage) shows each player all his matches*

-   *Admin-Dashboard, for Admins to edit all matches*

-   *CreateMatch, to create a new match*

-   *Profilsite, to manage your profile*

-   Information shows the current high score list and the official rules

-   Registration, to create a new account

### Hardware Interfaces

(tbd)

### Software Interfaces

The Tenniskönig website should run on all modern browser on computers and mobile
phones.

### Communications Interfaces

The client will connect to the server over HTTPS (port 443) or HTTP (port 80).
As the server will only be reachable locally there shouldn't be a security issue
with the unencrypted connection over HTTP.

Licensing Requirements
----------------------

(tbd)

Legal, Copyright, and Other Notices
-----------------------------------

>   The "WGPlaner" team will not take any responsibility for incorrect bills or
>   lost data. The "WGPlaner" logo may only be used for the official "WGPlaner"
>   android application.

Applicable Standards
--------------------

>   The following Clean Code standards are going to be applied to the code as
>   far as possible:

1.  Follow a consistent coding standard ([Google Java Style
    Guide](https://google.github.io/styleguide/javaguide.html))

2.  Name variables and methods properly, long names are allowed

3.  Comments used to navigate through the code but not polluting it

4.  No hard-coded strings

5.  Design patterns integration

6.  Each method does one thing and does it well

7.  No premature optimization

>   If you need more information about the golden rules of clean code, follow
>   this link: <http://shhetri.github.io/clean-code/#/>

Supporting Information
======================
