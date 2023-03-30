Requirements Specification

    The map should render correctly in the navigation tab.
    The UI interface should navigate to the correct tabs.
    The login page should render upon first opening the app
    The Building Info Overlay appears when the user selects a building
    The Building Info Overlay disappears when the user touches the close button within the overlay
    The Building Info Overlay disappears when the user touches anywhere outside of the overlay
    The Map pane should render after the user 'signs in' via the login page
    The Blue dot that shows the users current location should always be accurate to a certain radius

***

# Jason
## TEST #1
### Purpose 
- The map pane renders the correct boundaries around the campus.

### Setup 
-  Tester is located on campus.

### Inputs and Expected Outputs
- GPS input from campus and displays the correct frame of view.

### Testing and Requirements Covered


## TEST #2
### Purpose 
- The map pane doesn't move away from campus when the tester walks away from campus.

### Setup 
- The user navigates to the map pane

### Inputs and Expected Outputs
-   The tester walks off campus to provide GPS input to ensure that the app fulfills the requisite error handling.
Requirements Fulfilled

### Testing and Requirements Covered


## TEST #3
### Purpose 
- The JSON classes pane renders a view to the user

### Setup 
-  Navigate to the class pane from the navbar

### Inputs and Expected Outputs
- Touch input with two fingers expanding outwards. 

### Testing and Requirements Covered
- The user navigates to the class pane and expects that the Harvey class pane appears.
***

# Ben
## TEST #1
### Purpose 
- The classes in the Harvey pane are correct for the user.

### Setup 
- Navigate to the class pane from the navbar.

### Inputs and Expected Outputs
- The tester navigates to the Harvey pane from the navbar and expects that the classes are correct for each user.

### Testing Requirements Covered
- Requirement 4

## TEST #2
### Purpose 
- Tag filters are correct for each building.

### Setup 
- The tester is on the map page of the app. 

### Inputs and Expected Outputs
- The user inputs a specific tag for one of the building categories (i.e. engineering) and the app will return a set of buildings.

### Testing Requirements Covered
- Requirement 6

## TEST #3
### Purpose 
- Tag filtering renders the correct buildings. 

### Setup 
- The tester is on the map page of the app.

### Inputs and Expected Outputs
The tester the tester navigates to the map page of the app and inputs the specific tag for each building. The app should output a tag specific to that building.

### Testing Requirements Covered
- Requirement 5

***

# Bobby
## TEST #1
### Purpose 
- Logging in as a guest disallows the Harvey Pane.

### Setup 
- The tester selects the guest login option in the login pane for the app.  

### Inputs and Expected Outputs
- The user selects the guest pane and logs into the app. The app should not provide a Harvey view to the user.

### Testing and Requirements Covered
- Requirement 2

## TEST #2
### Purpose 
- Logging in as a registered user brings up the Harvey Pane.

### Setup 
-  The tester ensures that the guest login option in the login pane for the app is not selected. 

### Inputs and Expected Outputs
- The user selects the guest pane and logs into the app. The app should not provide a Harvey view to the user.

### Testing and Requirements Covered
- Requirement 2

## TEST #3
### Purpose 
- Clicking on buildings brings up overlay.

### Setup 
-  The tester ensures that the map pane is selected.

### Inputs and Expected Outputs
-  The user selects the requisite building to ensure that the overlay renders in the select portion of the screen around the building.

### Testing and Requirements Covered
- Requirement 2

***

# Andres
## TEST #1
### Purpose 
- Inputting an empty search query brings up all buildings.

### Setup 
- The tester ensures that the map pane is selected.

### Inputs and Expected Outputs
- The tester provides an empty search string to the search bar at the top of the screen and ensures that all of the buildings are rendered, rather than being excluded from the search screen.


### Testing and Requirements Covered


## TEST #2
### Purpose 
- The JSON file for the map pane is parsed correctly

### Setup 
- The tester specifies a valid JSON file to serve as input to the app.

### Inputs and Expected Outputs
- The user provides the JSON file and loads the app, expecting it to return the correct structure and time formats for each of the classes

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