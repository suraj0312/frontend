## Test Cases

### Test Case 1 — Footer shows email input and Subscribe button

- Preconditions:
  - Visitor is on the public website, viewing the footer section (logged out or logged in as a visitor).
- Tags: happy-path
- Steps:
  1. Navigate to the website footer section.
  2. Locate the newsletter signup box in the footer.
- Expected Result:
  - The footer displays a newsletter signup box containing an input field with the placeholder "Enter your email".
  - A button labelled "Subscribe" is present.

### Test Case 2 — Valid email submission shows success and clears input

- Preconditions:
  - Visitor is on the public website footer with the newsletter signup box visible.
- Tags: happy-path
- Steps:
  1. Navigate to the website footer.
  2. Enter a valid email address (for example "visitor@example.com") in the input field.
  3. Click the "Subscribe" button.
- Expected Result:
  - The message "Thanks for subscribing!" appears below the input.
  - The input field is cleared.

### Test Case 3 — Empty input shows validation error

- Preconditions:
  - Visitor is on the public website footer with the newsletter signup box visible.
- Tags: happy-path
- Steps:
  1. Navigate to the website footer.
  2. Leave the input field empty.
  3. Click the "Subscribe" button.
- Expected Result:
  - The message "Please enter a valid email address" appears in red below the input.
  - Nothing is submitted.

### Test Case 4 — Invalid email 'abc' shows validation error

- Preconditions:
  - Visitor is on the public website footer with the newsletter signup box visible.
- Tags: negative
- Steps:
  1. Navigate to the website footer.
  2. Enter "abc" in the input field.
  3. Click the "Subscribe" button.
- Expected Result:
  - The message "Please enter a valid email address" appears in red below the input.
  - Nothing is submitted.

### Test Case 5 — Invalid email 'abc@' shows validation error

- Preconditions:
  - Visitor is on the public website footer with the newsletter signup box visible.
- Tags: negative
- Steps:
  1. Navigate to the website footer.
  2. Enter "abc@" in the input field.
  3. Click the "Subscribe" button.
- Expected Result:
  - The message "Please enter a valid email address" appears in red below the input.
  - Nothing is submitted.
