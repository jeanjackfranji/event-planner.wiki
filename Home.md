Welcome to the event-planner wiki!

Outline:

* [Project Overview](#project-overview)
* [List the technologies and frameworks used in the project](#technologies-used)
* [Architecture](#architecture)
* [Database Design](#database-design)
* [UI Screenshots & Features](#features)
* Modules and Components
* User Roles and Permissions
* Implementation Details
* Deployment
* Future Enhancements
* Conclusion

# Project Overview

The purpose of this project is to showcase the different use cases of a booking system for events. The full-stack project includes a frontend and backend capabilities for creating events, sponsors, speakers, surveys, attendees that can register/check-in for events and fill out the survey.

# Technologies used
1. The project is developed using Python 3.9 and above and implementing Django Framework for Web development.
2. Frontend: HTML/CSS/JavaScript, Fomantic UI (Previously known as Semantic UI).
3. Database used for Testing: SQLite.
4. Database used for Production: PostgresDB.
5. Testing Coverage: coverage library for Python
6. Github Actions for CI/CD.
7. Linting, Formatting: Black, pylint

# Architecture

## Overview
The architecture of the event planner project follows a typical client-server model, where the frontend interacts with the backend server to perform various actions related to event management. The application is built using a modern web development stack, including Django for the backend and HTML/CSS/JavaScript/Fomantic UI for the frontend.

## Frontend
The frontend of the event planner project consists of HTML, CSS, and JavaScript code that runs in the user's web browser. It provides the user interface for interacting with the application and includes components for viewing events, registering for events, taking surveys, creating events as super admin, and other related functionalities.

Example:

HTML Templates: Render dynamic content using Django templates to display events, forms, and user interfaces.
CSS Stylesheets: Apply styles to HTML elements to enhance the visual appearance and user experience.
JavaScript: Implement client-side interactions such as form validation, AJAX requests, and dynamic UI updates.

## Backend
The backend of the event planner project is built using Django, a high-level Python web framework. It handles requests from the frontend, processes data, interacts with the database, and performs business logic related to event management.

Example:

* Views: Define Django views to handle HTTP requests, retrieve data from the database, and render HTML templates.
* Models: Define Django models to represent database tables and define the structure of event-related data such as events, speakers, surveys, etc.
* Forms: Create Django forms to validate user input and handle form submissions for event registration, survey responses, etc.
* Controllers/Handlers: Implement logic to process user actions such as event registration, check-in, survey responses, etc.

## Database
The database stores persistent data for the event planner project. It is used to store information about events, users, survey responses, and other related data. The project uses a relational database management system (RDBMS) such as PostgreSQL to store structured data.

## Communication
Communication between the frontend and backend occurs via HTTP requests and responses. The frontend sends requests to the backend to perform actions such as retrieving event data, registering for events, submitting survey responses, etc. The backend processes these requests, interacts with the database, and sends back appropriate responses to the frontend.

Example:

* GET Requests: Used to retrieve event data, user details, survey questions, etc.
* POST Requests: Used to submit form data such as event registrations, survey responses, etc.
* Response Formats: Responses are typically sent in JSON or HTML format depending on the request type and client requirements.

## Scalability and Performance
The architecture of the event planner project is designed to be scalable and performant, allowing it to handle a large number of users and events efficiently. Techniques such as database indexing, caching, and load balancing can be employed to improve performance as the application grows.

Example:
* Database Indexing: Index frequently queried fields to improve database query performance.
* Caching: Use caching mechanisms such as Django's caching framework or external caching services to cache frequently accessed data and reduce database load.
* Load Balancing: Distribute incoming requests across multiple server instances to distribute the workload and improve response times.

## Security
Security is a critical aspect of the architecture, and measures are implemented to protect user data, prevent unauthorized access, and mitigate common web application security threats such as cross-site scripting (XSS), cross-site request forgery (CSRF), and SQL injection.

Example:
User Authentication: Implement user authentication and authorization using Django's built-in authentication system or third-party libraries such as OAuth.
Input Validation: Validate user input to prevent SQL injection attacks and ensure data integrity.
HTTPS: Use HTTPS to encrypt data transmitted between the client and server, preventing eavesdropping and data tampering.
CSRF Protection: Implement CSRF protection mechanisms to prevent CSRF attacks by validating request tokens.

## Example Scenario: User Registers for an Event
* The user navigates to the event registration page on the frontend.
* The frontend sends a GET request to the backend to retrieve event details and registration information.
* The backend processes the request, retrieves event data from the database, and sends back a JSON response containing the required information.
* The user fills out the registration form and submits it.
* The frontend sends a POST request to the backend with the registration data.
* The backend validates the user input, creates a new registration record in the database, and sends back a success response to the frontend.
* The frontend displays a confirmation message to the user, indicating that the registration was successful.

## Conclusion
The architecture of the event planner project follows best practices for building modern web applications, including a clear separation of concerns between the frontend and backend, scalable database design, and robust security measures. By adhering to these principles, the project aims to provide a reliable, efficient, and user-friendly platform for event management.

# Database Design

Below you will find an ER Diagram explaining the different entities as well as their relationships:

![ER Diagram](https://github.com/jeanjackfranji/event-planner/blob/main/resources/ER_Diagram.png)

# Features

## Login Page:

![Login Page](https://github.com/jeanjackfranji/event-planner/blob/main/resources/Login.png)

## Events List:

![Events List](https://github.com/jeanjackfranji/event-planner/blob/main/resources/EventList.png)

## Event Details:

### Overview Tab:

![Overview](https://github.com/jeanjackfranji/event-planner/blob/main/resources/EventDetailsOverview.png)

### Admin Tab:

![Overview](https://github.com/jeanjackfranji/event-planner/blob/main/resources/EventDetailsAdminTab.png)

### Agenda Tab:

![Overview](https://github.com/jeanjackfranji/event-planner/blob/main/resources/EventDetailsAgenda.png)