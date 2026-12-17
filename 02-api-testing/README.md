# API Testing – Postman

## Project Overview

This project demonstrates API testing using Postman. The objective was to practise sending HTTP requests, checking server responses and validating API behaviour using automated test assertions.

## Tools Used

- Postman
- JSONPlaceholder API
- Postman Echo API
- JavaScript assertions
- GitHub

## Test Coverage

| HTTP Method | Test | Expected Result |
|---|---|---|
| GET | Retrieve all users | 200 OK |
| GET | Retrieve a single user | 200 OK |
| POST | Submit a new request | Successful response |
| PUT | Update a post | 200 OK |
| DELETE | Delete a post | 200 OK |
| GET | Request invalid endpoint | 404 Not Found |
| GET | Request non-existent user | 404 Not Found |

## Automated Testing

Postman test scripts were used to validate:

- HTTP status codes
- Response data structure
- Required fields such as ID, name and email
- Submitted data in POST responses
- Updated information in PUT responses
- Expected error responses

## APIs Used

**JSONPlaceholder:** Used for GET, PUT and DELETE practice requests. These are simulated operations; changes are not permanently stored.

**Postman Echo:** Used for POST testing. The service returns the submitted request data for inspection rather than creating a permanent resource.

## Learning Outcomes

Through this project, I practised:

- Working with REST API requests
- Understanding HTTP methods and status codes
- Writing automated API assertions
- Performing positive and negative testing
- Validating JSON responses
- Identifying expected versus unexpected behaviour

## Project Status

Completed as a learning and portfolio project.
