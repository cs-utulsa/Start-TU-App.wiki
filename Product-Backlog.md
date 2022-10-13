We have created a GitHub Project for our entire Start TU App that has issues for the current Sprint as well as future goals and tasks that will need to get done for later implementation and final touches son our MVP. You can see that list of issues [here](https://github.com/orgs/cs-utulsa/projects/5)

## User Stories
Facilitator, Freshman, Upperclassman, Visitor. 

- As a facilitator, I would like to manage events through a calendar.
- As a student, I would like to view relevant calendar events. 
- As a student, I want to view events on the map as they appear on the calendar. 
- As a student new to campus, I want to view a detailed map of campus with classes and events. 
- As a visitor, I would like to view a map of campus. 

Backlog items: 
- Create a working design template:
  - We wanted to create a barebones mock up for the main page, map view, calendar, view, and event view that is user friendly.
  
- Implement a map of campus with the locations of classes and events.
  - We want a Google Maps layout of the TU campus with markers showing the locations of the various buildings, colleges, and events.
- Calendar implementation with the dates of classes and events.
  - We want a calendar that is individualized for every user, which shows user's upcoming classes and upcoming events around TU's campus.

- Database communication between client app and backend 
  - We need some backend javascript to connect to a database system, create a database model according the EER diagram, populate and querying the database, and send data in between the front-end and the database.

User Stories:
- As a student/facilitator, I want to log into my Start TU account
  - Given: I want to log into my Start TU account
  - And: I want to look info on my class as a student
  - Or: I want to create a new event as a facilitator
  - Then: I open the app and log in using my TU email and password on the login page
- As a guest at TU, I want to be able to use the Start TU app without logging in
  - Given: I want to use the Start TU app without logging in
  - Then: I open the app and press “Use as guest”
- As a user, I want to be able to use the map and find a location
  - Given: I want to navigate to a specific building or location
  - And: I have the Start TU map open
  - Then: I use the search bar and the map highlights a specific building or location
- As a user, I want to be able to narrow down the map by certain criteria
  - Given: I’m on the map page of the Start TU app
  - And: I want the map to specify buildings by certain criteria
  - Then: I can click on the filter button and specify criteria the map will highlight by, such as department or whether it’s a dormitory
- As a user, I want to find information about a building
  - Given: I’m on the map page of the Start TU app
  - And: I want to find information on a specific building
  - Then: I click on a building on the map and can see information about the building, such as the department it belongs to and open hours
- As a student, I want to see a calendar with upcoming classes and events at TU
  - Given: I want to see my upcoming classes and events
  - And: I’m logged into my Start TU account
  - Then: I click on the calendar tab and see a calendar with classes and events listed
- As a facilitator, I want to create an event on the Start TU app
  - Given: I need to create an event for the Start TU app
  - And: I’m logged into my Start TU account as a facilitator
  - Then: I click on the create event button on the calendar tab and give a name, date, time, and description
- As a user, I want to be able to download the Start TU app
  - Given: I want to download the Start TU app
  - And: I have a Apple or Android smartphone
  - Then: I can download the Start TU app on the Apple app store or Google play store


