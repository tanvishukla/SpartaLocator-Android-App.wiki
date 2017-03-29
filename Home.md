
This is an interactive Android map application for SJSU campus.

The application consists of a main screen with campus map along with a search bar to locate buildings in the university campus. By typing in the abbreviations/building names, the building was located on the screen map with a marker pin. No use of MapView or any other SDK provided by Google.

The map is touchable, wherein by clicking on the building, the ViewController provided a detailed description of the building including its address, photo, its distance from the current location and travel time. The ViewController also provides an option to view the 360 degree StreetView of the building. If the app user is in the univeristy, his/her current location is displayed on the map image with a red circle.

Used Location Manager to get the current location information. Distance Matrix API was used to calculate the distance and time. And used Android Canvas as the underlying surface to draw and display current location and search location pins.