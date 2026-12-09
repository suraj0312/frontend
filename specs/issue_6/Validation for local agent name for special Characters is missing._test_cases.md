## Test Cases

### Test Case 1 — Create local agent with English letters only

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No existing local agent data state is required beyond what is normally needed to create a local agent.
- Tags: happy-path
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `MyAgent` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name `MyAgent` is accepted because English letters are allowed.
  - The other required fields accept valid values.
  - The special-character alert is not displayed for `MyAgent`, and local agent creation is not prevented by the special-character validation.

### Test Case 2 — Create local agent with English letters and digits

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No existing local agent data state is required beyond what is normally needed to create a local agent.
- Tags: happy-path, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent123` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name `Agent123` is accepted because English letters and digits are allowed.
  - The other required fields accept valid values.
  - The special-character alert is not displayed for `Agent123`, and local agent creation is not prevented by the special-character validation.

### Test Case 3 — Create local agent with underscore in the name

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No existing local agent data state is required beyond what is normally needed to create a local agent.
- Tags: happy-path, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my_agent` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name `my_agent` is accepted because underscore is an allowed character.
  - The other required fields accept valid values.
  - The special-character alert is not displayed for `my_agent`, and local agent creation is not prevented by the special-character validation.

### Test Case 4 — Create local agent with spaces in the name

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No existing local agent data state is required beyond what is normally needed to create a local agent.
- Tags: happy-path, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My Agent` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name `My Agent` is accepted because spaces are allowed.
  - The other required fields accept valid values.
  - The special-character alert is not displayed for `My Agent`, and local agent creation is not prevented by the special-character validation.

### Test Case 5 — Reject local agent name containing at-sign and exclamation mark

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My@Agent!` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `My@Agent!`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented.

### Test Case 6 — Reject local agent name containing a hyphen

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my-agent` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `my-agent`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because hyphens are rejected.

### Test Case 7 — Reject local agent name containing a period

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `agent.v2` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `agent.v2`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because periods are rejected.

### Test Case 8 — Reject local agent name containing a non-English accented letter

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agént` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `Agént`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because non-English letters are rejected.

### Test Case 9 — Reject local agent name containing Japanese characters

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `エージェント` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `エージェント`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because non-English letters are rejected.

### Test Case 10 — Reject local agent name containing symbols not listed in the original proposed regex

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent~Test` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `Agent~Test`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because symbols other than English letters, digits, spaces, and underscore are rejected.

### Test Case 11 — Reject local agent name containing script-like input

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: adversarial, negative
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `<script>alert(1)</script>` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `<script>alert(1)</script>`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because symbols outside the allowed character list are rejected.

### Test Case 12 — Reject local agent name containing SQL-like punctuation

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: adversarial, negative
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent'; DROP TABLE agents;--` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `Agent'; DROP TABLE agents;--`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because punctuation outside the allowed character list is rejected.

### Test Case 13 — Reject local agent name containing emoji

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent😀` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `Agent😀`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because characters outside English letters, digits, spaces, and underscore are rejected.

### Test Case 14 — Prevent local agent creation on repeated submission with invalid name

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, adversarial
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent#1` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent multiple times in quick succession.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `Agent#1`.
  - The other required fields accept valid values.
  - Each submission attempt is blocked by the validation, an alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented.

### Test Case 15 — Allow mixed valid characters in one local agent name

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No existing local agent data state is required beyond what is normally needed to create a local agent.
- Tags: happy-path, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent_123 Test` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name `Agent_123 Test` is accepted because English letters, digits, spaces, and underscore are allowed.
  - The other required fields accept valid values.
  - The special-character alert is not displayed for `Agent_123 Test`, and local agent creation is not prevented by the special-character validation.

### Test Case 16 — Reject local agent name containing a plus sign

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent+Test` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `Agent+Test`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because plus signs are rejected.

### Test Case 17 — Reject local agent name containing a tab character

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Paste a local agent name containing a tab character between words, such as `Agent<TAB>Test`, into the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains the pasted value with a tab character between `Agent` and `Test`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because only English letters, digits, spaces, and underscore are allowed.

### Test Case 18 — Reject local agent name with valid characters plus an accented character

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent_123 Agént` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `Agent_123 Agént`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because non-English letters are rejected even when the rest of the name uses allowed characters.

### Test Case 19 — Reject local agent name containing right-to-left non-English letters

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `وكيل` in the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains `وكيل`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because non-English letters are rejected.

### Test Case 20 — Reject local agent name containing a newline from pasted input

- Preconditions:
  - The application is available in a test environment.
  - The tester has access to the Create Local Agent form.
  - No local agent with the test name needs to exist before the test.
- Tags: negative, edge
- Steps:
  1. Open the application in the test environment.
  2. Navigate to the "Create Local Agent" form.
  3. Paste a local agent name containing a newline, such as `Agent\nTest`, into the local agent name input field.
  4. Complete any other required fields with valid values, if present.
  5. Attempt to create the local agent.
- Expected Result:
  - The application opens successfully.
  - The "Create Local Agent" form is displayed.
  - The name field contains the pasted value with a newline between `Agent` and `Test`.
  - The other required fields accept valid values.
  - An alert is displayed stating `Local agent name cannot have special characters in name`, and local agent creation is prevented because only English letters, digits, spaces, and underscore are allowed.
