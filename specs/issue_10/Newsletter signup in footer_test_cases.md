## Test Cases

### Test Case 1 — Footer shows email input and Subscribe button

- Preconditions:
  - User is logged in and viewing the website footer section.
- Tags: happy-path
- Steps:
  1. Navigate to the website footer.
  2. Locate the newsletter signup box in the footer.
- Expected Result:
  - The footer displays an input with placeholder "Enter your email" and a button labelled "Subscribe".

### Test Case 2 — Valid email subscription shows success and clears input

- Preconditions:
  - User is logged in and viewing the website footer section.
- Tags: happy-path
- Steps:
  1. Navigate to the website footer.
  2. Enter a valid email address (e.g. `test@example.com`) in the input.
  3. Click the "Subscribe" button.
- Expected Result:
  - Message "Thanks for subscribing!" appears below the input and the input is cleared.

### Test Case 3 — Valid email with subdomain is accepted

- Preconditions:
  - User is logged in and viewing the website footer section.
- Tags: edge
- Steps:
  1. Navigate to the website footer.
  2. Enter a valid email address with a subdomain (e.g. `user@mail.example.co.uk`) in the input.
  3. Click the "Subscribe" button.
- Expected Result:
  - Message "Thanks for subscribing!" appears below the input and the input is cleared.

### Test Case 4 — Invalid email "abc" shows red error message

- Preconditions:
  - User is logged in and viewing the website footer section.
- Tags: happy-path
- Steps:
  1. Navigate to the website footer.
  2. Enter "abc" in the input.
  3. Click the "Subscribe" button.
- Expected Result:
  - Message "Please enter a valid email address" appears in red below the input and nothing is submitted.

### Test Case 5 — Empty input shows red error message

- Preconditions:
  - User is logged in and viewing the website footer section.
- Tags: edge
- Steps:
  1. Navigate to the website footer.
  2. Leave the input empty.
  3. Click the "Subscribe" button.
- Expected Result:
  - Message "Please enter a valid email address" appears in red below the input and nothing is submitted.

### Test Case 6 — Incomplete email "abc@" shows red error message

- Preconditions:
  - User is logged in and viewing the website footer section.
- Tags: edge
- Steps:
  1. Navigate to the website footer.
  2. Enter "abc@" in the input.
  3. Click the "Subscribe" button.
- Expected Result:
  - Message "Please enter a valid email address" appears in red below the input and nothing is submitted.
