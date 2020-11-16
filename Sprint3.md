# Sprint Three Project Report
## Main tasks accomplished
* created architectural model of the entire system after obtaining team consensus
* Initialized a Vue.JS setup in the project
* Created more than ten HTML pages for the website frontend
* Linked all those pages to the backend developed in Sprint 2
* Deployed website to Heroku at https://project-group-13-frontend.herokuapp.com/

## Main design decisions
* use Vue.JS since the tutorials are approachable. Although one team member has significant expertise with React, Vue is easier to learn for most members
* use a simple cookie storing the username for credential verification. Although other methods for credential verification exists, it is not as convenient as a simple cookie. We can always increase the complexity of the cookie later on. 
* Use reusable components (such as Navbar) across different pages to ensure uniform appearance. 
## Efforts Table
| Name             | Contribution                                                                                                        | Hours |
|------------------|---------------------------------------------------------------------------------------------------------------------|-------|
| Matthias Arabian | Login page and cookie handling,  Create account page, Deploy to Heroku,     View Cart;                        |  36  |
| Cesar Arnouk     | Checkout Page, Order page                                           |  30 |
| David Deng       | Public User page, Edit Profile page, Upload Artwork page with Firebase storage, and edit artwork page. Project Report maintenance | 36  |
| Jake Pogharian   | Created Search bar functionality;   Categories page; Deploy to Heroku       |30 |
| Ibrahim Taseer   | Architectural Model Document draft; Home page; Nav Bar; Image Display components; significant frontend styling work; Categories                        | 32 |
# Condensed Meeting Minutes
*All meetings are virtual for this sprint. Work sessions where no notable decisions are made are not shown.*
## Meeting 1
**Attendees**: Matthias Arabian, Cesar Arnouk, David Deng, Jake Pogharian, Ibrahim Taseer
#### Date: November 7th, 2020
#### Time: 6:00PM to 7:30PM
#### Minutes
* Discussed Processes of making a web application. Ibrahim shared his experience
* Created a list of all the pages we need from the requirement document
* Decided to create wireframe for each of them
* Decided to meet the next day
* Raised the question of whether React or Vue should be used

## Meeting 2
**Attendees**: Matthias Arabian, Cesar Arnouk,  Jake Pogharian, Ibrahim Taseer
#### Date: November 8th, 2020
#### Time: 6:00PM to 7:00PM
#### Minutes
* Everyone presented his version of the wireframe (UI-mockup of page)
* Decided to use Vue
* Ibrahim presented the colour scheme of green and white. The majority approved. 

## Meeting 3
**Attendees**: Matthias Arabian, Cesar Arnouk, Jake Pogharian, Ibrahim Taseer, David Deng
#### Date: November 11th, 2020
#### Time: 9:30AM to 10:30AM
#### Minutes
* Assigned Github issues and pages: Matthias will work on login/signup. 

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







