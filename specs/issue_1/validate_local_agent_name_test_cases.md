# Test Cases — Issue #1: Validate Local Agent Name for Special Characters

Source issue: https://github.com/suraj0312/frontend/issues/1

These cases are based only on the issue's expected behavior and the clarification comments. The issue does not contain a formal Acceptance Criteria section.

## Test Cases

## Create Local Agent form

### Test Case 1 — Create is blocked when the name contains special characters

- Preconditions:
	- User is signed in and can access local agent creation.
- Tags: negative, create-local-agent, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `My@Agent!` in the local agent name field.
	3. Attempt to create the local agent.
- Expected Result:
	- An alert is displayed with the text "Local agent name cannot have special characters in name".
	- The local agent is not created.
	- Focus returns to the name field after the alert.

### Test Case 2 — Special characters from the proposed rule are rejected

- Preconditions:
	- User is signed in and can access local agent creation.
- Tags: negative, data-driven, create-local-agent, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `Agent!` in the local agent name field.
	3. Attempt to create the local agent.
	4. Close the alert.
	5. Repeat steps 2 through 4 using `Agent@`, `Agent#`, `Agent$`, `Agent%`, `Agent^`, `Agent&`, `Agent*`, `Agent(`, `Agent)`, `Agent_`, `Agent+`, `Agent\`, `Agent-`, `Agent=`, `Agent[`, `Agent]`, `Agent{`, `Agent}`, `Agent;`, `Agent'`, `Agent:`, `Agent"`, `Agent|`, `Agent,`, `Agent.`, `Agent<`, `Agent>`, `Agent/`, and `Agent?`.
- Expected Result:
	- Each attempted name is rejected.
	- Each attempted name displays the alert "Local agent name cannot have special characters in name".
	- No local agent is created for any attempted name.
	- `_` and `-` are rejected and trigger the same alert.

### Test Case 3 — Special character is rejected at the beginning, middle, or end of the name

- Preconditions:
	- User is signed in and can access local agent creation.
- Tags: negative, edge, create-local-agent, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `#Agent` in the local agent name field and attempt to create the local agent.
	3. Close the alert.
	4. Enter `Ag#ent` in the local agent name field and attempt to create the local agent.
	5. Close the alert.
	6. Enter `Agent#` in the local agent name field and attempt to create the local agent.
- Expected Result:
	- Each attempted name is rejected.
	- Each attempted name displays the alert "Local agent name cannot have special characters in name".
	- No local agent is created for any attempted name.

### Test Case 4 — Characters outside the proposed regex are rejected

- Preconditions:
	- User is signed in and can access local agent creation.
- Tags: negative, edge, data-driven, create-local-agent, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `Agent~` in the local agent name field and attempt to create the local agent.
	3. Repeat the attempt with ``Agent` ``, `Agenté`, `名前`, and `Agent😀`.
- Expected Result:
	- Each attempted name is rejected.
	- No local agent is created for any attempted name.

### Test Case 5 — Letters and digits are not blocked by special-character validation

- Preconditions:
	- User is signed in and can access local agent creation.
	- No local agent named `Agent123` exists.
- Tags: happy-path, create-local-agent, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `Agent123` in the local agent name field.
	3. Complete any other fields required to create a local agent.
	4. Attempt to create the local agent.
- Expected Result:
	- The special-character alert is not displayed.
	- Local agent creation is not blocked by special-character validation.

### Test Case 6 — Name longer than 64 characters is blocked

- Preconditions:
	- User is signed in and can access local agent creation.
- Tags: negative, boundary, create-local-agent, local-agent-name, length
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter a local agent name made of 65 `a` characters.
	3. Attempt to create the local agent.
- Expected Result:
	- Submission is blocked.
	- The message "Local agent name cannot exceed 64 characters." is displayed.
	- The local agent is not created.

### Test Case 7 — Name of exactly 64 characters is not blocked by the length rule

- Preconditions:
	- User is signed in and can access local agent creation.
	- No local agent exists with the exact 64-character name used in this test.
- Tags: edge, boundary, create-local-agent, local-agent-name, length
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter a local agent name made of exactly 64 `a` characters.
	3. Complete any other fields required to create a local agent.
	4. Attempt to create the local agent.
- Expected Result:
	- The message "Local agent name cannot exceed 64 characters." is not displayed.
	- Local agent creation is not blocked by the length rule.

### Test Case 8 — Name with both a special character and more than 64 characters shows both messages

- Preconditions:
	- User is signed in and can access local agent creation.
- Tags: negative, cross-ac, create-local-agent, local-agent-name, length
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter a name made of 65 `a` characters followed by `@`.
	3. Attempt to create the local agent.
- Expected Result:
	- The message "Local agent name cannot have special characters in name" is displayed.
	- The message "Local agent name cannot exceed 64 characters." is displayed.
	- The local agent is not created.

### Test Case 9 — Length is counted before leading and trailing whitespace is trimmed

- Preconditions:
	- User is signed in and can access local agent creation.
- Tags: negative, edge, boundary, create-local-agent, local-agent-name, length
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter one leading space followed by 64 `a` characters.
	3. Attempt to create the local agent.
- Expected Result:
	- The name is treated as longer than 64 characters because the length is counted before trimming.
	- The message "Local agent name cannot exceed 64 characters." is displayed.
	- The local agent is not created.

### Test Case 10 — Saved local agent name is trimmed

- Preconditions:
	- User is signed in and can access local agent creation.
	- No local agent named `PaddedAgent` exists.
- Tags: happy-path, edge, create-local-agent, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `  PaddedAgent  ` in the local agent name field.
	3. Complete any other fields required to create a local agent.
	4. Create the local agent.
	5. Navigate to the list or detail view where the created local agent name is displayed.
- Expected Result:
	- The saved local agent name is `PaddedAgent`.
	- The saved local agent name does not include the leading or trailing spaces.

### Test Case 11 — Empty or blank name keeps the existing required-field behavior

- Preconditions:
	- User is signed in and can access local agent creation.
- Tags: negative, edge, create-local-agent, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Leave the local agent name field empty.
	3. Attempt to create the local agent.
	4. Enter only spaces in the local agent name field.
	5. Attempt to create the local agent again.
- Expected Result:
	- The existing required-field message is unchanged.
	- The local agent is not created.

### Test Case 12 — Repeated invalid create attempts remain blocked

- Preconditions:
	- User is signed in and can access local agent creation.
- Tags: negative, repeated-action, create-local-agent, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `My@Agent!` in the local agent name field.
	3. Attempt to create the local agent.
	4. Close the alert.
	5. Attempt to create the local agent again without changing the name.
- Expected Result:
	- Each attempt displays the alert "Local agent name cannot have special characters in name".
	- The local agent is not created.
	- Focus returns to the name field after each alert.

### Test Case 13 — Corrected name can be submitted after an invalid-name rejection

- Preconditions:
	- User is signed in and can access local agent creation.
	- No local agent named `MyAgent` exists.
- Tags: happy-path, cross-ac, create-local-agent, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `My@Agent!` in the local agent name field.
	3. Attempt to create the local agent.
	4. Close the alert.
	5. Replace the name with `MyAgent`.
	6. Complete any other fields required to create a local agent.
	7. Attempt to create the local agent.
- Expected Result:
	- The first attempt displays the alert "Local agent name cannot have special characters in name".
	- The first attempt does not create a local agent.
	- The second attempt is not blocked by special-character validation.

## Import local agent

### Test Case 14 — Import is rejected when the imported agent name contains special characters

- Preconditions:
	- User is signed in and can access local agent import.
	- An import file is available whose local agent name is `My@Agent!`.
- Tags: negative, import, local-agent-name
- Steps:
	1. Navigate to the page or control used to import a local agent.
	2. Select the import file whose local agent name is `My@Agent!`.
	3. Start the import.
- Expected Result:
	- The whole import is rejected.
	- The imported agent is not renamed automatically.
	- The alert "Local agent name cannot have special characters in name" is displayed.
	- Focus returns to the import control.
	- No local agent is created from the import.

### Test Case 15 — Import is rejected when the imported agent name is longer than 64 characters

- Preconditions:
	- User is signed in and can access local agent import.
	- An import file is available whose local agent name is made of 65 `a` characters.
- Tags: negative, import, local-agent-name, length
- Steps:
	1. Navigate to the page or control used to import a local agent.
	2. Select the import file whose local agent name is made of 65 `a` characters.
	3. Start the import.
- Expected Result:
	- The whole import is rejected.
	- The message "Local agent name cannot exceed 64 characters." is displayed.
	- No local agent is created from the import.

## Rename or edit existing local agent

### Test Case 16 — Rename is blocked when the new name contains special characters

- Preconditions:
	- User is signed in and can access local agents.
	- A local agent named `ExistingAgent` exists.
- Tags: negative, rename, edit-local-agent, local-agent-name
- Steps:
	1. Navigate to the list or detail view for local agents.
	2. Open the edit or rename option for `ExistingAgent`.
	3. Change the name to `My@Agent!`.
	4. Attempt to save the change.
- Expected Result:
	- The same validation used on create applies to rename or edit.
	- The alert "Local agent name cannot have special characters in name" is displayed.
	- The change is not saved.
	- The local agent remains named `ExistingAgent`.

### Test Case 17 — Rename is blocked when the new name is longer than 64 characters

- Preconditions:
	- User is signed in and can access local agents.
	- A local agent named `ExistingAgent` exists.
- Tags: negative, rename, edit-local-agent, local-agent-name, length
- Steps:
	1. Navigate to the list or detail view for local agents.
	2. Open the edit or rename option for `ExistingAgent`.
	3. Change the name to 65 `a` characters.
	4. Attempt to save the change.
- Expected Result:
	- The same validation used on create applies to rename or edit.
	- The message "Local agent name cannot exceed 64 characters." is displayed.
	- The change is not saved.
	- The local agent remains named `ExistingAgent`.

### Test Case 18 — Rename with both a special character and more than 64 characters shows both messages

- Preconditions:
	- User is signed in and can access local agents.
	- A local agent named `ExistingAgent` exists.
- Tags: negative, cross-ac, rename, edit-local-agent, local-agent-name, length
- Steps:
	1. Navigate to the list or detail view for local agents.
	2. Open the edit or rename option for `ExistingAgent`.
	3. Change the name to 65 `a` characters followed by `@`.
	4. Attempt to save the change.
- Expected Result:
	- The same validation used on create applies to rename or edit.
	- The message "Local agent name cannot have special characters in name" is displayed.
	- The message "Local agent name cannot exceed 64 characters." is displayed.
	- The change is not saved.
	- The local agent remains named `ExistingAgent`.

## Skipped or unclear acceptance details

- Names containing spaces, such as `My Agent`, are not covered because the comments state that the proposed regex does not reject spaces and that rejecting spaces is conditional.
- The exact text of the required-field message is not asserted because the comments state that the existing message remains unchanged but do not provide the text.
- Behavior for already-existing local agents that currently have invalid names is not covered because the comments do not state what should happen to those existing records.
- The display type for "Local agent name cannot exceed 64 characters." is not specified, so the tests assert that the message is displayed without specifying whether it is an alert or inline validation.
