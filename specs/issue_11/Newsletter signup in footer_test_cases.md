## Test Cases

### Test Case 1 — Footer shows email input and Subscribe button

- Preconditions:
  - User is accessing the website footer section (logged in or as a guest visitor).
- Tags: happy-path
- Steps:
  1. Open the website and navigate to the footer section.
  2. Verify the footer content is rendered.
- Expected Result:
  - An input with placeholder "Enter your email" is visible in the footer.
  - A button labelled "Subscribe" is visible in the footer.

### Test Case 2 — Valid email submission shows success and clears input

- Preconditions:
  - User is on the footer newsletter signup box with an input field and a "Subscribe" button.
- Tags: happy-path
- Steps:
  1. Enter a valid email address (for example "visitor@example.com") in the input field.
  2. Click the "Subscribe" button.
- Expected Result:
  - The message "Thanks for subscribing!" appears below the input.
  - The input field is cleared.

### Test Case 3 — Empty input shows validation error

- Preconditions:
  - User is on the footer newsletter signup box.
- Tags: negative
- Steps:
  1. Leave the input field empty.
  2. Click the "Subscribe" button.
- Expected Result:
  - The message "Please enter a valid email address" appears in red below the input.
  - Nothing is submitted.

### Test Case 4 — Invalid email without @ shows validation error

- Preconditions:
  - User is on the footer newsletter signup box.
- Tags: negative
- Steps:
  1. Enter "abc" in the input field.
  2. Click the "Subscribe" button.
- Expected Result:
  - The message "Please enter a valid email address" appears in red below the input.
  - Nothing is submitted.

### Test Case 5 — Invalid email without domain shows validation error

- Preconditions:
  - User is on the footer newsletter signup box.
- Tags: negative
- Steps:
  1. Enter "abc@" in the input field.
  2. Click the "Subscribe" button.
- Expected Result:
  - The message "Please enter a valid email address" appears in red below the input.
  - Nothing is submitted.
