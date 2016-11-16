**hostname/vehicles**: Basic vehicle information    
Returns a lost of vehicles

    [{
        "vehicleID": "1831394755",
        "vehicleName": "Bus 85",
        "Created": "2016-09-15T19:57:24.994-04:00",
        "Updated": "2016-09-15T19:57:24.994-04:00"
    }, .... ]

**hostname/updates**: Vehicle location and status updates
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

hostname/routes

hostname/routes/create

hostname/routes/<id>

hostname/stops

hostname/stops/create

hostname/stops/<id>

hostname/schedule

hostname/schedule/arrival

hostname/schedule/arrival/by