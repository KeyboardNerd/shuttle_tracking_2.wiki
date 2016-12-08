Below are API links for Shuttle Tracking v2, they are in webpage format. For instance, if you want to access "updates" page, you can visit "http://your-web-address/updates" to get the results.

**`GET`hostname/vehicles**:    
Basic vehicle information    
Returns a lost of vehicles

    [{
        "vehicleID": "1831394755",
        "vehicleName": "Bus 85",
        "Created": "2016-09-15T19:57:24.994-04:00",
        "Updated": "2016-09-15T19:57:24.994-04:00"
    }, .... ]

**`GET`hostname/updates**:    
Vehicle location and status updates    
Returns a list of detailed vehicles

    [{
        "vehicleID": "1831394755",
        "lat": "42.730879999999999",
        "lng": "-73.686250000000001",
        "heading": "14.0",
        "speed": "17.5",
        "lock": "11",
        "time": "215347",
        "date": "11162016",
        "status": "88",
        "created": "2016-11-16T16:55:28.86-05:00"
    }, ... ]

**`GET`hostname/updates/message**:     
Formatted message of vehicle's status    
Returns the vehicle's status as a pretty string.    
NOTE: currently incorrect. The message is not matched with a shuttle.

    [
        "\u003cb\u003eBus 85\u003c/b\u003e\u003cbr/\u003eTraveling North at\u003cbr/\u003e 33.7 mph as of 5:04PM",
    ]


**`GET`hostname/routes**

Json response of all routes in the database. 
The format of this json response is a list of route json strings. 
The route json string's format is defined in routes.go

**`POST`hostname/routes/create**

*Description: Create a new route using the posted information.
The format of the post request is defined in the front end. ( the hardcoded back end is to be improved )

 *Request format:
 *Response format:**Not specified**

**`DELETE`hostname/routes/<id>**
* Description: Delete the route specified by <id>
* Response format: **Not specified**

**`GET`hostname/stops**
* Description: Find all route stops in the database and response with json
* Response format: a list of json representation for stops (structure defined in routes.go)

**`POST`hostname/stops/create**
* Description:
* Response format:

**`DELETE`hostname/stops/<id>**
* Description:
* Response format: