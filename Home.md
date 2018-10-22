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

1. Introduction 

   1.1 Purpose 

   1.2 Scope 

   1.3 Definitions, Acronyms, and Abbreviations 

   1.4 References 

   1.5 Overview 

2. Overall Description 

3. Specific Requirements 

   3.1 Functionality - Website 

   3.2 Usability 

   3.3 Reliability 

   3.4 Performance 

   3.5 Supportability 

   3.6 Design Constraints 

   3.7 On-line User Documentation and Help System Requirements 

   3.8 Purchased Components 

   3.9 Interfaces 

   3.9.1 User Interfaces 

   3.9.2 Hardware Interfaces 

   3.9.3 Software Interfaces 

   3.9.4 Communications Interfaces 

   3.10 Licensing Requirements 

   3.11 Legal, Copyright, and Other Notices 

   3.12 Applicable Standards 

4. Supporting Information 


1 Introduction
============

1.1 Purpose
-------

The purpose of this document is to provide a general overview and a detailed
description of the Tenniskönig project. In order of achieving this, it
explains the general vision or rather the purpose and all the features of
the product. This document offers insights into the system, its interfaces
and the constraints of the product.

1.2 Scope
-----

This document is designed for internal use only and will outline the
development process of the project. An overview of the features and modules
of the product are documented in the use case diagram (Overall Description).

1.3 Definitions, Acronyms, and Abbreviations
----------------------------------------

1.4 References
----------

| Blog   | <https://tenniskoenig.blogspot.com/>       |
|--------|--------------------------------------------|
| GitHub | <https://github.com/Marv1104/Tenniskoenig> |

1.5 Overview
--------

The following chapters contain our vision and perspective in the Overall
Description based on the use case diagram as well as more detailed software
requirements.

2 Overall Description
===================

The Website is developed for a local tennis-club. The children can insert their games,
for each game they get points. At the end of the year the child how play the most tennis over the summer is honored. This should give the children an incentive to play more tennis. At the moment the kids write their games in tables and
the high score-table have to be calculated manually. With our we application this table should be built
automatically and so every visitor of the website could see it and no more paper and tables are need. The rules for
the competition are given by the tennis-club. If somebody write down an
incorrect game, the result is a downgrade of his points. So the website need
an admin which have the right to give those downgrade.

>   Product perspective

>   Product functions

![UseCaseDiagram](https://github.com/Marv1104/Tenniskoenig/blob/master/Use_Case_Diagramm.png)

####   Technologies

-   IDE: IntellijID

-   Version-Control: GitHub

-   Scrum-Board: Jira

####   User characteristics

The user must be a children under the age of 18 And must be a member of the
tennis-club.

3. Specific Requirements 
======================

3.1 Functionality - Website
-----------------------

-   Create match

-   Matches overview

-   Edit matches (Admins)

-   Register player

-   Instruction (?)

3.2 Usability 
----------

The user should know how to use a website. No additional requirements are
needed as the website is more self-explanatory.

3.3 Reliability 
------------

3.4 Performance
-----------

#### Response time
The response time of our web application should be as low as possible.

#### Capacity
The system should be capable to manage a minimum of 50 users. As the application will be only used locally the user are restricted by the members of the tennis club.

3.5 Supportability
--------------

In order to maintain supportability and readability of our code. We will follow the clean code standard as far as possible (see below).

In order to test language and platform versions, a continuous integration service is required which runs tests on combinations of platform and language versions.

3.6 Design Constraints
------------------

Our Web application should implement the MVC pattern.

3.7 On-line User Documentation and Help System Requirements
-------------------------------------------------------

As the whole website will be built in an intuitive design, it should be
self-explanatory. But if there are any question we will have an separate blog
where users can find information.

3.8 Purchased Components
--------------------

(n/a)

3.9 Interfaces
----------

### User Interfaces

-   Dashboard, (startpage) shows each player all his matches

-   Admin-Dashboard, for Admins to edit all matches

-   CreateMatch, to create a new match

-   Profilsite, to manage your profile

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

>   The "Tenniskönig" team will not take any responsibility for incorrect bills or
>   lost data. The "Tenniskönig" logo may only be used for the official "Tenniskönig"
>   web application.

Applicable Standards
--------------------

The following Clean Code standards are going to be applied to the code as
far as possible:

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
