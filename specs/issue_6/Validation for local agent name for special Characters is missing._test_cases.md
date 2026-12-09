## Test Cases

### Test Case 1 — Create local agent with English letters and digits in the name

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
  - No existing local agent in the test data uses the name `Agent123`.
- Tags: happy-path
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent123` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `Agent123` because English letters and digits are allowed.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — valid allowed characters: no alert stating "Local agent name cannot have special characters in name" is displayed due to the name, and creation is not prevented by the special-character validation.

### Test Case 2 — Create local agent with spaces in the name

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
  - No existing local agent in the test data uses the name `My Agent`.
- Tags: happy-path, edge
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My Agent` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `My Agent` because spaces are allowed.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — valid allowed characters: no alert stating "Local agent name cannot have special characters in name" is displayed due to the name, and creation is not prevented by the special-character validation.

### Test Case 3 — Create local agent with underscore in the name

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
  - No existing local agent in the test data uses the name `my_agent`.
- Tags: happy-path, edge
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my_agent` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `my_agent` because underscore is allowed.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — valid allowed characters: no alert stating "Local agent name cannot have special characters in name" is displayed due to the name, and creation is not prevented by the special-character validation.

### Test Case 4 — Prevent local agent creation when name contains at-sign and exclamation mark

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My@Agent!` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `My@Agent!`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid special characters: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 5 — Prevent local agent creation when name contains a hyphen

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, edge
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my-agent` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `my-agent`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid special characters: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 6 — Prevent local agent creation when name contains a period

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, edge
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `agent.v2` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `agent.v2`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid special characters: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 7 — Prevent local agent creation when name contains accented non-English letters

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, edge
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agént` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agént`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid non-English letters: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 8 — Prevent local agent creation when name contains Japanese characters

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, edge
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `エージェント` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `エージェント`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid non-English letters: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 9 — Prevent local agent creation when name contains script-like special characters

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, adversarial
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `<script>` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `<script>`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid special characters: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 10 — Prevent local agent creation when name contains only disallowed symbols

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, edge, adversarial
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `#$%+?` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `#$%+?`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid special characters: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 11 — Prevent local agent creation when name mixes allowed characters with one disallowed symbol

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, edge
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent_123#` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent_123#`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid special characters: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 12 — Prevent repeated invalid submission from creating a local agent

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, adversarial
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Bad.Agent` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent twice in quick succession.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Bad.Agent`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid special characters: each attempted creation is blocked by the special-character validation; an alert is displayed stating exactly "Local agent name cannot have special characters in name", and no local agent is created from the invalid name.

### Test Case 13 — Create local agent with English letters only in the name

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
  - No existing local agent in the test data uses the name `LocalAgent`.
- Tags: happy-path
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `LocalAgent` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `LocalAgent` because English letters are allowed.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — valid allowed characters: no alert stating "Local agent name cannot have special characters in name" is displayed due to the name, and creation is not prevented by the special-character validation.

### Test Case 14 — Create local agent with leading, trailing, and multiple internal spaces in the name

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
  - No existing local agent in the test data uses the name `  My  Agent  `.
- Tags: edge
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `  My  Agent  ` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `  My  Agent  ` because spaces are allowed.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — valid allowed characters: no alert stating "Local agent name cannot have special characters in name" is displayed due to the name, and creation is not prevented by the special-character validation.

### Test Case 15 — Prevent local agent creation when name contains tilde and backtick symbols

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, edge
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent~Name` followed by a backtick character in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains a name with tilde and backtick symbols, which are not in the allowed set of English letters, digits, spaces, and underscore.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid other symbols: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 16 — Prevent local agent creation when name contains emoji

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, edge, adversarial
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent🙂` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent🙂`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid characters outside English letters, digits, spaces, and underscore: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 17 — Prevent local agent creation when name contains tab or newline characters

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, edge, adversarial
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter a local agent name containing a tab between `Agent` and `Name` and a newline after `Name`.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains tab or newline characters, which are not in the allowed set of English letters, digits, spaces, and underscore.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid characters outside English letters, digits, spaces, and underscore: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 18 — Prevent local agent creation when name contains SQL-like punctuation

- Preconditions:
  - The application is available in a test environment.
  - The user has access to create a local agent.
- Tags: negative, adversarial
- Steps:
  1. Open the application in the configured test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent'; DROP TABLE` in the local agent name field.
  4. Complete any other required fields with valid values.
  5. Submit the form to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent'; DROP TABLE`.
  - The remaining required fields accept valid values.
  - Covers Acceptance Criteria — invalid special characters: an alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.
