The Map API was implemented through the Google Maps platform as a component of React-Native Maps. The map is integrated as a component, which interacts with the user's location to provide a dynamic view of campus buildings. The markers are configured to interact with the SQLite database, such that it is possible to display the user's classes as they occur. 

The MapView API is inherently supported by Expo, our App Development Environment, and there is a short tutorial that we used to connect [here](https://docs.expo.dev/versions/latest/sdk/map-view/)

Furthermore, MapView itself has a large GitHub repo [here](https://github.com/react-native-maps/react-native-maps) that details much more about the nitty gritty details of the functionality.

We were able to implement Markers on the map that will represent the buildings themselves, and it is fairly simple to bring up specific data when those markers are clicked. In the future we would like to have highlighted areas on the map that represent events going on on campus, and MapView supports that with something called overlays.