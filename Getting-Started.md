# Usage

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
  - `POST /api/register`
  - Request body: `{ "username": "user", "email": "user@example.com", "password": "password" }`

- **Login:**
  - `POST /api/login`
  - Request body: `{ "email": "user@example.com", "password": "password" }`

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
