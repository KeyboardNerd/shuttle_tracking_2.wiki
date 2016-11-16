**hostname/vehicles**:    
Basic vehicle information    
Returns a lost of vehicles

    [{
        "vehicleID": "1831394755",
        "vehicleName": "Bus 85",
        "Created": "2016-09-15T19:57:24.994-04:00",
        "Updated": "2016-09-15T19:57:24.994-04:00"
    }, .... ]

**hostname/updates**:    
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

**hostname/updates/message**:     
Formatted message of vehicle's status    
Returns the vehicle's status as a pretty string.    
NOTE: currently incorrect. The message is not matched with a shuttle.

    [
        "\u003cb\u003eBus 85\u003c/b\u003e\u003cbr/\u003eTraveling North at\u003cbr/\u003e 33.7 mph as of 5:04PM",
    ]


hostname/routes

hostname/routes/create

hostname/routes/<id>

hostname/stops

hostname/stops/create

hostname/stops/<id>

hostname/schedule

hostname/schedule/arrival

hostname/schedule/arrival/by