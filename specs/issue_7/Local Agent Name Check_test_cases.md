## Test Cases

### Test Case 1 — Create local agent with letters only in the name

- Preconditions:
  - The application target environment is available.
  - The user has access to create a local agent.
  - Covers Acceptance Criteria #1 — happy path: local agent names using allowed English letters should be accepted by name validation.
- Tags: happy-path
- Steps:
  1. Open the application in the target environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "MyAgent" in the local agent name input field.
  4. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "MyAgent".
  - No alert stating "Local agent name cannot have special characters in name" is displayed, and agent creation is not prevented by the special-character name validation.

### Test Case 2 — Create local agent with allowed digits, spaces, and underscore in the name

- Preconditions:
  - The application target environment is available.
  - The user has access to create a local agent.
  - Covers Acceptance Criteria #1 — happy path: local agent names may contain English letters, digits, spaces, and underscore (_).
- Tags: happy-path, edge
- Steps:
  1. Open the application in the target environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "My Agent_123" in the local agent name input field.
  4. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "My Agent_123".
  - No alert stating "Local agent name cannot have special characters in name" is displayed, and agent creation is not prevented by the special-character name validation.

### Test Case 3 — Reject local agent name containing at-sign and exclamation mark

- Preconditions:
  - The application target environment is available.
  - The user has access to create a local agent.
  - Covers Acceptance Criteria #1 — negative: local agent names with special characters should be rejected.
- Tags: negative
- Steps:
  1. Open the application in the target environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "My@Agent!" in the local agent name input field.
  4. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "My@Agent!".
  - An alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 4 — Reject local agent name containing a hyphen

- Preconditions:
  - The application target environment is available.
  - The user has access to create a local agent.
  - Covers Acceptance Criteria #1 — negative: hyphens are rejected in local agent names.
- Tags: negative
- Steps:
  1. Open the application in the target environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "my-agent" in the local agent name input field.
  4. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "my-agent".
  - An alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 5 — Reject local agent name containing a period

- Preconditions:
  - The application target environment is available.
  - The user has access to create a local agent.
  - Covers Acceptance Criteria #1 — negative: periods are rejected in local agent names.
- Tags: negative
- Steps:
  1. Open the application in the target environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "agent.v2" in the local agent name input field.
  4. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "agent.v2".
  - An alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 6 — Reject local agent name containing symbols not listed in the original special-character regex

- Preconditions:
  - The application target environment is available.
  - The user has access to create a local agent.
  - Covers Acceptance Criteria #1 — edge: symbols other than English letters, digits, spaces, and underscore are rejected.
- Tags: negative, edge
- Steps:
  1. Open the application in the target environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "Agent~Beta`1" in the local agent name input field.
  4. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "Agent~Beta`1".
  - An alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 7 — Reject local agent name containing accented non-English letters

- Preconditions:
  - The application target environment is available.
  - The user has access to create a local agent.
  - Covers Acceptance Criteria #1 — negative: non-English letters are rejected in local agent names.
- Tags: negative, edge
- Steps:
  1. Open the application in the target environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "Agént1" in the local agent name input field.
  4. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "Agént1".
  - An alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 8 — Reject local agent name containing Japanese characters

- Preconditions:
  - The application target environment is available.
  - The user has access to create a local agent.
  - Covers Acceptance Criteria #1 — negative: non-English letters or characters are rejected in local agent names.
- Tags: negative, edge
- Steps:
  1. Open the application in the target environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "エージェント" in the local agent name input field.
  4. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "エージェント".
  - An alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 9 — Reject local agent name containing script-like input

- Preconditions:
  - The application target environment is available.
  - The user has access to create a local agent.
  - Covers Acceptance Criteria #1 — adversarial: special characters used in script-like input are rejected.
- Tags: negative, adversarial
- Steps:
  1. Open the application in the target environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "Agent<script>" in the local agent name input field.
  4. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "Agent<script>".
  - An alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.

### Test Case 10 — Reject local agent name containing SQL-like punctuation

- Preconditions:
  - The application target environment is available.
  - The user has access to create a local agent.
  - Covers Acceptance Criteria #1 — adversarial: symbols outside the allowed character set are rejected.
- Tags: negative, adversarial
- Steps:
  1. Open the application in the target environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "Agent'; DROP TABLE" in the local agent name input field.
  4. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "Agent'; DROP TABLE".
  - An alert is displayed stating exactly "Local agent name cannot have special characters in name", and the local agent is not created.
