## Test Cases

### Test Case 1 — Create local agent with English letters only

- Preconditions:
  - Covers Acceptance Criteria #1 — happy path: local agent names using only allowed English letters should not trigger the special-character validation.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: happy-path
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `MyAgent` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The name `MyAgent` is accepted as containing only allowed characters.
  - The alert "Local agent name cannot have special characters in name" is not displayed, and local agent creation is not prevented by the special-character validation.

### Test Case 2 — Create local agent with digits in the name

- Preconditions:
  - Covers Acceptance Criteria #1 — happy path: digits are explicitly allowed in local agent names.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `Agent123` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The name `Agent123` is accepted because English letters and digits are allowed.
  - The alert "Local agent name cannot have special characters in name" is not displayed, and local agent creation is not prevented by the special-character validation.

### Test Case 3 — Create local agent with spaces in the name

- Preconditions:
  - Covers Acceptance Criteria #1 — happy path: spaces are explicitly allowed in local agent names.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `My Agent` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The name `My Agent` is accepted because English letters and spaces are allowed.
  - The alert "Local agent name cannot have special characters in name" is not displayed, and local agent creation is not prevented by the special-character validation.

### Test Case 4 — Create local agent with underscore in the name

- Preconditions:
  - Covers Acceptance Criteria #1 — happy path: underscore is explicitly allowed in local agent names.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `my_agent` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The name `my_agent` is accepted because English letters and underscore are allowed.
  - The alert "Local agent name cannot have special characters in name" is not displayed, and local agent creation is not prevented by the special-character validation.

### Test Case 5 — Reject local agent name containing at-sign and exclamation mark

- Preconditions:
  - Covers Acceptance Criteria #1 — negative: local agent names containing special characters must be rejected with the specified alert.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: negative
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `My@Agent!` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains special characters.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 6 — Reject local agent name containing a hyphen

- Preconditions:
  - Covers Acceptance Criteria #1 — negative: hyphens are explicitly rejected.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: negative, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `my-agent` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains a hyphen, which is not in the allowed character list.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 7 — Reject local agent name containing a period

- Preconditions:
  - Covers Acceptance Criteria #1 — negative: periods are explicitly rejected.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: negative, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `agent.v2` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains a period, which is not in the allowed character list.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 8 — Reject local agent name containing an accented non-English letter

- Preconditions:
  - Covers Acceptance Criteria #1 — negative: non-English letters are explicitly rejected.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: negative, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `Agént` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains a non-English letter, which is not in the allowed character list.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 9 — Reject local agent name containing Japanese characters

- Preconditions:
  - Covers Acceptance Criteria #1 — negative: non-English letters are explicitly rejected.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: negative, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `エージェント` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains non-English characters, which are not in the allowed character list.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 10 — Reject script-like local agent name

- Preconditions:
  - Covers Acceptance Criteria #1 — adversarial: symbols outside English letters, digits, spaces, and underscore must be rejected.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: adversarial, negative
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `<script>alert(1)</script>` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains symbols outside the allowed character list.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 11 — Reject local agent name containing SQL-like punctuation

- Preconditions:
  - Covers Acceptance Criteria #1 — adversarial: symbols outside English letters, digits, spaces, and underscore must be rejected.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: adversarial, negative
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `Agent'; DROP TABLE` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains punctuation outside the allowed character list.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 12 — Reject local agent name containing emoji

- Preconditions:
  - Covers Acceptance Criteria #1 — edge: symbols outside English letters, digits, spaces, and underscore must be rejected.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: negative, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `Agent😀` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains an emoji, which is outside the allowed character list.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 13 — Reject local agent name containing comma decimal-style punctuation

- Preconditions:
  - Covers Acceptance Criteria #1 — edge: punctuation outside English letters, digits, spaces, and underscore must be rejected.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: negative, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `Agent,123` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains a comma, which is outside the allowed character list.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 14 — Create local agent with combined allowed character types

- Preconditions:
  - Covers Acceptance Criteria #1 — happy path: English letters, digits, spaces, and underscore are explicitly allowed in local agent names.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `Agent_123 QA` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The name `Agent_123 QA` is accepted because it contains only English letters, digits, spaces, and underscore.
  - The alert "Local agent name cannot have special characters in name" is not displayed, and local agent creation is not prevented by the special-character validation.

### Test Case 15 — Reject local agent name containing tilde and backtick symbols

- Preconditions:
  - Covers Acceptance Criteria #1 — negative: other symbols outside English letters, digits, spaces, and underscore must be rejected.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: negative, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `Agent~Name` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains a tilde symbol, which is outside the allowed character list.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 16 — Reject local agent name containing slash and backslash symbols

- Preconditions:
  - Covers Acceptance Criteria #1 — negative: other symbols outside English letters, digits, spaces, and underscore must be rejected.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: negative, edge
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `Agent/Name\Test` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains slash and backslash symbols, which are outside the allowed character list.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented.

### Test Case 17 — Prevent repeated creation attempts for an invalid special-character name

- Preconditions:
  - Covers Acceptance Criteria #1 — adversarial: local agent creation must remain prevented when the submitted name contains special characters.
  - A user account with permission to create a local agent exists.
  - Any other required Create Local Agent form fields can be populated with valid values.
- Tags: adversarial, negative
- Steps:
  1. Open the application URL from a clean browser session.
  2. Sign in with a user account that can create local agents, if authentication is required.
  3. Navigate to the "Create Local Agent" form.
  4. Enter `Repeated@Agent` in the local agent name input and populate any other required fields with valid values.
  5. Submit the form to create the local agent multiple times in quick succession.
- Expected Result:
  - The application opens successfully from a clean browser session.
  - The user is authenticated and can access local agent creation functionality.
  - The "Create Local Agent" form is displayed.
  - The entered name contains a special character.
  - The alert "Local agent name cannot have special characters in name" is displayed, and local agent creation is prevented for each creation attempt.
