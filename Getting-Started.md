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

- **Get Weather Gardening:**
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

- **Get Climate Gardening:**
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

- **Get Soil Gardening:**
  - `GET /GreenThumb/v1/externalapi/soil/latlon`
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
    "soilData": {
        "type": "Feature",
        "geometry": {
            "type": "Point",
            "coordinates": [
                35.262146,
                32.222668
            ]
        },
        "properties": {
            "layers": [
                {
                    "name": "clay",
                    "unit_measure": {
                        "d_factor": 10,
                        "mapped_units": "g/kg",
                        "target_units": "%",
                        "uncertainty_unit": ""
                    },
                    "depths": [
                        {
                            "range": {
                                "top_depth": 0,
                                "bottom_depth": 5,
                                "unit_depth": "cm"
                            },
                            "label": "0-5cm",
                            "values": {
                                "mean": null,
                                "uncertainty": null
                            }
                        }
                    ]
                },
                {
                    "name": "sand",
                    "unit_measure": {
                        "d_factor": 10,
                        "mapped_units": "g/kg",
                        "target_units": "%",
                        "uncertainty_unit": ""
                    },
                    "depths": [
                        {
                            "range": {
                                "top_depth": 0,
                                "bottom_depth": 5,
                                "unit_depth": "cm"
                            },
                            "label": "0-5cm",
                            "values": {
                                "mean": null,
                                "uncertainty": null
                            }
                        }
                    ]
                }
            ]
        },
        "query_time_s": 0.3025691509246826
    }
}
```
- **Get Soil Gardening:**
  - `GET /GreenThumb/v1/externalapi/soil/plants`
  - Request body: 
```json
{
  "plantName": "Sunflower"
}
```
- Response:
```json
{
    "data": [
        {
            "id": 21381,
            "common_name": "Sunflower",
            "slug": "helianthus-annuus",
            "scientific_name": "Helianthus annuus",
            "year": 1753,
            "bibliography": "Sp. Pl.: 904 (1753)",
            "author": "L.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/e92bdbc5adc4e91cc0c5aa8e9f102833a28bc6e3",
            "synonyms": [
                "Helianthus annuus var. pumilus",
                "Helianthus annuus var. convolutus",
                "Helianthus annuus var. apicalis",
                "Helianthus annuus var. basalis",
                "Helianthus aridus",
                "Helianthus annuus var. pallescens",
                "Helianthus annuus var. niger",
                "Helianthus annuus var. lenticularis",
                "Helianthus pumilus",
                "Helianthus annuus var. reversus",
                "Helianthus lenticularis var. aridus",
                "Helianthus annuus f. lenticularis",
                "Helianthus annuus var. latibasis",
                "Helianthus annuus var. tortuosus",
                "Helianthus annuus var. indicus",
                "Helianthus annuus subsp. texanus",
                "Helianthus annuus f. fallax",
                "Helianthus annuus var. semivinosus",
                "Helianthus annuus var. ruberrimus",
                "Helianthus annuus subsp. lenticularis",
                "Helianthus annuus var. vinosus",
                "Helianthus macrocarpus",
                "Helianthus petiolaris",
                "Helianthus ultiflorus",
                "Helianthus annuus var. aridus",
                "Helianthus erythrocarpus",
                "Helianthus annuus var. coronatus",
                "Helianthus annuus var. chrysanthemoides",
                "Helianthus indicus",
                "Helianthus annuus var. primulinus",
                "Helianthus aridus var. citrinus",
                "Helianthus annuus var. californicus",
                "Helianthus annuus var. passiflora",
                "Helianthus annuus var. macrocarpus",
                "Helianthus annuus var. revolutus",
                "Helianthus platycephalus",
                "Helianthus ovatus",
                "Helianthus jaegeri",
                "Helianthus annuus californicus",
                "Helianthus lenticularis var. primulinus",
                "Helianthus lenticularis var. angustus",
                "Helianthus lindheimerianus",
                "Helianthus annuus lenticularis",
                "Helianthus annuus subsp. jaegeri",
                "Helianthus annuus var. trizonatus",
                "Helianthus lenticularis",
                "Helianthus annuus var. flavobasis",
                "Helianthus annuus var. texanus",
                "Helianthus annuus var. dilutus",
                "Helianthus annuus f. silvester",
                "Helianthus annuus var. selene",
                "Helianthus annuus var. vinosissimus",
                "Helianthus grandiflorus"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-annuus",
                "plant": "/api/v1/plants/helianthus-annuus",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 5203,
            "common_name": "Mexican sunflower",
            "slug": "tithonia-diversifolia",
            "scientific_name": "Tithonia diversifolia",
            "year": 1883,
            "bibliography": "Proc. Amer. Acad. Arts 19: 5 (1883)",
            "author": "(Hemsl.) A.Gray",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 372,
            "image_url": "https://bs.plantnet.org/image/o/4809dd2573b9fdf31138697adf5a8bc45a857d7b",
            "synonyms": [
                "Mirasolia diversifolia",
                "Helianthus quinquelobus",
                "Tithonia diversifolia subsp. glabriuscula",
                "Urbanisol tagetiflorus var. diversifolius"
            ],
            "genus": "Tithonia",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/tithonia-diversifolia",
                "plant": "/api/v1/plants/tithonia-diversifolia",
                "genus": "/api/v1/genus/tithonia"
            }
        },
        {
            "id": 18328,
            "common_name": "Maximilian's sunflower",
            "slug": "helianthus-maximiliani",
            "scientific_name": "Helianthus maximiliani",
            "year": 1835,
            "bibliography": "Index Seminum (GOET, Gottingensis) 1835: s.p. (1835)",
            "author": "Schrad.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/5c67108fa6d30d5dae668fa3364317c1cf97e98e",
            "synonyms": [
                "Helianthus dalyi",
                "Helianthus maximiliani var. paniculata",
                "Helianthus maximiliani var. asperrimus",
                "Helianthus maximiliani var. iubaris",
                "Helianthus maximiliani var. dalyi",
                "Helianthus maximiliani f. pallidus"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-maximiliani",
                "plant": "/api/v1/plants/helianthus-maximiliani",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 3666,
            "common_name": "Plains sunflower",
            "slug": "helianthus-petiolaris",
            "scientific_name": "Helianthus petiolaris",
            "year": 1821,
            "bibliography": "J. Acad. Nat. Sci. Philadelphia 2: 115 (1821)",
            "author": "Nutt.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/c246237df8f0b734b3ed7aa39e3624d67611e486",
            "synonyms": [
                "Helianthus annuus subsp. petiolaris"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-petiolaris",
                "plant": "/api/v1/plants/helianthus-petiolaris",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 12566,
            "common_name": "Divergent sunflower",
            "slug": "helianthus-divaricatus",
            "scientific_name": "Helianthus divaricatus",
            "year": 1753,
            "bibliography": "Sp. Pl.: 906 (1753)",
            "author": "L.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/564e7c09244dcfbf336c5784f63ec99c3cdb1bb6",
            "synonyms": [
                "Helianthus divaricatus var. angustifolius",
                "Helianthus divaricatus var. latifolius",
                "Helianthus divaricatus var. scaberrimus",
                "Helianthus truncatus",
                "Helianthus divaricatus var. ternatus",
                "Helianthus leiostemon"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-divaricatus",
                "plant": "/api/v1/plants/helianthus-divaricatus",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 4756,
            "common_name": "Hairy sunflower",
            "slug": "helianthus-hirsutus",
            "scientific_name": "Helianthus hirsutus",
            "year": 1820,
            "bibliography": "Ann. Nat.: 14 (1820)",
            "author": "Raf.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/39112913dfb3ee873e1b4e401a12c8d5f7673924",
            "synonyms": [
                "Helianthus diversifolius",
                "Helianthus hirsutus var. stenophyllus",
                "Helianthus hirsutus var. leoninus",
                "Helianthus stenophyllus",
                "Helianthus hispidulus",
                "Helianthus hirsutus var. trachyphyllus",
                "Helianthus leoninus"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-hirsutus",
                "plant": "/api/v1/plants/helianthus-hirsutus",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 24555,
            "common_name": "Beach sunflower",
            "slug": "helianthus-debilis",
            "scientific_name": "Helianthus debilis",
            "year": 1841,
            "bibliography": "Trans. Amer. Philos. Soc., ser. 2, 7: 367 (1841)",
            "author": "Nutt.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/cd8ffcff30938a227389d6960d400b0ebe9926e1",
            "synonyms": [
                "Helianthus annuus var. debilis"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-debilis",
                "plant": "/api/v1/plants/helianthus-debilis",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 16403,
            "common_name": "Swamp sunflower",
            "slug": "helianthus-angustifolius",
            "scientific_name": "Helianthus angustifolius",
            "year": 1753,
            "bibliography": "Sp. Pl.: 906 (1753)",
            "author": "L.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/a2b38eb816f4f4ba3b548cb0b0636fa02f605131",
            "synonyms": [
                "Leighia bicolor",
                "Discomela angustifolius",
                "Rudbeckia angustifolia",
                "Helianthus angustifolius var. nemorosus",
                "Coreopsis angustifolia",
                "Helianthus angustifolius var. planifolius"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-angustifolius",
                "plant": "/api/v1/plants/helianthus-angustifolius",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 19776,
            "common_name": "Common woolly sunflower",
            "slug": "eriophyllum-lanatum",
            "scientific_name": "Eriophyllum lanatum",
            "year": 1833,
            "bibliography": "Hort. Woburn.: 183 (1833)",
            "author": "(Pursh) J.Forbes",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 740,
            "image_url": "https://bs.plantnet.org/image/o/81e2b07cbc4fee925ddc718fcd9c702c9e2445b5",
            "synonyms": [
                "Bahia lanata",
                "Trichophyllum lanatum"
            ],
            "genus": "Eriophyllum",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/eriophyllum-lanatum",
                "plant": "/api/v1/plants/eriophyllum-lanatum",
                "genus": "/api/v1/genus/eriophyllum"
            }
        },
        {
            "id": 9148,
            "common_name": "Mexican-sunflower",
            "slug": "tithonia-rotundifolia",
            "scientific_name": "Tithonia rotundifolia",
            "year": 1917,
            "bibliography": "Contr. Gray Herb. 52: 41 (1917)",
            "author": "(Mill.) S.F.Blake",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 372,
            "image_url": "https://bs.plantnet.org/image/o/ca352d556784728fd59ec70545dd0652d3cd3943",
            "synonyms": [
                "Urbanisol heterophyllus",
                "Leighia speciosa",
                "Tithonia speciosa",
                "Verbesina szyszylowiczii",
                "Tagetes rotundifolia",
                "Tithonia vilmoriniana",
                "Tithonia aristata",
                "Tithonia tagetiflora",
                "Tithonia heterophylla",
                "Tithonia macrophylla",
                "Tithonia uniflora",
                "Urbanisol aristatus",
                "Urbanisol tagetiflorus var. speciosus",
                "Urbanisol tagetiflorus var. normalis",
                "Helianthus speciosus",
                "Urbanisol tagetiflorus"
            ],
            "genus": "Tithonia",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/tithonia-rotundifolia",
                "plant": "/api/v1/plants/tithonia-rotundifolia",
                "genus": "/api/v1/genus/tithonia"
            }
        },
        {
            "id": 215,
            "common_name": "Ashy sunflower",
            "slug": "helianthus-mollis",
            "scientific_name": "Helianthus mollis",
            "year": 1783,
            "bibliography": "Herb. Color. Amérique: t. 61 (1783)",
            "author": "Buc'hoz",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/1179fae3e07f953b288dfbfc400d1970552c9ada",
            "synonyms": [
                "Helianthus mollis var. cordatus",
                "Helianthus mollis f. flavidus"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-mollis",
                "plant": "/api/v1/plants/helianthus-mollis",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 3035,
            "common_name": "False sunflower",
            "slug": "heliopsis-helianthoides",
            "scientific_name": "Heliopsis helianthoides",
            "year": 1826,
            "bibliography": "Hort. Brit.: 487 (1826)",
            "author": "Sweet",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 160,
            "image_url": "https://bs.plantnet.org/image/o/d4256f84c20f567b879f92704f5e0dd3f164e157",
            "synonyms": [],
            "genus": "Heliopsis",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/heliopsis-helianthoides",
                "plant": "/api/v1/plants/heliopsis-helianthoides",
                "genus": "/api/v1/genus/heliopsis"
            }
        },
        {
            "id": 6181,
            "common_name": "Thin-leaf sunflower",
            "slug": "helianthus-decapetalus",
            "scientific_name": "Helianthus decapetalus",
            "year": 1753,
            "bibliography": "Sp. Pl.: 905 (1753)",
            "author": "L.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/6f465ea429606e284404c6394a37c474d6d3c3b7",
            "synonyms": [
                "Helianthus dodecapetalus",
                "Helianthus frondosus",
                "Helianthus polycephalus",
                "Helianthus decapetalus var. scrophulariifolius",
                "Helianthus tenuifolius",
                "Helianthus strumosus",
                "Viguiera prostrata",
                "Helianthus trachelifolius",
                "Helianthus decapetalus var. frondosus",
                "Helianthus prostratus",
                "Helianthus scrophulariifolius"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-decapetalus",
                "plant": "/api/v1/plants/helianthus-decapetalus",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 22245,
            "common_name": "Canyon sunflower",
            "slug": "venegasia-carpesioides",
            "scientific_name": "Venegasia carpesioides",
            "year": 1838,
            "bibliography": "Prodr. 6: 43 (1838)",
            "author": "DC.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 1447,
            "image_url": "https://bs.plantnet.org/image/o/e395e724ac8aec45aaaf63de9825e1bdadc022db",
            "synonyms": [
                "Venegasia deltoidea",
                "Parthenopsis maritima",
                "Venegasia carpesioides var. deltoidea"
            ],
            "genus": "Venegasia",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/venegasia-carpesioides",
                "plant": "/api/v1/plants/venegasia-carpesioides",
                "genus": "/api/v1/genus/venegasia"
            }
        },
        {
            "id": 28038,
            "common_name": "Tickseed-sunflower",
            "slug": "bidens-aristosa",
            "scientific_name": "Bidens aristosa",
            "year": 1893,
            "bibliography": "Bull. Torrey Bot. Club 20(7): 281 (1893)",
            "author": "Britton",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 18,
            "image_url": "https://bs.plantnet.org/image/o/e2760bfe004a3b8e77cbd47afe36d9d3e6b45853",
            "synonyms": [
                "Coreopsis aristosa",
                "Coreopsis aristata",
                "Diodonta aristosa",
                "Coreopsis aristota var. mutica",
                "Bidens aristosa var. mutica",
                "Bidens aristosa f. mutica",
                "Bidens aristosa var. typica",
                "Bidens aristosa var. fritcheyi",
                "Bidens aristosa f. fritcheyi"
            ],
            "genus": "Bidens",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/bidens-aristosa",
                "plant": "/api/v1/plants/bidens-aristosa",
                "genus": "/api/v1/genus/bidens"
            }
        },
        {
            "id": 8341,
            "common_name": "Western sunflower",
            "slug": "helianthus-occidentalis",
            "scientific_name": "Helianthus occidentalis",
            "year": 1836,
            "bibliography": "W. J. Med. Phys. Sci. 9: 577.  1836 (Suppl. cat. Ohio plants 13.  1836)",
            "author": "Riddell",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/04cdd3eca85aab15b866f69e3c4f17141ef4f0ac",
            "synonyms": [],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-occidentalis",
                "plant": "/api/v1/plants/helianthus-occidentalis",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 262,
            "common_name": "Sunflower",
            "slug": "mauranthemum-paludosum",
            "scientific_name": "Mauranthemum paludosum",
            "year": 1995,
            "bibliography": "Taxon 44(3): 377 (1995)",
            "author": "(Poir.) Vogt & Oberpr.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 149,
            "image_url": "https://bs.plantnet.org/image/o/7da4b529428e4b11d1cea80ff866f0bfe209acab",
            "synonyms": [
                "Leucanthemum paludosum",
                "Chrysanthemum paludosum",
                "Leucoglossum paludosum"
            ],
            "genus": "Mauranthemum",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/mauranthemum-paludosum",
                "plant": "/api/v1/plants/mauranthemum-paludosum",
                "genus": "/api/v1/genus/mauranthemum"
            }
        },
        {
            "id": 28166,
            "common_name": "Snowy sunflower",
            "slug": "helianthus-niveus",
            "scientific_name": "Helianthus niveus",
            "year": 1889,
            "bibliography": "Proc. Calif. Acad. Sci., ser. 2, 2: 173 (1889)",
            "author": "(Benth.) Brandegee",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/df3fc4d6edac9285b84c0ccc62fb520309b8ddd0",
            "synonyms": [
                "Encelia nivea",
                "Helianthus annuus var. niveus"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-niveus",
                "plant": "/api/v1/plants/helianthus-niveus",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 30663,
            "common_name": "Dark-eyed sunflower",
            "slug": "helianthus-atrorubens",
            "scientific_name": "Helianthus atrorubens",
            "year": 1753,
            "bibliography": "Sp. Pl.: 906 (1753)",
            "author": "L.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/551a4565cfea581fef1a4ffd041ea0154aea490c",
            "synonyms": [
                "Discomela atrorubens",
                "Helianthus atrorubens var. normalis",
                "Helianthus sparsifolius",
                "Discomela sparsiflorus",
                "Helianthus atrorubens var. alsodes"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-atrorubens",
                "plant": "/api/v1/plants/helianthus-atrorubens",
                "genus": "/api/v1/genus/helianthus"
            }
        },
        {
            "id": 23667,
            "common_name": "Wetland sunflower",
            "slug": "helianthus-heterophyllus",
            "scientific_name": "Helianthus heterophyllus",
            "year": 1834,
            "bibliography": "J. Acad. Nat. Sci. Philadelphia 7: 74 (1834)",
            "author": "Nutt.",
            "status": "accepted",
            "rank": "species",
            "family_common_name": "Aster family",
            "genus_id": 130,
            "image_url": "https://bs.plantnet.org/image/o/716addb37cf8883bffe882d8e729f559291269a1",
            "synonyms": [
                "Helianthus atrorubens subsp. heterophyllus",
                "Helianthus elongatus"
            ],
            "genus": "Helianthus",
            "family": "Asteraceae",
            "links": {
                "self": "/api/v1/species/helianthus-heterophyllus",
                "plant": "/api/v1/plants/helianthus-heterophyllus",
                "genus": "/api/v1/genus/helianthus"
            }
        }
    ],
    "links": {
        "self": "/api/v1/plants/search?q=Sunflower",
        "first": "/api/v1/plants/search?page=1&q=Sunflower",
        "next": "/api/v1/plants/search?page=2&q=Sunflower",
        "last": "/api/v1/plants/search?page=5&q=Sunflower"
    },
    "meta": {
        "total": 90
    }
}
```
Happy gardening with GreenThumb!
