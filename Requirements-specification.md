
## Scarabeus-software requirements specification

Document version 0.1.

### Material classification

Public

### Permissions

Document owners, individuals given permissions to the document.

## Table of contents

* [1 Preface](requirements-specification#1-preface)

* [2 Service and customers](requirements-specification#2-service-and-customers)

* [3 Features](requirements-specification#3-features)
 
* [4 Use cases](requirements-specification#4-use-cases)

* [5 Risks & requirements](requirements-specification#5-risks--requirements)

* [6 User interface prototype](requirements-specification#6-user-interface-prototype)

* [7 Pre-testing plan based on risks](requirements-specification#7-pre-testing-plan-based-on-risks)

* [8 Publication plan and prioritization](requirements-specification#8-publication-plan-and-prioritization)

## 1 Preface

### 1.1 Description

This document describes System project course's task. On this course project group will develope medicinal education game for Health care students. The client wants the product to have both pharmaceutical arithmetics and medicine identification. The product should be able to be used in everyday studies as well as practising for exercises. The product should have, for example, quizzes or practise exams. Medicine identification should comprehend proper medicine dosage, side effects and how the medicine effects, as in for which symptoms it is given. An user should be able to register and view their profile where their success with the quizzes and practise exams should be visible. Their profile should also have options to edit their information or change password or email.

### 1.2 Client

Kuokkanen Niilo, Senior Lecturer, School of Health and Social Studies

niilo.kuokkanen@jamk.fi

Rahunen Eila, Senior Lecturer, School of Health and Social Studies

eila.rahunen@jamk.fi

### 1.3 Supplier

JAMK ICT students
  
### 1.4 Schedule

| Task| Starts| Ends| Severity|
|:-----:|:-----:|:-----:|:-----:|:-----:|
| First Client meeting | 27.1.2016 | 27.1.2016 | P1 |
| Presentation of the MockUp | 15.2.2016 | 15.2.2016 | P1 |
| Documentation prereview | 17.2.2016 | 17.2.2016 | P1 |
| Signing the Project contract | 22.2.2016 | 22.2.2016 | P1 |

## 2 Service and customers

### 2.1 Stakeholders

  * Clients (Niilo Kuokkanen, Eila Rahunen)
  * Financier (JAMK)
  * Student developers (Janne Hakala, Samuli Rasmus, Teemu Tuomela, Vesa Kivistö)
  * End users
  * Competitor
  * Bad man
 
### 2.2 Stakeholder map

![](http://student.labranet.jamk.fi/~H9073/ohjelmistoprojekti/stakeholdermap_picture.png)

### 2.3 General Customer Journey

![](http://student.labranet.jamk.fi/~H9073/ohjelmistoprojekti/customer_journey.png)

### 2.4 Customer Profiles

  * Customer 1: Brittany, 20,  a first-year student. Studies more common medicines and takes easier tests.

  * Customer 2: Matt, 23, a third-year student. Studies less common medicines and takes harder tests.

  * Customer 3: Sharon, 25, a graduated student. Mostly rehearsing.

### 2.5 Service Domain areas

The client wants the product to work on as many environments as possible. The product should work at least on the most popular internet browsers as well as on mobile devices. The client gave somewhat free will to implement the product in the way as the project team sees the best.

The user needs to register to the service. Registration works as an authentication. After registration the user can check and modify their personal info and also see overall statistics regarding medication quiz results. The user can also view the info of a particular medicine. All medicine data is stored in a database.

## 3 Features

### 3.1 Feature 1: Basic

  * Information of the drugs will be viewed from the database
  * Database and easy to access
  * Registration to application (user accounts)

### 3.2 Feature 2: Definition

  * Drug identification
  * Approximately one hundred predefined most common drugs
  * Drug's form can variate and be similar to other drugs -> only the from identification will not be a valid method
  * Dosage as part of the identification

### 3.4 Feature 3: Drugs

  * Classification of the drugs
  * Painkillers, antibiotics, heart disease medicines and most common drugs

### 3.5 Feature 4: In practice

  * Practicing for exams and tents as well as in everyday studies
  * Pharmaceutical arithmetic and medicine identification exercises
  * Stats and response given by the game
  * Crucial will be the drug agent identification, dosages and the side-effects

### 3.6 Feature 5: Additional

  * Limiting based on study module's topic
  * Possibility to expand topics based on the user experience
  * Giving ability to teachers to consider students results 


## 4 Use cases

### 4.1 Registration

![](http://student.labranet.jamk.fi/~H9073/ohjelmistoprojekti/usecase_register_picture.png)

### 4.2 Changing the password

![](http://student.labranet.jamk.fi/~H9073/ohjelmistoprojekti/usecase_password_picture.png)

### 4.3 Game logic

![](http://student.labranet.jamk.fi/~H3298/game_logic.png)

## 5 Risks & requirements

### 5.1 Risk management plan

   * [Risk management plan](https://github.com/jannehakala/catastrophic_games/wiki/risk-management-plan)

### 5.2 Technical Requirements
| Requirement ID | Description | Type | Responsibility | Severity|
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|FR001| The service must work on as many browsers as possible | Technical | Everyone | P1 |
|FR002| Mobile support | Technical | Everyone | P1 |

* P1 = The most severe, P3 = Essential, P5 = Trivial, implemented only if there is extra time and the feature is actually needed.

### 5.3 Functional Requirements

| Requirement ID | Description | Type | Responsibility | Severity |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|IFR001| The user can register to the service | Functional | Everyone | P1 |
|IFR002| The user can change their account password if needed | Functional |  Everyone | P3 |
|IFR003| The user can delete their account and all stored information | Functional | Everyone | P3 |

* P1 = The most severe, P3 = Essential, P5 = Trivial, implemented only if there is extra time and the feature is actually needed.

### 5.4 Non-Functional Requirements

|Requirement ID|Description|Type|Responsibility|Severity|
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201|The service must be scalable to 1000 simultaneous users|Scalability|Everyone| P1 |
|VAL0202|The service must be available during working hours(8 - 16)|Stability|Everyone| P1 |
|VAL0203|User information must be encrypted|Security|Everyone|P5|

* P1 = The most severe, P3 = Essential, P5 = Trivial, implemented only if there is extra time and the feature is actually needed.

## 6 User interface prototype


### 6.1 Prototype introduction

[Mockup](https://www.fluidui.com/editor/live/preview/p_1pqNTUq62W9h3V2dAdNopOvsKvT0GFTW.1455532149477)


### 6.2 Service/software architecture

  * Project will be developed by using PHP, MySQL and executed with Heroku -services. Maybe we will also use some other languages
  * Project will be carried out by using Sprints
  * Actual development, production and testing will be obviously problem parts



### 6.3 Class proposal

  * Log in/Sign in class
  * User class
  * Menu class
  * Game class
  
### 6.4 Class Diagram

![](http://student.labranet.jamk.fi/~H3298/classDiagram.png)

### 6.5 Sequence Diagram

![](http://student.labranet.jamk.fi/~H9073/ohjelmistoprojekti/sequence_diagram.png)

### 6.6 Deployment diagram

![](http://student.labranet.jamk.fi/~H8705/systemproject/deplomentdiagram.png)


## 7 Pre-testing plan based on risks

### 7.1 Identified risks and test targets

  * Product is not available on time -> timetable
  * End-user/Client insists for new requirements -> changing and testing 
  * Team members do not work together efficiently 
  * Team member decides to quit the project
  * All data for the game suddenly lost
  * Amount of paperwork results in slower progress than expected


## 8 Publication plan and prioritization

![](http://student.labranet.jamk.fi/~H9073/ohjelmistoprojekti/roadmap.png)

  * Forming project group - January P1
  * Merging together with the group - January P3
  * Writing first documents on GitHub P1
  * MockUp presentation to client and feedback - February P1
  * Finishing the documents and signing the project contract - February P1
  * Databases and UI - February 2016 P1
  * Actual work starts - March 2016 P1
  * First prototype testing - March 2016 P1
  * Fixes - March 2016 P3
  * Testing project and project release day - April 2016 P1

P1 = The most severe, P3 = Essential, P5 = Trivial, implemented only if there is extra time and the feature is actually needed.