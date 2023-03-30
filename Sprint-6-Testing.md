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

## TEST #2
### Purpose 
- Tag filters are correct for each building.

### Setup 
- The tester is on the map page of the app. 

### Inputs and Expected Outputs
- The user inputs a specific tag for one of the building categories (i.e. engineering) and the app will return a set of buildings.

## TEST #3
### Purpose 
- Tag filtering renders the correct buildings. 

### Setup 
- The tester is on the map page of the app.

### Inputs and Expected Outputs
The tester the tester navigates to the map page of the app and inputs the specific tag for each building. The app should output a tag specific to that building.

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


## TEST #3
### Purpose 
- Clicking on buildings brings up overlay.

### Setup 
-  The tester ensures that the map pane is selected.

### Inputs and Expected Outputs
-  The user selects the requisite building to ensure that the overlay renders in the select portion of the screen around the building.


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


## TEST #3
### Purpose 
- Determine whether the calendar pane renders. 

### Setup 
- Homepage

### Inputs and Expected Outputs
- The user provides touch input to navigate to the calendar pane and the pane appears. 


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

## TEST #2
### Purpose 
- Test the default rendering of the Map Pane after signing in via the login page

### Setup 
- Navigate to the StartTU app's login page
- Fill out the sign in form and click submit

### Inputs and Expected Outputs
- Upon clicking the submit button, the login page disappears and the Map Pane renders

## TEST #3
### Purpose 
- Test the GPS locating capabilities of the map by moving around campus

### Setup 
- Navigate to the StartTU Map Pane and locate the blue dot that represents current location

### Inputs and Expected Outputs
- The user should move away from their current location to another location at least 50 meters away and the blue dot will follow on the map

***

# Luke
## TEST #1
### Purpose 
- The user is able to initialize a route in the navigation tab.

### Setup 
- The test begins in the navigation tab with a building selected.

### Inputs and Expected Outputs
- The tester selects the directions option, and the app should produce a route. 

## TEST #2
### Purpose 
- The user is able to a route originating from their current location. 

### Setup 
- The user enables the location setting to allow for GPS integration with the app in iOS and creates a route.

### Inputs and Expected Outputs
- The tester selects a route and ensures that the app is able to recognize the current location. 

## TEST #3
### Purpose 
- Determine whether the app is able to recognize the user's location accurately. 

### Setup 
- Enable location services and select the navigation pane. 

### Inputs and Expected Outputs
- The tester walks around campus while the app is open and the app should return an accurate view of the location. 


***

# Integration Testing


## TEST #1: Building Information
### Purpose 
- Ensure that the app differentiates between buildings and can access information without being hardcoded

### Setup 
- Navigate to the Map Pane and ensure at least one building is displayed

- Click on the building, bringing up the overlay that displays information

### Expected Outcome
- The building's name shows and if it has an associated code, the code is displayed as well

## TEST #2: Email Database
### Purpose 
- Ensure that the client-side database updates and displays correctly

### Setup 
- Add or edit some part of the email entries in the StartTU database

- Sign into the StartTU app and log in as a non-guest

- Navigate to the Email Pane

### Expected Outcome
- The added or edited email displays, including when clicked

