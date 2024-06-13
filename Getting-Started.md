Welcome to the GreenThumb usage guide! This page will help you understand how to use the GreenThumb application, including accessing various features and endpoints.

## Table of Contents

1. [Accessing the Application](#accessing-the-application)
2. [API Endpoints](#api-endpoints)
3. [Managing Plants](#managing-plants)
4. [Watering Schedule](#watering-schedule)
5. [API Endpoints](#api-endpoints)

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
  - `POST /GreenThumb/v1/users/resetPassword`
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

- **Update Password:**
  - `POST /GreenThumb/v1/users/updatePassword`
  - Request body:
```json
{
    "password" : "123",
    "passwordconfirm": "123"
}
```
  - Response:  

### Plant Endpoints

- **Get all plants:**
  - `GET /api/plants`




- **Delete a plant:**
  - `DELETE /api/plants/:id`
  - Response: Status message

### Events Endpoints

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
    "Garden_ID": "id",
    "Volunteers":"num",
    "Description": "description"
}
```
  - Response: Status message

- **Delete an event:**
  - `DELETE /GreenThumb/v1/events/:id`
  - Request body: Empty
  - Response: Status message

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
                "Tools": "machine 5",
                "Sold": false,
                "Description": "machine5 for sale",
                "createdAt": "2024-06-13T21:28:42.000Z",
                "updatedAt": "2024-06-13T21:28:42.000Z"
            }
        ]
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
Happy gardening with GreenThumb!
