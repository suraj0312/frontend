## Test Cases

### Test Case 1 — Footer shows email input and Subscribe button

- Preconditions:
  - User is logged in and viewing the website footer section.
- Tags: happy-path
- Steps:
  1. Navigate to the website and scroll to the footer.
  2. Locate the newsletter signup box in the footer.
- Expected Result:
  - Footer displays an input with placeholder "Enter your email" and a button labelled "Subscribe"

### Test Case 2 — Valid email triggers success message and clears input

- Preconditions:
  - User is logged in and viewing the footer newsletter signup box.
- Tags: happy-path
- Steps:
  1. Navigate to the website footer.
  2. Enter the email address user@example.com in the input field.
  3. Click the "Subscribe" button.
- Expected Result:
  - After entering user@example.com and clicking Subscribe, the message "Thanks for subscribing!" appears below the input and the input is cleared

### Test Case 3 — Empty input shows validation error

- Preconditions:
  - User is logged in and viewing the footer newsletter signup box.
- Tags: edge
- Steps:
  1. Navigate to the website footer.
  2. Leave the input field empty.
  3. Click the "Subscribe" button.
- Expected Result:
  - Clicking Subscribe with an empty input shows "Please enter a valid email address" in red below the input and nothing is submitted

### Test Case 4 — Invalid email 'abc' shows validation error

- Preconditions:
  - User is logged in and viewing the footer newsletter signup box.
- Tags: negative
- Steps:
  1. Navigate to the website footer.
  2. Enter the invalid email address `abc` in the input field.
  3. Click the "Subscribe" button.
- Expected Result:
  - After entering abc and clicking Subscribe, the message "Please enter a valid email address" appears in red below the input and nothing is submitted

### Test Case 5 — Invalid email 'abc@' shows validation error

- Preconditions:
  - User is logged in and viewing the footer newsletter signup box.
- Tags: negative
- Steps:
  1. Navigate to the website footer.
  2. Enter the invalid email address `abc@` in the input field.
  3. Click the "Subscribe" button.
- Expected Result:
  - After entering abc@ and clicking Subscribe, the message "Please enter a valid email address" appears in red below the input and nothing is submitted
