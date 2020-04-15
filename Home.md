This wiki is for documenting the MoMoCapture app that is being developed in the [fourMs Lab](http://fourms.uio.no/) at University of Oslo. It was originally developed for [MusicLab](https://www.uio.no/ritmo/english/news-and-events/events/musiclab/) events, but is also used for other data collection procedures. 

## Recorded data

The recorded data are packaged into a zip-file with two CSV files: 

- deviceID.deviceMotion.csv
- deviceID.geoLocation.csv

The CSV file containing motion data consists of columns with the following variables: 

- timestamp: the epoch timestamp (can be converted [online](https://www.epochconverter.com/) or in your programming language of choice)
- time: a time marker from the device, which resets to zero when the hardware initializes and is incremented over time (may not be particularly useful...).
- x: accelerometer data in the X direction
- y: accelerometer data in the Y direction
- z: accelerometer data in the Z direction
- alpha: 
- beta: 
- gamma: 

The CSV file containing GPS data consists of the following columns: 
 
- time: the epoch timestamp (can be converted [online](https://www.epochconverter.com/) or in your programming language of choice)
- lat: the GPS latitude, ranging from 0 to 90 (can be converted [online](https://www.latlong.net/Show-Latitude-Longitude.html))
- long: the GPS longitude, ranging from 0 to 180. 
- accuracy: the accuracy of the GPS measurement