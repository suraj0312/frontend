## Test Cases

### Test Case 1 — Create Local Agent rejects the documented special-character name example

- Preconditions:
  - The application is available from a stable entry URL.
  - The tester has access to any account or local environment state required to open the "Create Local Agent" form.
  - No local agent named "My@Agent!" exists before the test begins.
- Tags: happy-path, negative
- Steps:
  1. Open the application entry URL.
  2. Sign in if authentication is required by the environment.
  3. Navigate to the "Create Local Agent" form.
  4. Enter "My@Agent!" in the local agent name input.
  5. Attempt to create the local agent.
  6. Dismiss the alert if it is displayed.
  7. Check the local agent list or current creation flow state for "My@Agent!".
- Expected Result:
  - The application entry page is displayed.
  - The authenticated application area is displayed if sign-in is required.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "My@Agent!".
  - A window alert is displayed with the exact message "Local agent name cannot have special characters in name", and local agent creation is halted.
  - The alert is dismissed and the user remains in a state where the invalid local agent has not been created.
  - No local agent named "My@Agent!" is created.

### Test Case 2 — Create Local Agent rejects a name with a special character at the beginning

- Preconditions:
  - The application is available from a stable entry URL.
  - The tester has access to any account or local environment state required to open the "Create Local Agent" form.
  - No local agent named "@MyAgent" exists before the test begins.
- Tags: edge, negative
- Steps:
  1. Open the application entry URL.
  2. Sign in if authentication is required by the environment.
  3. Navigate to the "Create Local Agent" form.
  4. Enter "@MyAgent" in the local agent name input.
  5. Attempt to create the local agent.
  6. Dismiss the alert if it is displayed.
  7. Check the local agent list or current creation flow state for "@MyAgent".
- Expected Result:
  - The application entry page is displayed.
  - The authenticated application area is displayed if sign-in is required.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "@MyAgent".
  - A window alert is displayed with the exact message "Local agent name cannot have special characters in name", and local agent creation is halted.
  - The alert is dismissed and the user remains in a state where the invalid local agent has not been created.
  - No local agent named "@MyAgent" is created.

### Test Case 3 — Create Local Agent rejects a name with a special character at the end

- Preconditions:
  - The application is available from a stable entry URL.
  - The tester has access to any account or local environment state required to open the "Create Local Agent" form.
  - No local agent named "MyAgent!" exists before the test begins.
- Tags: edge, negative
- Steps:
  1. Open the application entry URL.
  2. Sign in if authentication is required by the environment.
  3. Navigate to the "Create Local Agent" form.
  4. Enter "MyAgent!" in the local agent name input.
  5. Attempt to create the local agent.
  6. Dismiss the alert if it is displayed.
  7. Check the local agent list or current creation flow state for "MyAgent!".
- Expected Result:
  - The application entry page is displayed.
  - The authenticated application area is displayed if sign-in is required.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "MyAgent!".
  - A window alert is displayed with the exact message "Local agent name cannot have special characters in name", and local agent creation is halted.
  - The alert is dismissed and the user remains in a state where the invalid local agent has not been created.
  - No local agent named "MyAgent!" is created.

### Test Case 4 — Create Local Agent rejects a name made only of documented special characters

- Preconditions:
  - The application is available from a stable entry URL.
  - The tester has access to any account or local environment state required to open the "Create Local Agent" form.
  - No local agent named "!!!" exists before the test begins.
- Tags: edge, negative
- Steps:
  1. Open the application entry URL.
  2. Sign in if authentication is required by the environment.
  3. Navigate to the "Create Local Agent" form.
  4. Enter "!!!" in the local agent name input.
  5. Attempt to create the local agent.
  6. Dismiss the alert if it is displayed.
  7. Check the local agent list or current creation flow state for "!!!".
- Expected Result:
  - The application entry page is displayed.
  - The authenticated application area is displayed if sign-in is required.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "!!!".
  - A window alert is displayed with the exact message "Local agent name cannot have special characters in name", and local agent creation is halted.
  - The alert is dismissed and the user remains in a state where the invalid local agent has not been created.
  - No local agent named "!!!" is created.

### Test Case 5 — Create Local Agent rejects a very long name containing a documented special character

- Preconditions:
  - The application is available from a stable entry URL.
  - The tester has access to any account or local environment state required to open the "Create Local Agent" form.
  - No local agent exists with the exact long name used in this test.
- Tags: edge, adversarial, negative
- Steps:
  1. Open the application entry URL.
  2. Sign in if authentication is required by the environment.
  3. Navigate to the "Create Local Agent" form.
  4. Enter a very long local agent name that includes "@", such as "AgentAgentAgentAgentAgentAgentAgentAgentAgentAgent@".
  5. Attempt to create the local agent.
  6. Dismiss the alert if it is displayed.
  7. Check the local agent list or current creation flow state for the entered long name.
- Expected Result:
  - The application entry page is displayed.
  - The authenticated application area is displayed if sign-in is required.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains the entered long name.
  - A window alert is displayed with the exact message "Local agent name cannot have special characters in name", and local agent creation is halted.
  - The alert is dismissed and the user remains in a state where the invalid local agent has not been created.
  - No local agent is created with the entered long name.

### Test Case 6 — Correcting the invalid name after the alert allows the user to proceed without the special-character alert

- Preconditions:
  - The application is available from a stable entry URL.
  - The tester has access to any account or local environment state required to open the "Create Local Agent" form.
  - No local agent named "My@Agent!" exists before the test begins.
- Tags: cross-ac, edge
- Steps:
  1. Open the application entry URL.
  2. Sign in if authentication is required by the environment.
  3. Navigate to the "Create Local Agent" form.
  4. Enter "My@Agent!" in the local agent name input.
  5. Attempt to create the local agent.
  6. Dismiss the alert if it is displayed.
  7. Replace the local agent name with "MyAgent".
  8. Attempt to create the local agent again.
- Expected Result:
  - The application entry page is displayed.
  - The authenticated application area is displayed if sign-in is required.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "My@Agent!".
  - A window alert is displayed with the exact message "Local agent name cannot have special characters in name", and local agent creation is halted.
  - The alert is dismissed and the invalid local agent has not been created.
  - The local agent name input contains "MyAgent".
  - The special-character alert is not displayed for "MyAgent" because the name no longer contains the documented special characters from the issue example.

### Test Case 7 — Rapid repeated create attempts with an invalid name do not create the local agent

- Preconditions:
  - The application is available from a stable entry URL.
  - The tester has access to any account or local environment state required to open the "Create Local Agent" form.
  - No local agent named "My@Agent!" exists before the test begins.
- Tags: adversarial, negative
- Steps:
  1. Open the application entry URL.
  2. Sign in if authentication is required by the environment.
  3. Navigate to the "Create Local Agent" form.
  4. Enter "My@Agent!" in the local agent name input.
  5. Attempt to create the local agent more than once in rapid succession, dismissing any blocking alert as needed between attempts.
  6. Check the local agent list or current creation flow state for "My@Agent!".
- Expected Result:
  - The application entry page is displayed.
  - The authenticated application area is displayed if sign-in is required.
  - The "Create Local Agent" form is displayed.
  - The local agent name input contains "My@Agent!".
  - Each create attempt with the invalid name displays a window alert with the exact message "Local agent name cannot have special characters in name", and local agent creation is halted.
  - No local agent named "My@Agent!" is created.
