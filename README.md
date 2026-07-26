
# DummyJSON API Automation Tests

This repository contains automated API test suites built with Postman for testing authentication and product endpoints on DummyJSON.

## Included Tests
- **POST Login API:** Validates JWT access token generation and HTTP 200 status.
- **GET User Profile:** Asserts profile data fields, response time, and content headers.
- **GET Products / Single Product:** Validates schema structure and product data availability.

## How to Run
1. Clone this repository.
2. Import `API_Testing_Collection.json` into Postman.
3. Import `MyEnv1.postman_environment.json` as the environment.
4. Run the collection using Postman Collection Runner or Newman CLI.
