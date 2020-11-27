# Sprint Four Project Report

## DELIVERABLE 4


## Main tasks accomplished
* Created Domain Model and Generated Code
* Implemented a persistence layer using a Postgres database.
* Used the ORM technology Hibernate to map objects to database concepts.
* Tested the implemented persistence layer using JUnit
* Configured system to run with Spring Boot, Gradle, Travis CI, and Heroku
* Set up initial GitHub Wiki and project backlog

<br><br>
## Main decisions taken
* Created Domain Model and Generated Code
* Implemented a persistence layer using a Postgres database.
* Used the ORM technology Hibernate to map objects to database concepts.
* Tested the implemented persistence layer using JUnit
* Configured system to run with Spring Boot, Gradle, Travis CI, and Heroku
* Set up initial GitHub Wiki and project backlog
## Efforts Table
| Name             | Contribution                                                                                                        | Hours |
|------------------|---------------------------------------------------------------------------------------------------------------------|-------|
| Matthias Arabian | Implement and test Persistence Layer for Cart class  and Order class; Set up UML Lab                                |  29  |
| Cesar Arnouk     | Implement and test Persistence Layer  for User class; Set Up Travis CI                                              |  28 |
| David Deng       | Implement and test Persistence Layer for  Payment class; document domain model design decisions; Create GitHub Wiki | 24  |
| Jake Pogharian   | Implement and test Persistence Layer for Artwork  class; Test Address class; Set up Gradle and Spring Boot          |31 |
| Ibrahim Taseer   | Implement and test Persistence Layer for  Shipment class, Create use case diagrams                                  | 25 |
# Condensed Meeting Minutes
*All meetings are virtual for this sprint. Work sessions where no notable decisions are made are not shown.*
## Meeting 1
**Attendees**: Matthias Arabian, Cesar Arnouk, David Deng, Jake Pogharian, Ibrahim Taseer
#### Date: September 29th, 2020
#### Time: 9:00PM to 10:00PM
#### Minutes
* Determined the project scope by creating a Google Doc with the [Project Requirement](Requirements)
* Went through the project document and deliverable 1 instruction together as a team
* Agreed that domain models must be finalized as a team before assigning issues
* Asked every member to present a suggestion domain model for the next meeting


## Meeting 2
**Attendees**: Matthias Arabian, Cesar Arnouk, David Deng, Jake Pogharian, Ibrahim Taseer
#### Date: October 1st, 2020
#### Time: 9:30PM to 11:00PM
#### Minutes
* Everyone presented his version of the domain model
* Drafted a final domain model, basing mostly on the one presented by Cesar Arnouk
* Made [key design decisions](Domain_Model)
* Agreed to incorporate the domain model into UML Lab the next day

## Meeting 3
**Attendees**: Matthias Arabian, Cesar Arnouk, Jake Pogharian, Ibrahim Taseer
#### Date: October 1st, 2020
#### Time: 9:30PM to 10:30PM
#### Minutes
* Decided that basic configuration must be set up before further assignment of tasks
    - Jake: Set up Spring Boot and Gradle Project
    - Matthias: Set up UML Lab
    - Cesar: Set up Travis CI

## Meeting 4
**Attendees**: Matthias Arabian, Cesar Arnouk, David Deng, Jake Pogharian, Ibrahim Taseer
#### Date: October 5th, 2020
#### Time: 4:00PM to 12:30AM
#### Minutes
* Decided that the Artist class, Admin class, and Customer class will all be replaced by a single User class
* Assigned tasks as follows:
    - Matthias: Implement and test Persistence Layer for Cart class and Order class
    - Cesar: Implement and test Persistence Layer for User class, general debug
    - David: Implement and test Persistence Layer for Payment class, document domain model design decisions
    - Jake: Implement and test Persistence Layer for Artwork class, Test Address class
    - Ibrahim: Implement and test Persistence Layer for Shipment class, Create use case diagrams
* Decided that we will all work on the same branch, since the classes are interdependent
* Approved the final domain model

## Meeting 5
**Attendees**: Matthias Arabian, Cesar Arnouk, David Deng, Jake Pogharian, Ibrahim Taseer
#### Date: October 9th, 2020
#### Time: 4:00PM to 5:30PM
#### Minutes
* Approved the code and the documentation for submission







