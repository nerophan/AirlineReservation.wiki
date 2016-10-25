## Airports

### 1. Get departure airports.
  
#### Description: 
Get all departure airports.
  
#### URL:   
```
/airports
```

#### Method:  
```
GET  
```
   
#### Query string:   
```
none
```
    
#### Response:
```
[
  {
    "country": "Việt Nam",
    "airports": [
      {
        "code": "HAN",
        "name": "Hà Nội"
      },
      {
        "code": "SGN",
        "name": "Tp Hồ Chí Minh"
      },
      {
        "code": "HPH",
        "name": "Hải Phòng"
      },
      {
        "code": "CXR",
        "name": "Nha Trang"
      },
      {
        "code": "PQC",
        "name": "Phú Quốc"
      }
    ]
  },
  {
    "country": "United States",
    "airports": [
      {
        "code": "ATL",
        "name": "Atlanta"
      },
      {
        "code": "ORD",
        "name": "Chicago"
      },
      {
        "code": "LAX",
        "name": "Los Angeles"
      },
      {
        "code": "JFK",
        "name": "New York"
      },
      {
        "code": "SFO",
        "name": "San Francisco"
      }
    ]
  },
  {
    "country": "UK",
    "airports": [
      {
        "code": "LHR",
        "name": "London"
      },
      {
        "code": "MAN",
        "name": "Manchester"
      },
      {
        "code": "LPL",
        "name": "Liverpool"
      }
    ]
  }
]
```
  
### 2. Get arrival airports from a departure airport.
  
#### Description: 
Response all airports can arrive from a specific departure airport.
  
#### URL:   
```
/airports?depart=:departure_airport_code
```

#### Method:  
```
GET  
```
   
#### Query string:   
**Required:**
```
- depart: The code of departure airports. Ex: SGN, HAN...
```
    
#### Response:
```
GET - /airports?depart=SGN
```
  
```
[
  {
    "country": "Việt Nam",
    "airports": [
      {
        "name": "Tuy Hòa",
        "code": "TBB"
      },
      {
        "name": "Hà Nội",
        "code": "HAN"
      }
    ]
  },
  {
    "country": "UK",
    "airports": [
      {
        "name": "London",
        "code": "LHR"
      },
      {
        "name": "Manchester",
        "code": "MAN"
      }
    ]
  },
  {
    "country": "United States",
    "airports": [
      {
        "name": "San Francisco",
        "code": "SFO"
      }
    ]
  }
]
```
  
## Flight

### 1. Search flight.
#### Description: 
Return flights with specific conditions.  
  
#### URL:   
```
/flights/search?from=:departureAirport&to=:arrivalAirport&depart=:departureDate&return=:returnDate&passengers=:numberOfPassengers
```
**from**=_:departureAirport_&**to**=_:arrivalAirport_&**depart**=_:departureDate_&**return**=_:returnDate_&**passengers**=_:numberOfPassengers_ 
   
#### Method:  GET  
  
#### Query string:   
* **Required:**
```
  - departureAirport: String - Departure airport code. Ex: SGN, HAN...  
  - arrivalAirport: String - Arrival airport code. Ex: SGN, HAN...  
  - depart: String - Departure date with format YYYY-MM-DD. Ex: 2016-10-25
  - passengers: Number - The number of passengers. Ex: 2, 5...
```  
* **Optional:**
```
  - return: String - Departure date with format YYYY-MM-DD. Ex: 2016-10-25
```

#### Response:
* One-way
```
[
  {
    "_id": "580dd1ef0f240913d9c57f62",
    "code": "BL326",
    "depart": {
      "code": "SGN",
      "name": "Tp Hồ Chí Minh"
    },
    "arrive": {
      "code": "TBB",
      "name": "Tuy Hòa"
    },
    "class": "Y",
    "priceLevel": "F",
    "numberOfSeat": 2,
    "price": 10000,
    "__v": 0,
    "arriveAt": 1477400790247,
    "departAt": 1477400691247
  },
  {
    "_id": "580dd1ef0f240913d9c57f63",
    "code": "BL326",
    "depart": {
      "code": "SGN",
      "name": "Tp Hồ Chí Minh"
    },
    "arrive": {
      "code": "TBB",
      "name": "Tuy Hòa"
    },
    "class": "C",
    "priceLevel": "G",
    "numberOfSeat": 8,
    "price": 500000,
    "__v": 0,
    "arriveAt": 1477400790247,
    "departAt": 1477400691247
  }
]
```

* Round-trip
```
{
  "depart": [
    {
      "_id": "580dd1ef0f240913d9c57f62",
      "code": "BL326",
      "depart": "SGN",
      "arrive": "TBB",
      "class": "Y",
      "priceLevel": "F",
      "numberOfSeat": 2,
      "price": 10000,
      "__v": 0,
      "arriveAt": 1477400790247,
      "departAt": 1477400691247
    },
    {
      "_id": "580dd1ef0f240913d9c57f63",
      "code": "BL326",
      "depart": "SGN",
      "arrive": "TBB",
      "class": "C",
      "priceLevel": "G",
      "numberOfSeat": 8,
      "price": 500000,
      "__v": 0,
      "arriveAt": 1477400790247,
      "departAt": 1477400691247
    }
  ],
  "return": [
    {
      "_id": "580dd1ef0f240913d9c57f64",
      "code": "BL327",
      "depart": "TBB",
      "arrive": "SGN",
      "class": "Y",
      "priceLevel": "E",
      "numberOfSeat": 95,
      "price": 100000,
      "__v": 0,
      "arriveAt": 1477487205247,
      "departAt": 1477487091247
    }
  ]
}
```
  
#### Example:  

* One-way: 
```
GET - flights/search?from=SGN&to=TBB&depart=2016-10-15&passengers=1
```
* Round-trip: 
```
GET - flights/search?from=SGN&to=TBB&depart=2016-10-15&return=2016-10-15&passengers=1
```

#### Note:  
Request without return query param will be responsed as one-way search, otherwise response as round-trip search.

### 2. Add new flight  
#### Description: 
Add new flight with defined route.
  
#### URL:   
```
POST - /flights/
```
   
#### Method:  POST 
  
#### Body request:   
```
{
    "flight": {
        "depart": "SGN", 
        "arrive": "TBB", 
        "departAt": 1477300000000, // must be larger than current at least 6 hours.
        "arriveAt": 1477800000000
    },
    "tickets": [
        {
            "class": "C",
            "numberOfSeat": 10,
            "price": 4000000,
            "priceLevel": "E"
        },
        {
            "class": "Y",
            "numberOfSeat": 20,
            "price": 2000000,
            "priceLevel": "F"
        }
    ]
}

```  

#### Response:

* Success response:
```
Status code: 201
Data:

```

* Error response:
```
Status code: 422
Response string: Error message.

```

#### Note:  
Request without return query param will be responsed as one-way search, otherwise response as round-trip search.
## Bookings

### 1. Book.
  
#### Description: 
Book 1 or some seats on 1-way or roundabout flight.
  
#### URL:   
```
/bookings
```

#### Method:  
```
POST
```
   
#### Query string:   
```
none
```
#### Data params:
```
{
  "flights":[
    {
      "code": String,
      "departAt":Number (Timestamp),
      "arriveAt":Number (Timestamp),
      "priceLevel": String,
      "class": String,
    },
    {
      "code": String,
      "departAt":Number (Timestamp),
      "arriveAt":Number (Timestamp),
      "priceLevel": String,
      "class": String,
    }
  ],
  "passengers":[
    {
      "title": String,
      "firstName":String,
      "lastName": String
    },
    {
      "title": String,
      "firstName":String,
      "lastName": String
    }...
  ]
}
```
    
#### Response:
```
{
    "id": String,
    "status": Integer,
    "flightdetails": [ {
      "flightId": String,
      "depart": String,
      "arrive": String,
      "departAt":Number (Timestamp)
      "arriveAt": Number (Timestamp),
      "class": String,
      "price": Number,
      "priceLevel": String,  
      }
      ...
    ],
    "passengers": [{
        "title": String,
        "firstName":String,
        "lastName": String
      }, ...
    ]
}
```
  
### 2. Get booking information.
  
#### Description: 
Get a booking information based on booking id.
  
#### URL:   
```
/bookings/:id
```

#### Method:  
```
GET  
```
   
#### Query string:   
```
none
```
    
#### Response:
```
{
    "id": String,
    "status": Integer,
    "flightdetails": [{
      "flightId": String,
      "depart": String,
      "arrive": String,
      "departAt":Number (Timestamp)
      "arriveAt": Number (Timestamp),
      "class": String,
      "price": Number,
      "priceLevel": String,  
      }
      ...
    ],
    "passengers": [{
        "title": String,
        "firstName":String,
        "lastName": String
      }, ...
    ]
}
```

## Passengers

### 1. Get passengers by flight.
  
#### Description: 
Get all passengers in specific flight.
  
#### URL:   
```
/passengers?flight=_flightId_
```
_example: /passengers?flight=BL236_
#### Method:  
```
GET  
```
   
#### Query string: 
**Required:** 
```
- flight: the flight code
```
    
#### Response:
```
[
  {
    bookingId: String,
    title: String,
    fisrtName: String,
    lastName: String
  },
  ...
]

```
  
### 2. Get passengers by bookingId.
  
#### Description: 
Get all passengers with specific bookingId (they were booked together).
  
#### URL:   
```
/passengers?booking=_bookingId_
```
_example: /passengers?booking=ABC001_
#### Method:  
```
GET  
```
   
#### Query string:   
**Required:**
```
- booking: booking code
```
    
#### Response:
  
```
[
  {
    title: String,
    fisrtName: String,
    lastName: String
  },
  ...
]
```
