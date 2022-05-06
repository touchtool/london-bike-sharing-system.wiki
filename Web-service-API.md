This is an application for searching or updating the london-bike-sharing system information via using an API to access data.

# Endpoint Structure
    /example.com/api/{endpoint}

# Common status code									

|Status code|Description|
|---|---|
|200 OK|The request succeeded. The result meaning of "success" depends on the HTTP method.|
|400 Bad request|The server cannot or will not process the request due to something that is perceived to be a client error.|
|401 Unauthorized|The user must authenticate itself to get the requested response.|
|403 Forbidden|The user does not have access rights to the content.|
|404 Not Found|The server can not find the requested resource. In the browser, this means the URL is not recognized. |
|500 Internal Server Error|The server has encountered a situation it does not know how to handle.|

# API list
													

|Method|Description|
|---|---|
|GET /api/station/get-query|Return a list of information about station.|
|GET /api/journey/get-query|Return a list of information about journey.|
|GET /api/station/get-query-by-id/{id}|Return a station information of that id.|
|GET /api/journey/get-query-by-id/{id}|Return a journey information of that id.| 
|PUT /api/station/update-query-by-id/{id}|Update information of that id.|
|PUT /api/journey/update-query-by-id/{id}|Update information of that id.|

# Request Header
											
|Parameter|Description|
|---|---|
|Accept|application/json|
|Content-type|application/json|
|Authorization|tokens|

# Information Data
													
### Station

|name|type|description|
|---|---|---|
|capacity|int|The total bicycle that the station can have.|
|latitude|float|the angular distance of a place north or south of the earth's equator, or of a celestial object north or south of the celestial equator, usually expressed in degrees and minutes.|
|longitude|float|the angular distance of a place east or west of the meridian at Greenwich, England, or west of the standard meridian of a celestial object, usually expressed in degrees and minutes.|
|station_name|string|The name of that station|

### Journey

|name|type|description|
|---|---|---|
|journey_duration|int|The borrow duration of the user.|
|end_date|int|User returns bicycle to station date.|
|end_month|int|User returns bicycle to station month.|
|end_year|int|User returns bicycle to station year.|
|end_hour|int|User returns bicycle to station hour.|
|end_minute|int|User returns bicycle to station minute.|
|end_station_id|int|User returns bicycle to which station.|
|start_date|int|Date that the user borrowing bicycle at station.|
|start_month|int|Month the user borrows a bicycle at the station.|
|start_year|int|Year the user borrows a bicycle at the station.|
|start_minute|int|Minute the user borrows a bicycle at the station.|
|start_hour|int|Hour the user borrows a bicycle at the station.|
|start_station_id|int|The station that user is borrowing.|

### User

|name|type|description|
|---|---|---|
|id|int|The user’s id.|
|token|string|The staff authentication token.|

# Example Response
													

### Get the list of station 
- Return all available stations in the database.

### GET /api/station/get-query 

```json
"data": {   
        [     
         {      
          "station_id": 1,       
    	  "capacity": 19,   
    	  "latitude": 51.529163,   
    	  "longitude": -0.10997,   
    	  "station_name": "River Street , Clerkenwell"   
	 },   
         {   
          "station_id": 2,
    	  "capacity": 37,
    	  "latitude": 51.499606,
    	  "longitude": -0.197574,
          "station_name": "Phillimore Gardens, Kensington"
         }, {...}, {...}
       ]
}
```

### Get a station that matches a station id
- Return an information of that station id.
### GET /api/station/get-query-by-id/1 
```json
{
        "station_id": 1,
    	"capacity": 19,
    	"latitude": 51.529163,
    	"longitude": -0.10997,
    	"station_name": "River Street , Clerkenwell"
}
```
### Update the station that matches a station id

- Require parameters:

|name|type|description|
|---|---|---|
|id|int|The user’s id.|
|token|string|The staff authentication token.|


- Optional data     

|name|type|description|
|---|---|---|
|capacity|int|The total bicycle that the station can have.|
|latitude|float|the angular distance of a place north or south of the earth's equator, or of a celestial object north or south of the celestial equator, usually expressed in degrees and minutes.|
|longitude|float|the angular distance of a place east or west of the meridian at Greenwich, England, or west of the standard meridian of a celestial object, usually expressed in degrees and minutes.|
|station_name|string|The name of that station.|

### PATCH /api/station/update-query-by-id/1 
```json
{
	"capacity": 35,
	"station_name": "Malet Street, Bloomsbury"
}
```

Success return 
```json
{
        "station_id": 1, 
    	"capacity": 35,
    	"latitude": 51.529163,
    	"longitude": -0.10997,
    	"station_name": "Malet Street, Bloomsbury"
}
```

### Get the list of journey
- Return all available journeys in the database.

### GET /api/journey/get-query 

```json
"data": {   
        [     
         {      
          "journey_id": 1,       
    	  "journey_duration": 600,   
    	  "end_date": 16,   
    	  "end_month": 9,   
    	  "end_year": 17,  
          "end_hour": 14,   
          "end_minute": 36,   	 
          "end_station_id": 1,   
          "start_date": 16,   
          "start_month": 9,   
          "start_year": 17,   
          "start_hour": 14,   
          "start_minute": 26,
          "start_station_id": 36
         }, {...}, {...}
       ]
}
```

### Get a station that matches a journey id
- Return an information of that journey id.
### GET /api/journey/get-query-by-id/1 
```json
{      
          "journey_id": 1,       
    	  "journey_duration": 600,   
    	  "end_date": 16,   
    	  "end_month": 9,   
    	  "end_year": 17,  
          "end_hour": 14,   
          "end_minute": 36,   	 
          "end_station_id": 1,   
          "start_date": 16,   
          "start_month": 9,   
          "start_year": 17,   
          "start_hour": 14,   
          "start_minute": 26,
          "start_station_id": 36
}
```
### Update the station that matches a journey id

- Require parameters:

|name|type|description|
|---|---|---|
|id|int|The user’s id.|
|token|string|The staff authentication token.|


- Optional data     

|name|type|description|
|---|---|---|
|journey_duration|int|The borrow duration of the user.|
|end_date|int|User returns bicycle to station date.|
|end_month|int|User returns bicycle to station month.|
|end_year|int|User returns bicycle to station year.|
|end_hour|int|User returns bicycle to station hour.|
|end_minute|int|User returns bicycle to station minute.|
|end_station_id|int|User returns bicycle to which station.|
|start_date|int|Date that the user borrowing bicycle at station.|
|start_month|int|Month the user borrows a bicycle at the station.|
|start_year|int|Year the user borrows a bicycle at the station.|
|start_minute|int|Minute the user borrows a bicycle at the station.|
|start_hour|int|Hour the user borrows a bicycle at the station.|
|start_station_id|int|The station that user is borrowing.|


### PATCH /api/station/update-query-by-id/1 
```json
{
	"journey_duration": 1020,
	"start minute": 40
}
```

Success return 
```json
{      
          "journey_id": 1,       
    	  "journey_duration": 1020,   
    	  "end_date": 16,   
    	  "end_month": 9,   
    	  "end_year": 17,  
          "end_hour": 14,   
          "end_minute": 36,   	 
          "end_station_id": 1,   
          "start_date": 16,   
          "start_month": 9,   
          "start_year": 17,   
          "start_hour": 14,   
          "start_minute": 40,
          "start_station_id": 36
}
```

### POST create a new user account
- create a account for login

### POST /api/user/register

|name|type|description|
|---|---|---|
|username|string|The username of the user account|
|password|string|The password of the user|

```json
{
"message": "success to register."
}
```

### POST login user account
- create a token for authorization.

### POST /api/user/login

|name|type|description|
|---|---|---|
|username|string|The username of the user account|
|password|string|The password of the user|

```json
{
"message": "success to create a token for authorization."
}
```
