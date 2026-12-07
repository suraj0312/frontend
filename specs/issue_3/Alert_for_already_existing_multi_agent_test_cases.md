## Test Cases

### Test Case 1 — Creating a multi agent with an already existing name and the same URL shows the duplicate alert and is blocked

- Preconditions:
  - User has access to the application and can open the "Create Multi Agent Form".
  - A multi agent named "AgentOne" with URL "https://example.com/agent-one" already exists.
- Tags: happy-path
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field.
  4. Enter "https://example.com/agent-one" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application loads.
  - The "Create Multi Agent Form" is displayed.
  - The name field contains "AgentOne".
  - The URL field contains "https://example.com/agent-one".
  - A window alert is displayed with the message: "Agent with given name already exist, use different name." and the duplicate agent is not created.

### Test Case 2 — Creating a multi agent with an already existing name and a different URL shows the duplicate alert

- Preconditions:
  - A multi agent named "AgentOne" with URL "https://example.com/agent-one" already exists.
- Tags: negative
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field.
  4. Enter "https://example.com/another-agent" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application loads.
  - The "Create Multi Agent Form" is displayed.
  - The name field contains "AgentOne".
  - The URL field contains "https://example.com/another-agent".
  - A window alert is displayed with the message: "Agent with given name already exist, use different name." and no new agent is created.

### Test Case 3 — Alert text matches the specified message exactly

- Preconditions:
  - A multi agent named "AgentOne" already exists.
- Tags: negative
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field and a valid URL in the agent URL field.
  4. Submit the form.
  5. Read the text of the window alert.
- Expected Result:
  - The application loads.
  - The "Create Multi Agent Form" is displayed.
  - The fields are populated.
  - A window alert (browser-native, not an inline message) is displayed.
  - The alert text is exactly "Agent with given name already exist, use different name."

### Test Case 4 — No duplicate agent exists after dismissing the alert

- Preconditions:
  - Exactly one multi agent named "AgentOne" exists.
- Tags: negative
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field and a valid URL in the agent URL field.
  4. Submit the form.
  5. Dismiss the window alert.
  6. Navigate to the list of agents.
- Expected Result:
  - The application loads.
  - The "Create Multi Agent Form" is displayed.
  - The fields are populated.
  - The duplicate-name alert is displayed.
  - The alert closes and no agent is created as a result of the submission.
  - Only one agent named "AgentOne" is listed.

### Test Case 5 — A unique name is accepted and no duplicate alert is shown

- Preconditions:
  - A multi agent named "AgentOne" already exists.
  - No agent named "AgentTwo" exists.
- Tags: happy-path
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentTwo" in the agent name field.
  4. Enter a valid URL in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application loads.
  - The "Create Multi Agent Form" is displayed.
  - The name field contains "AgentTwo".
  - The URL field contains the entered URL.
  - No duplicate-name alert is displayed and the agent "AgentTwo" is created.

### Test Case 6 — Rapid repeated submission of a duplicate name does not create a duplicate agent

- Preconditions:
  - A multi agent named "AgentOne" already exists.
- Tags: edge, adversarial
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field and a valid URL in the agent URL field.
  4. Click the submit button several times in quick succession.
  5. Dismiss every alert that appears.
  6. Navigate to the list of agents.
- Expected Result:
  - The application loads.
  - The "Create Multi Agent Form" is displayed.
  - The fields are populated.
  - The duplicate-name alert is displayed with the message "Agent with given name already exist, use different name."
  - No agent is created, regardless of how many alerts appear.
  - Only one agent named "AgentOne" is listed.

### Test Case 7 — Duplicate name is still blocked after a page refresh

- Preconditions:
  - A multi agent named "AgentOne" was created in an earlier session.
- Tags: edge
- Steps:
  1. Open the application in a fresh browser session.
  2. Navigate to the "Create Multi Agent Form".
  3. Refresh the page.
  4. Navigate to the "Create Multi Agent Form" again if needed.
  5. Enter "AgentOne" in the agent name field and a valid URL in the agent URL field.
  6. Submit the form.
- Expected Result:
  - The application loads.
  - The "Create Multi Agent Form" is displayed.
  - The page reloads without error.
  - The "Create Multi Agent Form" is displayed.
  - The fields are populated.
  - The duplicate-name alert "Agent with given name already exist, use different name." is displayed and no agent is created.

### Test Case 8 — Two tabs create the same new name; the second submission is blocked

- Preconditions:
  - No agent named "AgentConcurrent" exists.
- Tags: edge, adversarial
- Steps:
  1. Open the application in Tab A and navigate to the "Create Multi Agent Form".
  2. Open the application in Tab B and navigate to the "Create Multi Agent Form".
  3. In Tab A, enter "AgentConcurrent" and a valid URL.
  4. In Tab B, enter "AgentConcurrent" and a valid URL.
  5. Submit the form in Tab A.
  6. Submit the form in Tab B.
  7. Navigate to the list of agents.
- Expected Result:
  - Tab A shows the "Create Multi Agent Form".
  - Tab B shows the "Create Multi Agent Form".
  - Tab A fields are populated.
  - Tab B fields are populated.
  - The agent "AgentConcurrent" is created in Tab A.
  - The duplicate-name alert "Agent with given name already exist, use different name." is displayed in Tab B and no second agent is created.
  - Only one agent named "AgentConcurrent" is listed.

### Test Case 9 — Duplicate name containing special characters is blocked

- Preconditions:
  - A multi agent named "Agent_#1 & Co." already exists.
- Tags: edge
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "Agent_#1 & Co." in the agent name field and a valid URL in the agent URL field.
  4. Submit the form.
- Expected Result:
  - The application loads.
  - The "Create Multi Agent Form" is displayed.
  - The name field contains "Agent_#1 & Co.".
  - The fields are populated.
  - The duplicate-name alert "Agent with given name already exist, use different name." is displayed and no agent is created.
