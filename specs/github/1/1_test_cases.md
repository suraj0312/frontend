## Test Cases

### Test Case 1 — Reject local agent name containing common special characters

- Preconditions:
	- Tester can access the application.
	- No existing local agent is required for this test.
- Tags: happy-path, create-local-agent, validation
- Steps:
	1. Open the application.
	2. Navigate to the "Create Local Agent" form.
	3. Enter `My@Agent!` in the local agent name field.
	4. Attempt to create the local agent.
- Expected Result:
	- An alert is displayed stating `Local agent name cannot have special characters in name`.
	- The local agent is not created.

### Test Case 2 — Reject underscore in local agent name

- Preconditions:
	- Tester can access the application.
	- No existing local agent is required for this test.
- Tags: edge, create-local-agent, validation
- Steps:
	1. Open the application.
	2. Navigate to the "Create Local Agent" form.
	3. Enter `My_Agent` in the local agent name field.
	4. Attempt to create the local agent.
- Expected Result:
	- An alert is displayed stating `Local agent name cannot have special characters in name`.
	- The local agent is not created.

### Test Case 3 — Reject hyphen in local agent name

- Preconditions:
	- Tester can access the application.
	- No existing local agent is required for this test.
- Tags: edge, create-local-agent, validation
- Steps:
	1. Open the application.
	2. Navigate to the "Create Local Agent" form.
	3. Enter `My-Agent` in the local agent name field.
	4. Attempt to create the local agent.
- Expected Result:
	- An alert is displayed stating `Local agent name cannot have special characters in name`.
	- The local agent is not created.

### Test Case 4 — Reject name made only of special characters

- Preconditions:
	- Tester can access the application.
	- No existing local agent is required for this test.
- Tags: edge, create-local-agent, validation
- Steps:
	1. Open the application.
	2. Navigate to the "Create Local Agent" form.
	3. Enter `!@#$%^&*()` in the local agent name field.
	4. Attempt to create the local agent.
- Expected Result:
	- An alert is displayed stating `Local agent name cannot have special characters in name`.
	- The local agent is not created.

### Test Case 5 — Reject each special character covered by the validation rule

- Preconditions:
	- Tester can access the application.
	- No existing local agent is required for this test.
- Tags: data-driven, edge, create-local-agent, validation
- Steps:
	1. Open the application.
	2. Navigate to the "Create Local Agent" form.
	3. For each special character in `! @ # $ % ^ & * ( ) _ + \ - = [ ] { } ; ' : " | , . < > / ?`, enter a local agent name in the format `Agent<special character>Name`.
	4. Attempt to create the local agent after entering each name.
- Expected Result:
	- For each tested special character, an alert is displayed stating `Local agent name cannot have special characters in name`.
	- For each tested special character, the local agent is not created.

### Test Case 6 — Reject local agent name longer than 64 characters

- Preconditions:
	- Tester can access the application.
	- No existing local agent is required for this test.
- Tags: edge, create-local-agent, length-validation
- Steps:
	1. Open the application.
	2. Navigate to the "Create Local Agent" form.
	3. Enter `AgentName1234567890AgentName1234567890AgentName1234567890ABCDE` in the local agent name field.
	4. Attempt to create the local agent.
- Expected Result:
	- An alert is displayed stating `Local agent name cannot exceed 64 characters.`
	- The local agent is not created.

### Test Case 7 — Do not block a 64-character local agent name for length

- Preconditions:
	- Tester can access the application.
	- No existing local agent is required for this test.
- Tags: boundary, create-local-agent, length-validation
- Steps:
	1. Open the application.
	2. Navigate to the "Create Local Agent" form.
	3. Enter `AgentName1234567890AgentName1234567890AgentName1234567890ABCD` in the local agent name field.
	4. Attempt to create the local agent.
- Expected Result:
	- The alert `Local agent name cannot exceed 64 characters.` is not displayed.
	- The local agent creation is not blocked because of the 64-character length.

### Test Case 8 — Do not treat spaces as special characters

- Preconditions:
	- Tester can access the application.
	- No existing local agent is required for this test.
- Tags: edge, create-local-agent, validation
- Steps:
	1. Open the application.
	2. Navigate to the "Create Local Agent" form.
	3. Enter `My Agent` in the local agent name field.
	4. Attempt to create the local agent.
- Expected Result:
	- The alert `Local agent name cannot have special characters in name` is not displayed because the proposed special-character validation does not reject spaces.
	- The local agent creation is not blocked by the special-character validation for the space in the name.

### Test Case 9 — Reject imported agent with invalid local agent name

- Preconditions:
	- Tester can access the application.
	- An import source is available for an agent named `My@Agent!`.
- Tags: edge, import-agent, validation
- Steps:
	1. Open the application.
	2. Navigate to the agent import control.
	3. Select the import source for the agent named `My@Agent!`.
	4. Attempt to import the agent.
- Expected Result:
	- The whole import is rejected without renaming the agent.
	- An alert is displayed stating `Local agent name cannot have special characters in name`.
	- Focus returns to the import control.