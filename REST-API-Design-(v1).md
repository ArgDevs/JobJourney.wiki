# REST API Design for JobJourney (v1)

This page outlines the REST API endpoints for "JobJourney" version 1, detailing the structure and usage of each endpoint. These endpoints allow interaction with the application's core functionalities, including authentication, managing job applications, job leads, and interview preparations.

## Base URL

All API requests are made to the base URL, with the version number included in the path:

 http://localhost:8000/


## Authentication

### Login
- **POST** `/v1/auth/login`
  - Authenticates a user and returns a token.

### Register
- **POST** `/v1/auth/register`
  - Registers a new user.

## Users

### Get Current User
- **GET** `/v1/users/me`
  - Retrieves details of the currently authenticated user.

### Update User
- **PUT** `/v1/users/me`
  - Updates details of the current user.

## Job Applications

### List Applications
- **GET** `/v1/applications`
  - Retrieves a list of job applications for the authenticated user.

### Create Application
- **POST** `/v1/applications`
  - Creates a new job application.

### Get Application
- **GET** `/v1/applications/{applicationId}`
  - Retrieves a specific job application.

### Update Application
- **PUT** `/v1/applications/{applicationId}`
  - Updates a specific job application.

### Delete Application
- **DELETE** `/v1/applications/{applicationId}`
  - Deletes a specific job application.

## Job Leads

### List Leads
- **GET** `/v1/leads`
  - Retrieves a list of job leads for the authenticated user.

### Create Lead
- **POST** `/v1/leads`
  - Creates a new job lead.

### Get Lead
- **GET** `/v1/leads/{leadId}`
  - Retrieves a specific job lead.

### Update Lead
- **PUT** `/v1/leads/{leadId}`
  - Updates a specific job lead.

### Delete Lead
- **DELETE** `/v1/leads/{leadId}`
  - Deletes a specific job lead.

## Interview Preparations

### List All Preparations
- **GET** `/v1/preparations`
  - Retrieves all interview preparations, optionally filtered by `applicationId`.

### Create Preparation
- **POST** `/v1/preparations`
  - Creates new interview preparation material, including `applicationId` in the request body.

### Get Preparation
- **GET** `/v1/preparations/{preparationId}`
  - Retrieves specific interview preparation material.

### Update Preparation
- **PUT** `/v1/preparations/{preparationId}`
  - Updates specific interview preparation material.

### Delete Preparation
- **DELETE** `/v1/preparations/{preparationId}`
  - Deletes specific interview preparation material.

## Filtering Preparations by Application

- **GET** `/v1/preparations?applicationId={applicationId}`
  - Lists interview preparations associated with a specific job application.

## Response Status Codes

The API uses standard HTTP response status codes to indicate the success or failure of requests.

## Security Considerations

- Ensure communication over secure channels in production environments.
- Authentication and authorization are required for accessing sensitive endpoints.


