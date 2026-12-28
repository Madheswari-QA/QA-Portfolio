# API Testing Test Cases

Project: Sample API Testing using JSONPlaceholder
Tester: Madheswari BJ
Tool: Postman
Base URL: https://jsonplaceholder.typicode.com

## Test Case ID : API_01
Module: API Testing
Scenario: Verify GET all users API
Steps: 1. Open Postman 2. Select GET 3. Enter URL https://jsonplaceholder.typicode.com/users 4. Click Send
Test Data: URL: https://jsonplaceholder.typicode.com/users
Expected Output: Status Code should be 200 OK and user list should display
Actual Output: Status Code 200 OK and user list displayed
Result: Pass

## Test Case ID : API_02
Module: API Testing
Scenario: Verify GET single user API
Steps: 1. Open Postman 2. Select GET 3. Enter URL https://jsonplaceholder.typicode.com/users/1 4. Click Send
Test Data: User ID: 1
Expected Output: Status Code should be 200 OK and single user details should display
Actual Output: Status Code 200 OK and single user displayed
Result: Pass

## Test Case ID : API_03
Module: API Testing
Scenario: Verify GET user with invalid ID
Steps: 1. Open Postman 2. Select GET 3. Enter URL https://jsonplaceholder.typicode.com/users/999 4. Click Send
Test Data: User ID: 999
Expected Output: Status Code should be 404 Not Found and empty object should display
Actual Output: Status Code 404 Not Found and empty object displayed
Result: Pass

## Test Case ID : API_04
Module: API Testing
Scenario: Verify POST create user API
Steps: 1. Open Postman 2. Select POST 3. Enter URL https://jsonplaceholder.typicode.com/users 4. Enter Body in raw JSON 5. Click Send
Test Data: Body: {"name": "Madheswari", "username": "madheswari_qa", "email": "madheswari.qa@test.com"}
Expected Output: Status Code should be 201 Created and new user ID should display
Actual Output: Status Code 201 Created and new user ID 11 displayed
Result: Pass

## Test Case ID : API_05
Module: API Testing
Scenario: Verify PUT update user API
Steps: 1. Open Postman 2. Select PUT 3. Enter URL https://jsonplaceholder.typicode.com/users/1 4. Enter Body in raw JSON 5. Click Send
Test Data: Body: {"name": "Madheswari Updated", "email": "madheswari.qa@test.com"}
Expected Output: Status Code should be 200 OK and updated data should display
Actual Output: Status Code 200 OK and updated data displayed
Result: Pass

## Test Case ID : API_06
Module: API Testing
Scenario: Verify DELETE user API
Steps: 1. Open Postman 2. Select DELETE 3. Enter URL https://jsonplaceholder.typicode.com/users/1 4. Click Send
Test Data: User ID: 1
Expected Output: Status Code should be 200 OK and empty object should display
Actual Output: Status Code 200 OK and empty object displayed
Result: Pass

## Test Case ID : API_07
Module: API Testing
Scenario: Verify response time of GET API
Steps: 1. Open Postman 2. Select GET 3. Enter URL https://jsonplaceholder.typicode.com/users 4. Click Send 5. Check Time
Test Data: URL: https://jsonplaceholder.typicode.com/users
Expected Output: Response time should be less than 2000 ms
Actual Output: Response time was 480 ms
Result: Pass

## Test Case ID : API_08
Module: API Testing
Scenario: Verify POST should not create with wrong format JSON data
Steps: 1. Open Postman 2. Select POST 3. Enter URL https://jsonplaceholder.typicode.com/users 4. Enter Body in raw JSON 5. Click Send
Test Data: Body: {"name": "Madheswari", "username": "madheswari_qa" "email": "madheswari.qa@test.com"}
Expected Output: Status Code should be 400 should display Bad Request
Actual Output: Status Code 400 and displayed Bad Request
Result: Pass

## Test Case ID : API_09
Module: API Testing
Scenario: Verify GET single user API
Steps: 1. Open Postman 2. Select GET 3. Enter URL https://jsonplaceholder.typicode.com/users/1(space) 4. Click Send
Test Data: User ID: 1(space)
Expected Output: Status Code should be 404 Not Found and empty object should display
Actual Output: Status Code 404 Not Found and empty object displayed
Result: Pass

## Test Case ID : API_10
Module: API Testing
Scenario: Verify DELETE same user twice - Send request multiple times
Steps: 1. Open Postman 2. Select DELETE 3. Enter URL https://jsonplaceholder.typicode.com/users/1 4. Click Send 4 times for same URL frequently
Test Data: User ID: 1, Method: DELETE, Send 4 times frequently
Expected Output: Status Code should be 429 Too many Requests
Actual Output: Status Code 429 Too many Requests
Result: Pass

## Test Case ID : API_11
Module: API Testing
Scenario: Verify GET Todos with Multiple Query Params - Filter by User and Status
Steps: 1. Open Postman 2. Select GET 3. Enter URL https://jsonplaceholder.typicode.com/todos?userId=1&completed=false 4. Click Send
Test Data: Query Params: userId=1, completed=false
Expected Output: Status Code should be 200 OK and Response should show only Todos where userId=1 and completed=false
Actual Output: Status Code 200 OK and Response showed only User 1's Not Completed Todos
Result: Pass
