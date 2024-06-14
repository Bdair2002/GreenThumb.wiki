Welcome to the GreenThumb usage guide! This page will help you understand how to use the GreenThumb application, including accessing various features and endpoints.

## Accessing the Application

Once you have set up and started the application as described in the Home page, you can access it by using `http://localhost:3000` in your postman or any API testing tool.

## API Endpoints

GreenThumb provides several RESTful API endpoints to interact with the system programmatically. Below are some of the key endpoints:


***

_Note: for any GET request that is used to get All kind of data, such as get all resources, get all articles, get all partnerships etc... you can use our advanced filtering api as follows_


`/resource?sort=value&limit=value&value[operator]-value`
 
example: GET /events?id=1 will get events that have id =1


GET /events?id[gt]=1 will get events that have id greater than 1

operators supported are: gt (greater than), gte (greater than or equal), It (less than), Ite (less than or equal)

GET /events?sort=id will get events and sort them Ascending by id, GET /events?sort=-id will get events and sort them Descending by id

GET /events?id[It]=2&limit=3 will return only 3 documents, with id less than 2

***

### User Endpoints

- **Register a new user:**
  - `POST /GreenThumb/v1/users/signup`
  - Request body: 
```json
{  
    "username": "Bdair2002",  
    "firstname": "Maohammad",  
    "lastname": "Bdair",  
    "email": "bdair@email.com",  
    "password": "12345",  
    "passwordconfirm": "12345"
}
``` 
  - Response: 
```json
{
    "status": "success",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwiaWF0IjoxNzE4MzA1MzM5LCJleHAiOjE3MTgzOTE3Mzl9.eOyhzhykP_ZgzUcsNieJ_bSKqIEWjLXwQCpi5unEWDI",
    "data": {
        "user": {
            "role": "user",
            "id": 1,
            "username": "Bdair2002",
            "firstname": "Maohammad",
            "lastname": "Bdair",
            "email": "bdair@email.com",
            "updatedAt": "2024-06-13T19:02:18.532Z",
            "createdAt": "2024-06-13T19:02:18.532Z",
            "passwordChangedAt": 1718305337978
        }
    }
}
```

- **Login:**
  - `POST /GreenThumb/v1/users/login`
  - Request body: 
```json
{
    "email": "bdair@email.com",
    "password": "12345"
}
```
  - Response : 
```json
{
    "status": "success",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwiaWF0IjoxNzE4MzA1ODkwLCJleHAiOjE3MTgzOTIyOTB9.QyhaS-uGz1k0OkBA4QLkf6h_jWHQpmmZYkmQfRjFycE",
    "data": {
        "user": {
            "id": 1,
            "username": "Bdair2002",
            "firstname": "Maohammad",
            "lastname": "Bdair",
            "email": "bdair@email.com",
            "role": "user",
            "Event_ID": null,
            "createdAt": "2024-06-13T19:02:18.000Z",
            "updatedAt": "2024-06-13T19:02:18.000Z",
            "EventID": null
        }
    }
}
```

- **Forget Password:**
  - `POST /GreenThumb/v1/users/forgotPassword`
  - Request body: 
```json
{"email" : "bdair@email.com"}
```
  - Response: 
```json
{
    "status": "success",
    "message": "Token sent to email!"
}
```

- **Reset Password:**
  - `POST /GreenThumb/v1/users/resetPassword/token`
  - Request body: 
```json
{

    "password" : "123",
    "passwordconfirm": "123"
}
```
  - Response: 
```json
{
    "status": "success",
    "message": "Token sent to email!"
}
```
The followings work only if the user is logged in

- **Update Password:**
  - `POST /GreenThumb/v1/users/updatePassword`
  - Request body:
```json
{
    "passwordcurrent" : "12345"
    "password" : "123",
    "passwordconfirm": "123"
}
```
- **Get My information:**
  - `POST /GreenThumb/v1/users/me`
  - Response: 
```json
{
    "status": "success",
    "data": {
        "data": {
            "id": 1,
            "username": "admin",
            "firstname": "adbo",
            "lastname": "last_name",
            "password": "$2b$12$/2CY3xyGIAg6Q2jhLZVhJ.uGsK1vzBp1o83demgxxC0UUql6uLZYK",
            "email": "admin@example.com",
            "role": "user",
            "Event_ID": null,
            "createdAt": "2024-06-13T21:36:18.000Z",
            "updatedAt": "2024-06-13T21:42:05.000Z",
            "EventID": null
        }
    }
}
```
- **Update My information:**
  - `POST /GreenThumb/v1/users/updateme`
  - Request body
```json
{
    "firstname":"adbo"
}
```
  - Response: 
```json
{
    "status": "success",
    "data": {
        "data": [
            1
        ]
    }
}
```
- **Delete My information:**
  - `Delete /GreenThumb/v1/users/deleteMe`

The followings are only allowed for the admin

- **Get All Users**
  - `GET /GreenThumb/v1/users/`
  - Response: All the users in the system
```

- **Get a specific user :**
  - `GET /GreenThumb/v1/users/id`
  - Response: 
```json
{
    "status": "success",
    "data": {
        "data": {
            "id": 1,
            "username": "admin",
            "firstname": "adbo",
            "lastname": "last_name",
            "password": "$2b$12$/2CY3xyGIAg6Q2jhLZVhJ.uGsK1vzBp1o83demgxxC0UUql6uLZYK",
            "email": "admin@example.com",
            "role": "user",
            "Event_ID": null,
            "createdAt": "2024-06-13T21:36:18.000Z",
            "updatedAt": "2024-06-14T08:22:44.000Z",
            "EventID": null
        }
    }
}
```

- **Update A user:**
  - `PATCH /GreenThumb/v1/users/1`
  - Request body
```json
{
    "firstname":"Ahmad"
}
```
  - Response: 
```json
{
    "status": "success",
    "data": {
        "data": [
            1
        ]
    }
}
```

- **Delete A User:**
  - `DELETE /GreenThumb/v1/users/1`



***


### Events Endpoints

- **Create an event:**
  - `POST /GreenThumb/v1/events/`
  - request body: 
```json
{
    "Garden_ID": "5",
    "Volunteers":"2",
    "Description": "Cleaning Gardens"
}
```
  - Response: 
```json
{
    "status": "success",
    "data": {
        "data": {
            "id": 1,
            "Volunteers": "0",
            "Description": "Cleaning ",
            "updatedAt": "2024-06-14T08:33:00.671Z",
            "createdAt": "2024-06-14T08:33:00.671Z"
        }
    }
}
```

- **Get all events:**
  - `GET /GreenThumb/v1/events/`
  - Request body: Empty
  - Response: 
```json
{
    "status": "success",
    "results": 2,
    "data": {
        "data": [
            {
                "id": 5,
                "Garden_ID": 5,
                "Volunteers": 2,
                "Description": "Cleaning Gardens",
                "createdAt": "2024-06-13T21:03:18.000Z",
                "updatedAt": "2024-06-13T22:09:13.000Z"
            },
            {
                "id": 6,
                "Garden_ID": 5,
                "Volunteers": 2,
                "Description": "Cleaning Gardens",
                "createdAt": "2024-06-13T21:15:17.000Z",
                "updatedAt": "2024-06-13T22:09:10.000Z"
            }
        ]
    }
}
```

- **Get events in a garden:**
  - `GET /GreenThumb/v1/events/garden/:id`
  - Request body: Empty
  - Response: 
```json
[
    {
        "id": 5,
        "Garden_ID": 5,
        "Volunteers": 2,
        "Description": "Cleaning Gardens",
        "createdAt": "2024-06-13T21:03:18.000Z",
        "updatedAt": "2024-06-13T22:09:13.000Z"
    },
    {
        "id": 6,
        "Garden_ID": 5,
        "Volunteers": 2,
        "Description": "Cleaning Gardens",
        "createdAt": "2024-06-13T21:15:17.000Z",
        "updatedAt": "2024-06-13T22:09:10.000Z"
    }
]
```

- **Update an event:**
  - `PATCH /GreenThumb/v1/events/:id`
  - request body: 
```json
{
    "Garden_ID": "5",
    "Volunteers":"2",
    "Description": "Cleaning Gardens"
}
```
  - Response: Status message

- **Delete an event:**
  - `DELETE /GreenThumb/v1/events/:id`
  - Request body: Empty
  - Response: Status message

***

### Resources Endpoints

- **Get all resources:**
  - `GET /GreenThumb/v1/resources/`
  - Request body: Empty
  - Response: 
```json
{
    "status": "success",
    "results": 6,
    "data": {
        "data": [
            {
                "id": 20,
                "OwnerID": 1,
                "Tools": "machine 2",
                "Sold": false,
                "Description": "machine2 for sale",
                "createdAt": "2024-06-13T21:20:08.000Z",
                "updatedAt": "2024-06-13T21:20:08.000Z"
            },
            {
                "id": 21,
                "OwnerID": 1,
                "Tools": "machine 2",
                "Sold": false,
                "Description": "machine2 for sale",
                "createdAt": "2024-06-13T21:20:11.000Z",
                "updatedAt": "2024-06-13T21:20:11.000Z"
            },
            {
                "id": 22,
                "OwnerID": 1,
                "Tools": "machine 2",
                "Sold": false,
                "Description": "machine2 for sale",
                "createdAt": "2024-06-13T21:20:12.000Z",
                "updatedAt": "2024-06-13T21:20:12.000Z"
            },
            {
                "id": 23,
                "OwnerID": 1,
                "Tools": "machine 3",
                "Sold": false,
                "Description": "machine2 for sale",
                "createdAt": "2024-06-13T21:20:15.000Z",
                "updatedAt": "2024-06-13T21:20:15.000Z"
            },
            {
                "id": 24,
                "OwnerID": 1,
                "Tools": "Shovel",
                "Sold": true,
                "Description": "Shovel sold!",
                "createdAt": "2024-06-13T21:20:22.000Z",
                "updatedAt": "2024-06-13T21:30:11.000Z"
            },
            {
                "id": 25,
                "OwnerID": 1,
                "Tools": "machine 6",
                "Sold": false,
                "Description": "machine6 for sale",
                "createdAt": "2024-06-13T21:28:42.000Z",
                "updatedAt": "2024-06-13T21:28:42.000Z"
            },

        ]
    }
}
```

- **Create a resource:**
  - `PATCH /GreenThumb/v1/resources/`
  - request body: 
```json
{ 
    "Tools": "machine 6",
    "Sold": "false",
    "Description": "machine6 for sale"
}
```
  - Response: 
```json
{
    "status": "success",
    "data": {
        "data": {
            "id": 25,
            "Tools": "machine 6",
            "Sold": false,
            "Description": "machine6 for sale",
            "OwnerID": 1,
            "updatedAt": "2024-06-13T22:36:10.258Z",
            "createdAt": "2024-06-13T22:36:10.258Z"
        }
    }
}
```

- **Update a resource:**
  - `PATCH /GreenThumb/v1/resources/:id`
  - request body: 
```json
{
    "Tools": "Shovel",
    "Sold": "true",
    "Description": "Shovel sold!"
}
```
  - Response: Status message

- **Delete a resource:**
  - `DELETE /GreenThumb/v1/resources/:id`
  - Request body: Empty
  - Response: Status message

***

### Articles Endpoints

- **Get all articles:**
  - `GET /GreenThumb/v1/articles/`
  - Request body: Empty
  - Response: 
```json
{
    "status": "success",
    "results": 2,
    "data": {
        "data": [
            {
                "id": 1,
                "Publisher_ID": 1,
                "Title": "Growing Conditions",
                "Description": "i followed the best growing conditions and my plots growed so fast!",
                "createdAt": "2024-06-13T22:27:12.000Z",
                "updatedAt": "2024-06-13T22:27:12.000Z"
            },
            {
                "id": 2,
                "Publisher_ID": 1,
                "Title": "Beware of Insects",
                "Description": "Insects can pose a threat to plants by spreading diseases and causing damage, so it's crucial to protect your plants from these pests.",
                "createdAt": "2024-06-13T22:30:50.000Z",
                "updatedAt": "2024-06-13T22:30:50.000Z"
            }
        ]
    }
}
```

- **Get articles by publisher:**
  - `GET /GreenThumb/v1/articles/publisher/:id`
  - Request body: Empty
  - Response: 
```json
[
    {
        "id": 1,
        "Publisher_ID": 1,
        "Title": "Growing Conditions",
        "Description": "i followed the best growing conditions and my plots growed so fast!",
        "createdAt": "2024-06-13T22:27:12.000Z",
        "updatedAt": "2024-06-13T22:27:12.000Z"
    },
    {
        "id": 2,
        "Publisher_ID": 1,
        "Title": "Beware of Insects",
        "Description": "Insects can pose a threat to plants by spreading diseases and causing damage, so it's crucial to protect your plants.",
        "createdAt": "2024-06-13T22:30:50.000Z",
        "updatedAt": "2024-06-13T22:30:50.000Z"
    }
]
```

- **Create an article:**
  - `PATCH /GreenThumb/v1/articles/`
  - request body: 
```json
{ 
    "Title": "Beware of Insects",
    "Description": "Insects can pose a threat to plants by spreading diseases and causing damage, so it's crucial to protect your plants."
}
```
  - Response: 
```json
{
    "status": "success",
    "data": {
        "data": {
            "id": 2,
            "Title": "Beware of Insects",
            "Description": "Insects can pose a threat to plants by spreading diseases and causing damage, so it's crucial to protect your plants",
            "Publisher_ID": 1,
            "updatedAt": "2024-06-13T22:30:50.912Z",
            "createdAt": "2024-06-13T22:30:50.912Z"
        }
    }
}
```

- **Update an article:**
  - `PATCH /GreenThumb/v1/articles/:id`
  - request body: 
```json
{ 
    "Title": "i planted my last plot",
    "Description": "i planted carrot in my last plot i hope it grew well at the end of the season"
}
```
  - Response: Status message

- **Delete an article:**
  - `DELETE /GreenThumb/v1/articles/:id`
  - Request body: Empty
  - Response: Status message

***

### External API Endpoints

- **Get Weather gardening:**
  - `GET /GreenThumb/v1/externalapi/weather/latlon`
  - Request body: 
```json
{
    "id": 11
}
```
  - Response: 
```json
{
    "garden": {
        "owner_id": 8,
        "Location": "nublus",
        "Latitude": "32.222668",
        "Longitude": "35.262146"
    },
    "weather": {
        "cod": "200",
        "message": 0,
        "cnt": 40,
        "list": [
            {
                "dt": 1718366400,
                "main": {
                    "temp": 31.77,
                    "feels_like": 30.35,
                    "temp_min": 31.77,
                    "temp_max": 35.82,
                    "pressure": 1008,
                    "sea_level": 1008,
                    "grnd_level": 951,
                    "humidity": 28,
                    "temp_kf": -4.05
                },
                "weather": [
                    {
                        "id": 800,
                        "main": "Clear",
                        "description": "clear sky",
                        "icon": "01d"
                    }
                ],
                "clouds": {
                    "all": 0
                },
                "wind": {
                    "speed": 5.97,
                    "deg": 297,
                    "gust": 3.53
                },
                "visibility": 10000,
                "pop": 0,
                "sys": {
                    "pod": "d"
                },
                "dt_txt": "2024-06-14 12:00:00"
            },
            {
                "dt": 1718377200,
                "main": {
                    "temp": 32.12,
                    "feels_like": 30.84,
                    "temp_min": 32.12,
                    "temp_max": 32.81,
                    "pressure": 1008,
                    "sea_level": 1008,
                    "grnd_level": 950,
                    "humidity": 29,
                    "temp_kf": -0.69
                },
                "weather": [
                    {
                        "id": 800,
                        "main": "Clear",
                        "description": "clear sky",
                        "icon": "01d"
                    }
                ],
                "clouds": {
                    "all": 0
                },
                "wind": {
                    "speed": 4.19,
                    "deg": 297,
                    "gust": 4.94
                },
                "visibility": 10000,
                "pop": 0,
                "sys": {
                    "pod": "d"
                },
                "dt_txt": "2024-06-14 15:00:00"
            }
        ],
"city": {
            "id": 282615,
            "name": "Nablus",
            "coord": {
                "lat": 32.2227,
                "lon": 35.2621
            },
            "country": "PS",
            "population": 130326,
            "timezone": 10800,
            "sunrise": 1718332317,
            "sunset": 1718383603
        }
}
}
```

- **Get climate gardening:**
  - `GET /GreenThumb/v1/externalapi/weather/climate`
  - Request body: 
```json
{
    "id": 11
}
```
  - Response: 
```json
{
    "garden": {
        "owner_id": 8,
        "Location": "nublus",
        "Latitude": "32.222668",
        "Longitude": "35.262146"
    },
    "weather": {
        "timelines": {
            "minutely": [
                {
                    "time": "2024-06-14T11:01:00Z",
                    "values": {
                        "cloudBase": null,
                        "cloudCeiling": null,
                        "cloudCover": 0,
                        "dewPoint": 18.38,
                        "freezingRainIntensity": 0,
                        "humidity": 34,
                        "precipitationProbability": 0,
                        "pressureSurfaceLevel": 944.35,
                        "rainIntensity": 0,
                        "sleetIntensity": 0,
                        "snowIntensity": 0,
                        "temperature": 36.88,
                        "temperatureApparent": 38.78,
                        "uvHealthConcern": 3,
                        "uvIndex": 8,
                        "visibility": 16,
                        "weatherCode": 1000,
                        "windDirection": 300.88,
                        "windGust": 6.31,
                        "windSpeed": 5.63
                    }
                },
                {
                    "time": "2024-06-14T11:02:00Z",
                    "values": {
                        "cloudBase": null,
                        "cloudCeiling": null,
                        "cloudCover": 0,
                        "dewPoint": 18.38,
                        "freezingRainIntensity": 0,
                        "humidity": 34.05,
                        "precipitationProbability": 0,
                        "pressureSurfaceLevel": 944.2,
                        "rainIntensity": 0,
                        "sleetIntensity": 0,
                        "snowIntensity": 0,
                        "temperature": 36.85,
                        "temperatureApparent": 38.74,
                        "uvHealthConcern": 3,
                        "uvIndex": 8,
                        "visibility": 16,
                        "weatherCode": 1000,
                        "windDirection": 300.88,
                        "windGust": 6.33,
                        "windSpeed": 5.63
                    }
                },
                {
                    "time": "2024-06-14T11:03:00Z",
                    "values": {
                        "cloudBase": null,
                        "cloudCeiling": null,
                        "cloudCover": 0,
                        "dewPoint": 18.38,
                        "freezingRainIntensity": 0,
                        "humidity": 34.1,
                        "precipitationProbability": 0,
                        "pressureSurfaceLevel": 944.06,
                        "rainIntensity": 0,
                        "sleetIntensity": 0,
                        "snowIntensity": 0,
                        "temperature": 36.82,
                        "temperatureApparent": 38.71,
                        "uvHealthConcern": 3,
                        "uvIndex": 8,
                        "visibility": 16,
                        "weatherCode": 1000,
                        "windDirection": 300.88,
                        "windGust": 6.34,
                        "windSpeed": 5.63
                    }
                }
            ]
        },
 "location": {
            "lat": 32.222668,
            "lon": 35.262146
        }
      }
   }
```
Happy gardening with GreenThumb!
