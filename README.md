# DummyJSON API Automation Tests

This repository contains an automated API testing project built with Postman to demonstrate end-to-end API testing workflows, environment variable management, and response assertion scripts.

---

## Key Features & Highlights

* **Auth Handling:** Implemented login workflows to authenticate users and securely access protected API endpoints.
* **Token Usage:** Automatically extracted JWT access tokens post-login and reused them across subsequent requests via environment variables (`pm.environment.set` / `pm.environment.get`).
* **Basic Validation:** Wrote automated post-response test scripts verifying status codes (`200 OK`), response times, and content-type headers.
* **Dynamic Data Extraction:** Extracted dynamic values (e.g., user profiles, product IDs, tokens) from JSON response bodies to pass between chained requests.
* **Real-World API Security Testing:** Simulated industry-standard patterns for how secured, bearer-token-protected REST APIs are tested in actual production environments.

---

## Included Test Suites

1. **POST /auth/login**
   * Authenticates user credentials.
   * Dynamically stores `accessToken` into environment variables.
2. **GET /auth/me**
   * Verifies authenticated access using the stored Bearer Token.
   * Asserts status code 200, response time limit, and user payload fields.
3. **GET /products**
   * Validates product listing endpoints and data schema structure.
4. **GET /products/1**
   * Validates single product retrieval and response payload integrity.

---

## Results Screenshots

📸 **[View Test Execution Screenshots](./Result_Screenshots/)**

All test execution screenshots, runner results, and pass/fail assertion proofs are saved in the **[`/Result_Screenshots`](./Result_Screenshots/)** folder.

* Visit the [`/Result_Screenshots`](./Result_Screenshots/) directory to view detailed visual logs of all API test executions.

---
