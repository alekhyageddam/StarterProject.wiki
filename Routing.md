BNav uses the [Esri API for Android](https://developers.arcgis.com/android/) for its Mapping and Routing services
# Global Variables
* ArrayList<DirectionManeuver> _directions 
* * a list of directions containing fragmented routing information
* boolean nextDirec 
* * True if user is ready for next direction, false otherwise
* DirectionManeuverType dmt 
* * the type of direction
# Methods
* initRoute(android.view.View v)
* * button pressed event that calls findRoute() and starts the route Thread
* void startRoute()
* * delivers step by step directions
# References
* [Finding a Route](https://developers.arcgis.com/android/latest/sample-code/find-route.htm)