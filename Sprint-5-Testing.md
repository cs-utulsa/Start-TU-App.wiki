# Unit Testing 

Requirements Specification
1. The map should render correctly in the navigation tab.
2. The UI interface should navigate to the correct tabs. 
3. The login page should render upon first opening the app
4. The Building Info Overlay appears when the user selects a building
5. The Building Info Overlay disappears when the user touches the close button within the overlay
6. The Building Info Overlay disappears when the user touches anywhere outside of the overlay
7. The Map pane should render after the user 'signs in' via the login page
8. The Blue dot that shows the users current location should always be accurate to a certain radius

***

# Jason
## TEST #1
### Purpose 
- The map pane produces responsive navigation when the user provides touch input

### Setup 
- The user navigates to the map pane

### Inputs and Expected Outputs
- Touch input with an associated response from the map pane in the direction of the touch input.

### Testing and Requirements Covered


## TEST #2
### Purpose 
- The user provides touch input to zoom into the map pane, and the interface responds accordingly. 

### Setup 
- The user navigates to the map pane

### Inputs and Expected Outputs
- Touch input with two fingers pinching inwards. 

### Testing and Requirements Covered


## TEST #3
### Purpose 
- The user provides touch input to zoom out of the map pane, and the interface responds accordingly. 

### Setup 
- The user navigates to the map pane

### Inputs and Expected Outputs
- Touch input with two fingers expanding outwards. 

### Testing and Requirements Covered

***

# Ben
## TEST #1
### Purpose 
- The overlays for the buildings appear when a user selects a building.

### Setup 
- The user navigates to the navigation pane. 

### Inputs and Expected Outputs
- The tester provides touch input on a building on the map and the overlay will appear.  

### Testing Requirements Covered
- Requirement 4

## TEST #2
### Purpose 
- The overlays for the buildings disappear when the user selects an area outside of the overlay. 

### Setup 
- The tester selects one of the buildings on the navigation pane such that the overlay appears.

### Inputs and Expected Outputs
- The tester provides touch input outside of the overlay and the overlay will disappear. 

### Testing Requirements Covered
- Requirement 6


## TEST #3
### Purpose 
- The overlay for the buildings disappears when the user touches the Close button within the overlay

### Setup 
- Navigate to the map pane and select a building

### Inputs and Expected Outputs
- The tester performs touches the Close button within the overlay and the overlay then disappears 

### Testing Requirements Covered
- Requirement 5


***

# Bobby
## TEST #1
### Purpose 
- The user is able to navigate to the schedule pane.

### Setup 
- The home page of the app.

### Inputs and Expected Outputs
- The user provides touch input on the schedule pane and the associated page appears. 

### Testing and Requirements Covered
- Requirement 2

## TEST #2
### Purpose 
- The user is able to navigate to the map pane.

### Setup 
- The home page of the app.

### Inputs and Expected Outputs
- The user provides touch input on the map pane and the associated page appears. 

### Testing and Requirements Covered
- Requirement 2

## TEST #3
### Purpose 
- The user is able to navigate to the map pane.

### Setup 
- Any page of the app besides the map pane (homepage) 

### Inputs and Expected Outputs
- The user provides touch input on the map pane and the associated page appears. 

### Testing and Requirements Covered
- Requirement 2

***

# Andres
## TEST #1
### Purpose 
- To determine whether the building markers render in the map.

### Setup 
- Navigation Tab

### Inputs and Expected Outputs
- When the user selects the navigation tab, the building markers should appear.

### Testing and Requirements Covered


## TEST #2
### Purpose 
- Determine whether the building markers accurately represent the location of buildings.

### Setup 
- Navigate to the map pane.

### Inputs and Expected Outputs
- The tester views the navigation tab and verifies the accuracy of the placements. 

### Testing and Requirements Covered

## TEST #3
### Purpose 
- Determine whether the calendar pane renders. 

### Setup 
- Homepage

### Inputs and Expected Outputs
- The user provides touch input to navigate to the calendar pane and the pane appears. 

### Testing and Requirements Covered


***

# Sam
## TEST #1
### Purpose 
- Test the appearance of the login screen immediately upon opening the app

### Setup 
- Open the app from the iOS home screen.

### Inputs
- The tester clicks on the Expo Go app (while the server is running). 

### Expected Outputs
- The login page appears asking for username and password

### Actual Outputs
- The login page rendered and prompted the user for input

### Testing and Requirements Covered
- Requirement 3

## TEST #2
### Purpose 
- Test the default rendering of the Map Pane after signing in via the login page

### Setup 
- Navigate to the StartTU app's login page
- Fill out the sign in form and click submit

### Inputs and Expected Outputs
- Upon clicking the submit button, the login page disappears and the Map Pane renders

### Testing Requirements Covered
- Requirement 7

## TEST #3
### Purpose 
- Test the GPS locating capabilities of the map by moving around campus

### Setup 
- Navigate to the StartTU Map Pane and locate the blue dot that represents current location

### Inputs and Expected Outputs
- The user should move away from their current location to another location at least 50 meters away and the blue dot will follow on the map

### Testing Requirements Covered
- Requirement 8

***

# Luke
## TEST #1
### Purpose 
- The user is able to initialize a route in the navigation tab.

### Setup 
- The test begins in the navigation tab with a building selected.

### Inputs and Expected Outputs
- The tester selects the directions option, and the app should produce a route. 

### Testing and Requirements Covered

## TEST #2
### Purpose 
- The user is able to a route originating from their current location. 

### Setup 
- The user enables the location setting to allow for GPS integration with the app in iOS and creates a route.

### Inputs and Expected Outputs
- The tester selects a route and ensures that the app is able to recognize the current location. 

### Testing and Requirements Covered

## TEST #3
### Purpose 
- Determine whether the app is able to recognize the user's location accurately. 

### Setup 
- Enable location services and select the navigation pane. 

### Inputs and Expected Outputs
- The tester walks around campus while the app is open and the app should return an accurate view of the location. 

### Testing and Requirements Covered


***

# Integration Testing
### Database Testing Requirements - Location Table
   1. Input the 'all' tag to the search bar
   2. Input an collection of numbers to the search bar
   3. Input an empty string to the search bar
   4. Input a word tag that is not yet added to the database in the search bar
   5. Input a valid tag that is in the database to the search bar
   6. Input a valid tag with extraneous characters to the search bar
   7. Add a tag to the database, then input that tag to the search bar

### Database Testing Requirements - Event Table
   1. Via the Add Event Form, input an event for the current day
   2. Via the Add Event Form, input an event for the previous day
   3. Via the Add Event Form, input an event for the following day
   4. Via the Add Event Form, input an event for the following year

## TEST #1
### Purpose 
- Ensure that the location table from the database is accessible to the user by the tag search bar.\
- Test that the location table of the database is fully functional within the app itself by way of the tag system

### Setup 
- Ensure pins are enabled (they aren't in the main branch because we are in the middle of switching systems)

- Navigate to the Map Pane of the StartTU App

- Click in the search bar and input various tags

### Inputs
   1. Enter 'all'
   2. Enter 'Ens'
   3. Enter ''
   4. Enter '111'
   5. Enter 'Ens?!'
   6. Enter 'dorm'

### Expected Outputs
   1. The map will display all pins
   2. The map will display pins associated with the engineering college only
   3. The map will not display pins
   4. The map will not display pins
   5. The map will not display pins
   6. The map will not display pins
 

### Actual Outputs
   1. The map displays all pins
   2. The map displayed only pins related to the engineering college
   3. The map did not display pins
   4. The map did not display pins
   5. The map did not display pins
   6. The map did not display pins

### Testing Requirements Covered:
- Location Table Requirements 1 through 6

## TEST #2

### Purpose
- Test that editing the database actually propagates to the app itself via the tag system

### Setup
- Add the tag 'dorm' to the Location table of the Database under John Mabee Hall

- Navigate to the Map Pane of the StartTU app

- Click in the search bar and input the new tag

### Inputs
   1. Enter 'dorm'

### Expected Outputs
   1. The map will display the pin for John Mabee Hall only

### Actual Outputs
   1. The map displayed only the pin for John Mabee Hall

### Testing Requirements Covered
- Location Table Requirement 7


## TEST #3
### Purpose 
- Test the input of new events from the app to the database via display in the calendar

### Setup 
- Navigate to the Calendar Pane of the StartTU App
- Touch the Plus Icon at the top of the screen to pull up the Add Event Form
- Fill out the form with data for an imaginary event
- Submit the form and navigate to the specific location on the Calendar

### Inputs
1. Event for the previous day
2. Event for the current day
3. Event for the following day
4. Event for the following year

### Expected Outputs
1. The event appears on the calendar for the previous day
2. The event appears on the calendar for the current day
3. The event appears on the calendar for the following day
4. After navigating to the following year on the calendar, the event appears

### Testing Requirements Covered
- Event Table Requirements 1 through 4
