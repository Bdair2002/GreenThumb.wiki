### ### ## # # Usage

Welcome to the GreenThumb usage guide! This page will help you understand how to use the GreenThumb application, including accessing various features and endpoints.

## Table of Contents

1. [Accessing the Application](#accessing-the-application)
2. [User Registration and Authentication](#user-registration-and-authentication)
3. [Managing Plants](#managing-plants)
4. [Watering Schedule](#watering-schedule)
5. [API Endpoints](#api-endpoints)

## Accessing the Application

Once you have set up and started the application as described in the Home page, you can access it by using `http://localhost:3000` in your postman or any API testing tool.

## API Endpoints

GreenThumb provides several RESTful API endpoints to interact with the system programmatically. Below are some of the key endpoints:

### User Endpoints

- **Register a new user:**
  - `POST /GreenThumb/v1/users/signup`
  - Request body: 
`{  
    "username": "Bdair2002",  
    "firstname": "Maohammad",  
    "lastname": "Bdair",  
    "email": "bdair@email.com",  
    "password": "12345",  
    "passwordconfirm": "12345"  
}`  
  - Response: 
`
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
`

- **Login:**
  - `POST /GreenThumb/v1/users/login`
  - Request body: `{
    "email": "bdair@email.com",
    "password": "12345"
}`
  - Response : {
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

- **Forget Password:**
  - `POST /GreenThumb/v1/users/forgotPassword`
  - Request body: `{"email" : "bdair@email.com"}`
  - Response: `{
    "status": "success",
    "message": "Token sent to email!"
}`

- **Reset Password:**
  - `POST /GreenThumb/v1/users/resetPassword`
  - Request body: `{
    "password" : "123",
    "passwordconfirm": "123"
}`
  - Response: `{
    "status": "success",
    "message": "Token sent to email!"
}`

### Plant Endpoints

- **Get all plants:**
  - `GET /api/plants`
  - Response: List of plants

- **Add a new plant:**
  - `POST /api/plants`
  - Request body: `{ "name": "Plant Name", "species": "Plant Species", "wateringSchedule": "Schedule" }`

- **Update a plant:**
  - `PUT /api/plants/:id`
  - Request body: `{ "name": "Updated Name", "species": "Updated Species", "wateringSchedule": "Updated Schedule" }`

- **Delete a plant:**
  - `DELETE /api/plants/:id`
  - Response: Status message

Happy gardening with GreenThumb!
