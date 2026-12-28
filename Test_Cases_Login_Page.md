# Test Cases for Login Page

Project: Sample E-commerce Website Login
Tester: Madheswari B J

##Test Case ID : TC_01
Module: Login
Scenario: Verify login with valid credentials
Steps: 1. Enter valid Username 2. Enter correct Password 3. Click Login 
Test Data: Username: madheswari.qa@test.com, Password: Test@1234
Expected Output: User should be allowed to login and reach Home Page.
Actual Output: Logged in and reached Home Page.
Result: Pass

##Test Case ID : TC_02
Module: Login
Scenario: Verify login with valid Username and incorrect Password
Steps: 1. Enter valid Username 2. Enter incorrect Password 3. Click Login 
Test Data: Username: madheswari.qa@test.com, Password: test@1234
Expected Output: User should not be allowed to login and Display "Username or Password is wrong".
Actual Output: Error message showed : "Username or Password is wrong"
Result: Pass

##Test Case ID : TC_03
Module: Login
Scenario: Verify login with invalid Username and Password
Steps: 1. Enter invalid Username 2. Enter Password 3. Click Login 
Test Data: Username: mad123456@test.com, Password: Test@1234
Expected Output: User should not be allowed to login and Display "Username does not exist"
Actual Output: Error message showed : "Username does not exist"
Result: Pass

##Test Case ID : TC_04
Module: Login
Scenario: Verify login with random Username and Password
Steps: 1. Enter random Username 2. Enter Password 3. Click Login 
Test Data: Username: madhes.qa@test.com, Password: Test@1234
Expected Output: User should not be allowed to login and Display "Username or Password is wrong"
Actual Output: Error message showed : "Username or Password is wrong"
Result: Pass

##Test Case ID : TC_05
Module: Login
Scenario: Verify login with blank Username field and Password
Steps: 1. Leave Username field blank 2. Enter Password 3. Click Login 
Test Data: Username:, Password: Test@1234
Expected Output: User should not be allowed to login and Display "Enter Username"
Actual Output: Error message showed : "Enter Username"
Result: Pass

##Test Case ID : TC_06
Module: Login
Scenario: Verify login with valid Username and blank Password
Steps: 1. Enter valid Username 2. Leave Password field blank 3. Click Login 
Test Data: Username: madheswari.qa@test.com, Password:
Expected Output: User should not be allowed to login and Display "Enter Password"
Actual Output: Error message showed : "Enter Password"
Result: Pass

##Test Case ID : TC_07
Module: Login
Scenario: Verify login with valid Username and Password with space
Steps: 1. Enter valid Username 2. Enter only single space in Password 3. Click Login 
Test Data: Username: madheswari.qa@test.com, Password:  
Expected Output: User should not be allowed to login and Display "Username or Password is wrong"
Actual Output: Error message showed : "Username or Password is wrong"
Result: Pass

##Test Case ID : TC_08
Module: Login
Scenario: Verify automatic account lock after 7 wrong attempts
Steps: 1. Enter valid Username 2. Enter incorrect Password 3. Click Login
Test Data: Username: madheswari.qa@test.com, Password: 1589546
Expected Output: User should not be allowed to login and Display "Account Locked Please contact our customer service to unlock"
Actual Output: Account didn't lock and the user can still attempt to login.
Result: Fail
