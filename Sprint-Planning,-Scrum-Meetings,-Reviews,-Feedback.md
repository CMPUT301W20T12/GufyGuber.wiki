## Meeting Schedule
Two meetings per week; Tuesdays at 5:00 (in lab, meeting with Alexander) and Thursdays at 4:00 (CSC 2-62)
****
### Tuesday, February 25, 2020
**Purpose:** Progress check in from Project 2 and feedback on Project 2

**Length:** 15 minutes

* Progress completed since Project 2 submission (completed over reading week):
    * Set up Firestore project and added app to it
    * Started working on User registration
        * UI and firestore authorization

* Feedback from Alexander on Project 2 to address for Project 3:
    * US/UI:
        - [x] Format the rationale for US using agile practice of "So that..." statements
        - [ ] US 05.03.01 - as a driver notification of accepted ride offer not completely clear
        - [x] US 06 - have some kind of indicator/notification that the application is running in offline mode _(added project issue on this, but may not be implemented for phase 3 deadline)_
        - [x] How do I actually edit the profile?
    * OO/UML:
        - [x] Can a driver have more than one vehicle?
        - [x] Check multiplicities
        - [x] State explicitly that getters/setters not shown 

****

### Thursday, Febuary 27, 2020
**Purpose:** Planning 

**Length:** 40 minutes

**Points of Note**
* Clarification from Customer: Don't have a log in screen every time the app is opened. Remember the email on the device and log them in when the app opens 
* Trying to keep minAPI level low (currently at 16)

**Progress**
* Modeling finished for ride requests and time stuff
* Started modeling for User, Rider, Driver, and Vehicle classes 
* QR camera scanner working
* Geo-location working 

**Problems**
* Spent a lot of time trying to figure out unique username and log in credentials. Clarified this with customer (see note); will have to back track a bit to 
* Generating QR codes

**Plan**
* UI for starting new request 
* Finish registration and login
* Integrate gmail authentication
* Generate QR code

****

### Tuesday, March 03, 2020
**Purpose:** Weekly Stand Up

**Length:** 10 minutes

****

### Thursday, March 05, 2020
**Purpose:** Bi-Weekly Scrum and Collaborative Work

**Length:** 1 hour

* Reviewed progress
* Updated project board
* Began integration of individual modules

****

### Tuesday, March 10, 2020
**Purpose:** Weekly Stand Up & Brief Demo

**Length:** 15 minutes

**Problems**
* Having issues writing tests with all the firebase dependencies - Alexander suggested mock objects for testing purposes
* Need to get Alexanders key for google sign in purposes
* Finish addressing the rest of feedback under February 25 meeting
* Will likely need to update UI to be cleaner/less basic for final phase of project, but what we have for now is sufficient 

****

### Thursday, March 12, 2020
**Purpose:** Weekly Stand Up & Final Meeting before Project 3 Deadline

**Length:** 30 minutes

**Things to complete for Friday**
* Finish code documentation
* Add Alexander to
* Update drawer
* Update edit driver profile

****

### Tuesday, March 17, 2020
**Purpose:** Weekly Stand Up with Alex

**Length:** 15 minutes

**Points discussed**
* Fine with having separate accounts for driver/rider but can update if we want
* Finish up the last of the issues/bugs on the Project board
* start upgrading UI/UX
* Look into driver rating system
* GPS Locations permissions set up
* Search bar on rider map fragment - still work in progress
* working on route API
* updating current request view so we don't show one when there isn't a ride pending 

**Notes from Alex**
* don't need the google maps street route, we can just use a straight line between the markers (bonus marks for quality, but won't loose any marks)
* Will get confirmation later in the week, but Project 4 Demo should be on March 31, and will need to be delivered online

****

### Thursday, March 19, 2020
**Purpose:** Weekly Stand Up 

**Length:** 1 hour

* Can we get profile pictures?
* Need some sort of record of payment 

****

### Tuesday, March 24, 2020
**Purpose:** Weekly Stand Up 

**Length:** 15 minutes

* Should have P3 marks & feedback tomorrow
* For P4, we should try to add some sort of intent testing (problems with google sign in, but try to get something for this)
* Final presentation is on the 31st via Meet/Zoom. Have a recorded video ready in case there are technical issues
* ~ 7 minute presentation, ~ 3 minute Q&A
* Not a technical demo (don't get into code), more a marketing gig - highlight US/UX & Features
* can send Alex video early for feedback

* Feedback from Alexander on Project 3:
    * [x] Have a clear message when there is no current ride
    * [x] Enforce proper formats for phone / email.
    * [x] Enforce a minimum for rider fare offer - have a "free ride" as a feature
    * [ ] Organize code into more directories
    * [ ] More comprehensive testing and at least one intent testing

****

### Tuesday, March 26, 2020
**Purpose:** Weekly Stand Up 

**Length:** 15 minutes

* Addressed some of Alex's feedback (unit testing, enforcing formats)
* Will start on Wallet object to keep track of transactions
* Working on Bugs
* Need to plan presentation
