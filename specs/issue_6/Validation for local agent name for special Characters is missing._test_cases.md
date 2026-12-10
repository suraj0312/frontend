## Test Cases

### Test Case 1 — Create local agent with English letters only

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No existing local agent in the test data uses the name `MyAgent`.
- Tags: happy-path
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `MyAgent` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `MyAgent`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — allowed characters: English letters are accepted; the alert `Local agent name cannot have special characters in name` is not displayed, and agent creation is not prevented by local agent name validation.

### Test Case 2 — Create local agent with digits in the name

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No existing local agent in the test data uses the name `Agent123`.
- Tags: happy-path, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent123` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent123`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — allowed characters: digits are accepted; the alert `Local agent name cannot have special characters in name` is not displayed, and agent creation is not prevented by local agent name validation.

### Test Case 3 — Create local agent with spaces in the name

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No existing local agent in the test data uses the name `My Agent`.
- Tags: happy-path, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My Agent` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `My Agent`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — allowed characters: spaces are accepted; the alert `Local agent name cannot have special characters in name` is not displayed, and agent creation is not prevented by local agent name validation.

### Test Case 4 — Create local agent with underscore in the name

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No existing local agent in the test data uses the name `my_agent`.
- Tags: happy-path, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my_agent` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `my_agent`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — allowed characters: underscore is accepted; the alert `Local agent name cannot have special characters in name` is not displayed, and agent creation is not prevented by local agent name validation.

### Test Case 5 — Reject local agent name containing at-sign and exclamation mark

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No local agent should be created during this test.
- Tags: negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My@Agent!` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `My@Agent!`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — negative: because the name contains special characters, an alert is displayed with the exact message `Local agent name cannot have special characters in name`, and agent creation is prevented.

### Test Case 6 — Reject local agent name containing hyphen

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No local agent should be created during this test.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my-agent` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `my-agent`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — negative: hyphens are rejected; an alert is displayed with the exact message `Local agent name cannot have special characters in name`, and agent creation is prevented.

### Test Case 7 — Reject local agent name containing period

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No local agent should be created during this test.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `agent.v2` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `agent.v2`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — negative: periods are rejected; an alert is displayed with the exact message `Local agent name cannot have special characters in name`, and agent creation is prevented.

### Test Case 8 — Reject local agent name containing non-English accented letter

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No local agent should be created during this test.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agént` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agént`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — negative: non-English letters are rejected; an alert is displayed with the exact message `Local agent name cannot have special characters in name`, and agent creation is prevented.

### Test Case 9 — Reject local agent name containing non-English Japanese characters

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No local agent should be created during this test.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `エージェント` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `エージェント`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — negative: non-English letters are rejected; an alert is displayed with the exact message `Local agent name cannot have special characters in name`, and agent creation is prevented.

### Test Case 10 — Reject local agent name containing script-like input

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No local agent should be created during this test.
- Tags: adversarial, negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `<script>alert(1)</script>` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `<script>alert(1)</script>`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — adversarial negative: symbols such as `<`, `>`, `/`, and parentheses are rejected; an alert is displayed with the exact message `Local agent name cannot have special characters in name`, and agent creation is prevented.

### Test Case 11 — Reject local agent name containing SQL-like punctuation

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No local agent should be created during this test.
- Tags: adversarial, negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent'; DROP TABLE agents;--` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent'; DROP TABLE agents;--`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — adversarial negative: symbols such as apostrophe, semicolon, and hyphen are rejected; an alert is displayed with the exact message `Local agent name cannot have special characters in name`, and agent creation is prevented.

### Test Case 12 — Reject local agent name containing emoji

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No local agent should be created during this test.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent😀` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent😀`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — negative: characters outside English letters, digits, spaces, and underscore are rejected; an alert is displayed with the exact message `Local agent name cannot have special characters in name`, and agent creation is prevented.

### Test Case 13 — Reject local agent name containing newline character

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No local agent should be created during this test.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Paste a two-line value into the local agent name field: `Agent` on the first line and `Name` on the second line.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains a newline between `Agent` and `Name`, if the field accepts pasted newline input.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — negative: newline is outside the allowed characters English letters, digits, spaces, and underscore; an alert is displayed with the exact message `Local agent name cannot have special characters in name`, and agent creation is prevented.

### Test Case 14 — Reject rapid duplicate create attempts with an invalid local agent name

- Preconditions:
  - The application is available from a stable start page.
  - The user can access the "Create Local Agent" form.
  - No local agent should be created during this test.
- Tags: negative, adversarial
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent#1` in the local agent name field.
  4. Complete any other required fields with valid values, if the form requires them.
  5. Attempt to create the local agent twice in rapid succession.
- Expected Result:
  - The application start page is displayed.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent#1`.
  - All required non-name inputs, if any, contain valid values.
  - Covers Acceptance Criteria — adversarial negative: because the name contains a special character, the exact alert `Local agent name cannot have special characters in name` is displayed and agent creation is prevented for the invalid submission attempts.
