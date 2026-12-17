# API Testing – Test Results

## Test Environment

- Tool: Postman
- APIs: JSONPlaceholder and Postman Echo
- Test type: Manual API testing with automated assertions

## Test Execution Results

| Test ID | Test Scenario | Expected Result | Actual Result |
|---|---|---|---|
| API-001 | Retrieve all users | 200 OK | 200 OK |
| API-002 | Retrieve a single user | 200 OK | 200 OK |
| API-003 | Submit data using POST | Successful response | 200 OK |
| API-004 | Update a post using PUT | 200 OK | 200 OK |
| API-005 | Delete a post using DELETE | 200 OK | 200 OK |
| API-006 | Request invalid endpoint | 404 Not Found | 404 Not Found |
| API-007 | Request non-existent user | 404 Not Found | 404 Not Found |

## Automated Assertions

Test scripts were created to validate:

- Response status codes
- JSON response structure
- Required user properties
- Submitted POST data
- Updated PUT data
- Expected error responses

## Observations

- Successful GET requests returned user information.
- POST testing returned the submitted data through Postman Echo.
- PUT and DELETE requests returned successful responses through JSONPlaceholder.
- Invalid endpoint and non-existent user requests returned 404 responses as expected.

## Limitations

JSONPlaceholder is a demonstration API. PUT and DELETE operations simulate changes and do not permanently modify its stored data. Postman Echo reflects submitted request data rather than storing a new resource.

## Conclusion

This project provided practical experience in API testing, HTTP methods, response validation, automated assertions and negative testing.
