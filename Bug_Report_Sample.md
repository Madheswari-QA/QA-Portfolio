# Bug Report Sample

Project: Sample E-commerce Website Login
Tester: Madheswari B J

## Bug ID : BUG_01
Module: Login
Title: Account does not lock after 7 failed login attempts
Severity: High
Priority: High
Status: Open
Reported By: Madheswari BJ

#Test Case ID: TC_08
Steps to Reproduce:
1. Open Login Page
2. Enter valid Username
3. Enter wrong Password
4. Click Login
5. Repeat Steps 3 and 4 for 7 times

Test Data: Username: madheswari.qa@test.com, Password: 1589546

Expected Output: After 7 failed attempts, account should lock and display "Account Locked Please contact our customer service to unlock"

Actual Output: Account did not lock. User can still try unlimited times.

Evidence: Screenshot attached / Test Case TC_08 marked as Fail

Impact: Any attacker can try unlimited passwords. This is a security threat.

Suggestion: Lock account after 7 failed attempts and show "Account Locked Please contact our customer service to unlock"
