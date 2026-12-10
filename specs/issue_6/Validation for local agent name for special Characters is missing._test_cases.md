## Test Cases

### Test Case 1 — Covers Acceptance Criteria — happy path: create local agent with English letters only

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: happy-path
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `MyAgent` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `MyAgent` because English letters are allowed.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed for the name, and the agent creation is not blocked by the special-character validation.

### Test Case 2 — Covers Acceptance Criteria — happy path: create local agent with digits

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent123` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `Agent123` because digits are allowed.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed for the name, and the agent creation is not blocked by the special-character validation.

### Test Case 3 — Covers Acceptance Criteria — happy path: create local agent with spaces

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My Agent` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `My Agent` because spaces are allowed.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed for the name, and the agent creation is not blocked by the special-character validation.

### Test Case 4 — Covers Acceptance Criteria — happy path: create local agent with underscore

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my_agent` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `my_agent` because underscore is allowed.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed for the name, and the agent creation is not blocked by the special-character validation.

### Test Case 5 — Covers Acceptance Criteria — negative: reject local agent name containing at-sign and exclamation mark

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My@Agent!` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `My@Agent!`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 6 — Covers Acceptance Criteria — negative: reject local agent name containing hyphen

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my-agent` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `my-agent`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 7 — Covers Acceptance Criteria — negative: reject local agent name containing period

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `agent.v2` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `agent.v2`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 8 — Covers Acceptance Criteria — negative: reject local agent name containing accented non-English letter

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agént` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agént`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 9 — Covers Acceptance Criteria — negative: reject local agent name containing Japanese characters

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `エージェント` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `エージェント`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 10 — Covers Acceptance Criteria — adversarial: reject local agent name containing script-like special characters

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: adversarial, negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `<script>alert(1)</script>` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `<script>alert(1)</script>`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 11 — Covers Acceptance Criteria — adversarial: reject local agent name containing SQL-like special characters

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: adversarial, negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent'; DROP TABLE agents;--` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent'; DROP TABLE agents;--`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 12 — Covers Acceptance Criteria — negative: reject local agent name containing emoji

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent😀` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent😀`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 13 — Covers Acceptance Criteria — adversarial: prevent duplicate invalid submissions from creating an agent

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: adversarial, negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My@Agent!` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent multiple times in rapid succession.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `My@Agent!`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented for the invalid name.
