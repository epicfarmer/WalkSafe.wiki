# Directions with Scores

Gets multiple routes. Returns the scores and directions for all of them.

BaseURL: `https://server/api/directionsWithScores`

## Parameters

See https://developers.google.com/maps/documentation/javascript/directions for more info on these parameters
### Required
* origin - The address, textual latitude/longitude value, or place ID from which you wish to calculate directions.
* destination — The address, textual latitude/longitude value, or place ID to which you wish to calculate directions. The options for the destination parameter are the same as for the origin parameter, described above.

### Optional
* language
* units
* waypoints (will be implemented later

### Example

TODO

## Results
Will look a lot like a [Google Directions Response](https://developers.google.com/maps/documentation/directions/intro#DirectionsResponses).

### Root elements
* status
* geocoded_waypoints
* routes. Each route will have an extra parameter called "safe_score"
* available_travel_modes (will deal with later)

#### safe_score

Write this, Josh, please!!

### Example

TODO