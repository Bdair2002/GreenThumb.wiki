# Usage

Welcome to the GreenThumb usage guide! This page will help you understand how to use the GreenThumb application, including accessing various features and endpoints.

## Table of Contents

1. [Accessing the Application](#accessing-the-application)
2. [User Registration and Authentication](#user-registration-and-authentication)
3. [Managing Plants](#managing-plants)
4. [Watering Schedule](#watering-schedule)
5. [API Endpoints](#api-endpoints)

## Accessing the Application

Once you have set up and started the application as described in the [Setup Guide](#), you can access it by navigating to `http://localhost:3000` in your web browser.

## User Registration and Authentication

### Registration

To register a new user account, follow these steps:

1. Navigate to the registration page at `http://localhost:3000/register`.
2. Fill in the required details (username, email, password).
3. Submit the form to create your account.

### Login

To log in to your account, follow these steps:

1. Navigate to the login page at `http://localhost:3000/login`.
2. Enter your registered email and password.
3. Submit the form to log in.

## Managing Plants

### Adding a New Plant

1. Log in to your account.
2. Navigate to the "Add Plant" page at `http://localhost:3000/plants/new`.
3. Fill in the details of your plant (name, species, watering schedule, etc.).
4. Submit the form to add the plant to your collection.

### Viewing Your Plants

1. Log in to your account.
2. Navigate to the "My Plants" page at `http://localhost:3000/plants`.
3. You will see a list of all the plants you have added, along with their details.

### Editing Plant Information

1. Navigate to the "My Plants" page at `http://localhost:3000/plants`.
2. Click on the "Edit" button next to the plant you wish to update.
3. Update the necessary details and submit the form to save changes.

### Deleting a Plant

1. Navigate to the "My Plants" page at `http://localhost:3000/plants`.
2. Click on the "Delete" button next to the plant you wish to remove.
3. Confirm the deletion in the prompt.

## Watering Schedule

GreenThumb helps you keep track of your plant's watering schedule. Each plant can have a customized watering schedule, and you will receive reminders based on this schedule.

### Viewing Watering Schedule

1. Log in to your account.
2. Navigate to the "Watering Schedule" page at `http://localhost:3000/watering-schedule`.
3. You will see a calendar view with upcoming watering dates for your plants.

### Updating Watering Schedule

1. Navigate to the "Edit Plant" page for the specific plant.
2. Update the watering schedule details.
3. Submit the form to save changes.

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

For detailed information about all available API endpoints, refer to the [API Documentation](#).

## Conclusion

We hope this guide helps you get started with using the GreenThumb application. If you have any questions or run into any issues, please refer to the [FAQ](#) or [Contact Support](#).

Happy gardening with GreenThumb!
