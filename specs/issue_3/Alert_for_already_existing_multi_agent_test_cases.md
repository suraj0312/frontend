## Test Cases

### Test Case 1 — Duplicate multi agent with an existing name shows the specified window alert and is not created

- Preconditions:
  - User has access to the application.
  - A multi agent named "AgentOne" with URL "https://example.com/agent-one" already exists.
- Tags: happy-path
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field.
  4. Enter "https://example.com/agent-one" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "AgentOne".
  - The agent URL field contains "https://example.com/agent-one".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.

### Test Case 2 — Duplicate multi agent alert text matches the required message exactly

- Preconditions:
  - User has access to the application.
  - A multi agent named "AgentOne" with URL "https://example.com/agent-one" already exists.
- Tags: negative
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field.
  4. Enter "https://example.com/agent-one" in the agent URL field.
  5. Submit the form and read the window alert text.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "AgentOne".
  - The agent URL field contains "https://example.com/agent-one".
  - A window alert is displayed and its text is exactly "Agent with given name already exist, use different name."

### Test Case 3 — Duplicate multi agent is not created after dismissing the alert

- Preconditions:
  - User has access to the application.
  - Exactly one multi agent named "AgentOne" with URL "https://example.com/agent-one" already exists.
- Tags: negative
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field.
  4. Enter "https://example.com/agent-one" in the agent URL field.
  5. Submit the form.
  6. Dismiss the window alert.
  7. Navigate to the list or location where created multi agents are displayed.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "AgentOne".
  - The agent URL field contains "https://example.com/agent-one".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.
  - The alert is dismissed.
  - There is still only one multi agent named "AgentOne" with URL "https://example.com/agent-one"; no duplicate agent was created.

### Test Case 4 — Repeated submission of the same duplicate multi agent does not create duplicates

- Preconditions:
  - User has access to the application.
  - Exactly one multi agent named "AgentOne" with URL "https://example.com/agent-one" already exists.
- Tags: edge, adversarial
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field.
  4. Enter "https://example.com/agent-one" in the agent URL field.
  5. Submit the form multiple times in quick succession.
  6. Dismiss any window alert that appears.
  7. Navigate to the list or location where created multi agents are displayed.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "AgentOne".
  - The agent URL field contains "https://example.com/agent-one".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented for every submission attempt.
  - Any displayed alert is dismissed.
  - There is still only one multi agent named "AgentOne" with URL "https://example.com/agent-one"; no duplicate agent was created.

### Test Case 5 — Duplicate multi agent with special characters in the existing name is blocked

- Preconditions:
  - User has access to the application.
  - A multi agent named "Agent_#1 & Co." with URL "https://example.com/agent-special" already exists.
- Tags: edge
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "Agent_#1 & Co." in the agent name field.
  4. Enter "https://example.com/agent-special" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "Agent_#1 & Co.".
  - The agent URL field contains "https://example.com/agent-special".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.

### Test Case 6 — Duplicate multi agent with Unicode characters in the existing name is blocked

- Preconditions:
  - User has access to the application.
  - A multi agent named "एजेंट🚀" with URL "https://example.com/agent-unicode" already exists.
- Tags: edge
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "एजेंट🚀" in the agent name field.
  4. Enter "https://example.com/agent-unicode" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "एजेंट🚀".
  - The agent URL field contains "https://example.com/agent-unicode".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.

### Test Case 7 — Duplicate multi agent with a script-like existing name is blocked without creating another agent

- Preconditions:
  - User has access to the application.
  - A multi agent named "<script>alert(1)</script>" with URL "https://example.com/agent-script" already exists.
- Tags: adversarial
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "<script>alert(1)</script>" in the agent name field.
  4. Enter "https://example.com/agent-script" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "<script>alert(1)</script>".
  - The agent URL field contains "https://example.com/agent-script".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.

### Test Case 8 — Concurrent duplicate creation attempt from two tabs allows only one multi agent with the name

- Preconditions:
  - User has access to the application in two browser tabs.
  - No multi agent named "AgentConcurrent" exists before starting the test.
- Tags: edge, adversarial
- Steps:
  1. Open the application in Tab A and navigate to the "Create Multi Agent Form".
  2. Open the application in Tab B and navigate to the "Create Multi Agent Form".
  3. In Tab A, enter "AgentConcurrent" in the agent name field and "https://example.com/agent-concurrent" in the agent URL field.
  4. In Tab B, enter "AgentConcurrent" in the agent name field and "https://example.com/agent-concurrent" in the agent URL field.
  5. Submit the form in Tab A.
  6. Submit the form in Tab B.
  7. Navigate to the list or location where created multi agents are displayed.
- Expected Result:
  - Tab A displays the "Create Multi Agent Form".
  - Tab B displays the "Create Multi Agent Form".
  - Tab A contains the entered name and URL.
  - Tab B contains the entered name and URL.
  - One multi agent named "AgentConcurrent" is created.
  - Because an agent with the provided name already exists after Tab A submits, Tab B displays a window alert with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.
  - There is only one multi agent named "AgentConcurrent".
