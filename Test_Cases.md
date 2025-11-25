# Instagram Login Test Cases

## Test Data Used
| Username/Email       | Password        | Expected Outcome         | Notes                                   |
| :------------------- | :-------------- | :----------------------- | :-------------------------------------- |
| testuser@example.com | Password123!    | Successful Login         | Valid credentials                       |
| nonexistent@mail.com | Password123!    | Invalid Credentials Error | Non-existent user email                 |
| testuser@example.com | wrongpassword   | Invalid Credentials Error | Valid email, incorrect password         |
|                      | Password123!    | Empty Field Error        | Empty username/email field              |
| testuser@example.com |                 | Empty Field Error        | Empty password field                    |
| testuser             | Password123!    | Successful Login         | Valid username (not email)              |

## Test Cases

### TC_LOGIN_001: Successful Login with Valid Email and Password
-   **Test Case ID:** IG_LOGIN_TC_001
-   **Test Case Title:** Verify successful login with valid email and password.
-   **Preconditions:**
    -   User has an active Instagram account with email `testuser@example.com` and password `Password123!`.
    -   Browser cache/cookies are cleared.
    -   Instagram login page (`https://www.instagram.com/accounts/login/`) is open.
-   **Steps:**
    1.  Enter `testuser@example.com` into the "Phone number, username, or email" field.
    2.  Enter `Password123!` into the "Password" field.
    3.  Click the "Log in" button.
-   **Expected Result:** User is successfully logged in and redirected to the Instagram home feed. (Screenshot: `successful_login.png`)

### TC_LOGIN_002: Successful Login with Valid Username and Password
-   **Test Case ID:** IG_LOGIN_TC_002
-   **Test Case Title:** Verify successful login with valid username and password.
-   **Preconditions:**
    -   User has an active Instagram account with username `testuser` and password `Password123!`.
    -   Browser cache/cookies are cleared.
    -   Instagram login page (`https://www.instagram.com/accounts/login/`) is open.
-   **Steps:**
    1.  Enter `testuser` into the "Phone number, username, or email" field.
    2.  Enter `Password123!` into the "Password" field.
    3.  Click the "Log in" button.
-   **Expected Result:** User is successfully logged in and redirected to the Instagram home feed.

### TC_LOGIN_003: Login with Invalid Email
-   **Test Case ID:** IG_LOGIN_TC_003
-   **Test Case Title:** Verify error message for login with invalid/non-existent email.
-   **Preconditions:**
    -   Browser cache/cookies are cleared.
    -   Instagram login page (`https://www.instagram.com/accounts/login/`) is open.
-   **Steps:**
    1.  Enter `nonexistent@mail.com` into the "Phone number, username, or email" field.
    2.  Enter `Password123!` into the "Password" field.
    3.  Click the "Log in" button.
-   **Expected Result:** An error message "Sorry, your password was incorrect. Please double-check your password." or similar indicating invalid credentials is displayed. (Screenshot: `invalid_credentials_error.png`)

### TC_LOGIN_004: Login with Invalid Password
-   **Test Case ID:** IG_LOGIN_TC_004
-   **Test Case Title:** Verify error message for login with correct email but invalid password.
-   **Preconditions:**
    -   User has an active Instagram account with email `testuser@example.com`.
    -   Browser cache/cookies are cleared.
    -   Instagram login page (`https://www.instagram.com/accounts/login/`) is open.
-   **Steps:**
    1.  Enter `testuser@example.com` into the "Phone number, username, or email" field.
    2.  Enter `wrongpassword` into the "Password" field.
    3.  Click the "Log in" button.
-   **Expected Result:** An error message "Sorry, your password was incorrect. Please double-check your password." is displayed. (Screenshot: `invalid_credentials_error.png`)

### TC_LOGIN_005: Login with Empty Username/Email Field
-   **Test Case ID:** IG_LOGIN_TC_005
-   **Test Case Title:** Verify error/behavior when attempting login with an empty username/email field.
-   **Preconditions:**
    -   Browser cache/cookies are cleared.
    -   Instagram login page (`https://www.instagram.com/accounts/login/`) is open.
-   **Steps:**
    1.  Leave the "Phone number, username, or email" field empty.
    2.  Enter `Password123!` into the "Password" field.
    3.  Click the "Log in" button.
-   **Expected Result:** The "Log in" button remains disabled, or an error message "Please enter a username or email." is displayed. (Screenshot: `empty_fields_error.png`)

### TC_LOGIN_006: Login with Empty Password Field
-   **Test Case ID:** IG_LOGIN_TC_006
-   **Test Case Title:** Verify error/behavior when attempting login with an empty password field.
-   **Preconditions:**
    -   Browser cache/cookies are cleared.
    -   Instagram login page (`https://www.instagram.com/accounts/login/`) is open.
-   **Steps:**
    1.  Enter `testuser@example.com` into the "Phone number, username, or email" field.
    2.  Leave the "Password" field empty.
    3.  Click the "Log in" button.
-   **Expected Result:** The "Log in" button remains disabled, or an error message "Please enter your password." is displayed. (Screenshot: `empty_fields_error.png`)

### TC_LOGIN_007: Verify "Forgot password?" Link
-   **Test Case ID:** IG_LOGIN_TC_007
-   **Test Case Title:** Verify navigation to "Forgot password?" page.
-   **Preconditions:**
    -   Instagram login page (`https://www.instagram.com/accounts/login/`) is open.
-   **Steps:**
    1.  Click on the "Forgot password?" link.
-   **Expected Result:** User is redirected to the password reset page. (Screenshot: `forgot_password_page.png`)

### TC_LOGIN_008: Verify "Sign up" Link
-   **Test Case ID:** IG_LOGIN_TC_008
-   **Test Case Title:** Verify navigation to "Sign up" page.
-   **Preconditions:**
    -   Instagram login page (`https://www.instagram.com/accounts/login/`) is open.
-   **Steps:**
    1.  Click on the "Sign up" link.
-   **Expected Result:** User is redirected to the registration page.
