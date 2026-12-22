## Test Cases

### Test Case 1 — Login page shows Email, Password, and Log in button

- Preconditions:
  - The user is logged out.
- Tags: happy-path
- Covers: AC #1
- Steps:
  1. Navigate to the /login page.
  2. Observe the form elements on the page.
- Expected Result:
  - The /login page loads.
  - The page shows an "Email" field, a "Password" field (hidden as dots) and a "Log in" button.

### Test Case 2 — Correct email and password takes user to /dashboard

- Preconditions:
  - A registered user account exists with a known email and password.
  - The user is logged out.
- Tags: happy-path
- Covers: AC #2
- Steps:
  1. Navigate to the /login page.
  2. Enter the registered user's correct email in the "Email" field.
  3. Enter the registered user's correct password in the "Password" field.
  4. Click the "Log in" button.
- Expected Result:
  - The /login page loads.
  - The correct email is entered in the "Email" field.
  - The correct password is entered in the "Password" field (displayed as dots).
  - The user is taken to /dashboard.

### Test Case 3 — Email with special characters logs in successfully

- Preconditions:
  - A registered user account exists with an email containing special characters (e.g. subdomain).
  - The user is logged out.
- Tags: edge
- Covers: AC #2
- Steps:
  1. Navigate to the /login page.
  2. Enter the registered user's email containing special characters in the "Email" field.
  3. Enter the registered user's correct password in the "Password" field.
  4. Click the "Log in" button.
- Expected Result:
  - The /login page loads.
  - The email containing special characters is entered in the "Email" field.
  - The correct password is entered in the "Password" field (displayed as dots).
  - The user is taken to /dashboard.

### Test Case 4 — Wrong email shows invalid message and keeps user on /login

- Preconditions:
  - A registered user account exists.
  - The user is logged out.
- Tags: happy-path
- Covers: AC #3
- Steps:
  1. Navigate to the /login page.
  2. Enter an incorrect email in the "Email" field.
  3. Enter the correct password in the "Password" field.
  4. Click the "Log in" button.
- Expected Result:
  - The /login page loads.
  - An incorrect email is entered in the "Email" field.
  - The correct password is entered in the "Password" field (displayed as dots).
  - The message "Invalid email or password" is shown below the form and the user stays on /login.

### Test Case 5 — Wrong password shows invalid message and keeps user on /login

- Preconditions:
  - A registered user account exists.
  - The user is logged out.
- Tags: happy-path
- Covers: AC #3
- Steps:
  1. Navigate to the /login page.
  2. Enter the correct email in the "Email" field.
  3. Enter an incorrect password in the "Password" field.
  4. Click the "Log in" button.
- Expected Result:
  - The /login page loads.
  - The correct email is entered in the "Email" field.
  - An incorrect password is entered in the "Password" field (displayed as dots).
  - The message "Invalid email or password" is shown below the form and the user stays on /login.

### Test Case 6 — Both email and password wrong shows invalid message and keeps user on /login

- Preconditions:
  - A registered user account exists.
  - The user is logged out.
- Tags: edge
- Covers: AC #3
- Steps:
  1. Navigate to the /login page.
  2. Enter an incorrect email in the "Email" field.
  3. Enter an incorrect password in the "Password" field.
  4. Click the "Log in" button.
- Expected Result:
  - The /login page loads.
  - An incorrect email is entered in the "Email" field.
  - An incorrect password is entered in the "Password" field (displayed as dots).
  - The message "Invalid email or password" is shown below the form and the user stays on /login.

### Test Case 7 — Both fields filled enables Log in button

- Preconditions:
  - The user is logged out.
- Tags: happy-path
- Covers: AC #4
- Steps:
  1. Navigate to the /login page.
  2. Enter a value in the "Email" field.
  3. Enter a value in the "Password" field.
  4. Observe the state of the "Log in" button.
- Expected Result:
  - The /login page loads.
  - A value is entered in the "Email" field.
  - A value is entered in the "Password" field (displayed as dots).
  - The "Log in" button is enabled.

### Test Case 8 — Empty Email field disables Log in button

- Preconditions:
  - The user is logged out.
- Tags: edge
- Covers: AC #4
- Steps:
  1. Navigate to the /login page.
  2. Leave the "Email" field empty.
  3. Enter a value in the "Password" field.
  4. Observe the state of the "Log in" button.
- Expected Result:
  - The /login page loads.
  - The "Email" field is empty.
  - A value is entered in the "Password" field (displayed as dots).
  - The "Log in" button is disabled.

### Test Case 9 — Empty Password field disables Log in button

- Preconditions:
  - The user is logged out.
- Tags: edge
- Covers: AC #4
- Steps:
  1. Navigate to the /login page.
  2. Enter a value in the "Email" field.
  3. Leave the "Password" field empty.
  4. Observe the state of the "Log in" button.
- Expected Result:
  - The /login page loads.
  - A value is entered in the "Email" field.
  - The "Password" field is empty.
  - The "Log in" button is disabled.
