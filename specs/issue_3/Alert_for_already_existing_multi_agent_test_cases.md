## Test Cases

### Test Case 1 — Covers Acceptance Criteria #1 - happy path: creating an agent with an existing name shows the alert

- Preconditions:
  - User can open the application.
  - A multi agent named "AgentOne" with URL "https://example.com/agent" already exists.
- Tags: happy-path
- Steps:
  1. Open the application URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field.
  4. Enter "https://example.com/agent" in the URL field.
  5. Submit the form.
- Expected Result:
  - The "Create Multi Agent Form" is shown.
  - A window alert is displayed with the message "Agent with given name already exist, use different name."
  - The duplicate agent is not created.

### Test Case 2 — Covers Acceptance Criteria #1 - negative: duplicate agent is not added after the alert is dismissed

- Preconditions:
  - User can open the application.
  - Exactly one multi agent named "AgentOne" exists.
- Tags: negative
- Steps:
  1. Open the application URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field and "https://example.com/agent" in the URL field.
  4. Submit the form.
  5. Click OK on the window alert.
  6. Go to the list of multi agents.
- Expected Result:
  - The window alert shows "Agent with given name already exist, use different name."
  - Only one agent named "AgentOne" is in the list. No second agent was created.

### Test Case 3 — Covers Acceptance Criteria #1 - negative: refreshing the page after the alert does not create the duplicate agent

- Preconditions:
  - User can open the application.
  - Exactly one multi agent named "AgentOne" exists.
- Tags: negative, edge
- Steps:
  1. Open the application URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" and "https://example.com/agent", then submit the form.
  4. Click OK on the window alert.
  5. Refresh the browser page.
  6. Go to the list of multi agents.
- Expected Result:
  - The window alert shows "Agent with given name already exist, use different name."
  - After the refresh, only one agent named "AgentOne" is in the list.

### Test Case 4 — Covers Acceptance Criteria #1 - edge: double submit with an existing name

- Preconditions:
  - User can open the application.
  - Exactly one multi agent named "AgentOne" exists.
- Tags: edge, adversarial
- Steps:
  1. Open the application URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" and "https://example.com/agent".
  4. Double-click the submit button quickly.
  5. Click OK on any window alert that appears.
  6. Go to the list of multi agents.
- Expected Result:
  - The window alert "Agent with given name already exist, use different name." is displayed.
  - No duplicate agent is created. Only one agent named "AgentOne" is in the list.

### Test Case 5 — Covers Acceptance Criteria #1 - edge: user changes to a different name after the alert and submits again

- Preconditions:
  - User can open the application.
  - A multi agent named "AgentOne" exists. No agent named "AgentTwo" exists.
  - No agent uses the URL "https://example.com/agent-two".
- Tags: edge, cross-ac
- Steps:
  1. Open the application URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" and "https://example.com/agent", then submit the form.
  4. Click OK on the window alert.
  5. Change the agent name to "AgentTwo" and the URL to "https://example.com/agent-two".
  6. Submit the form again.
- Expected Result:
  - After step 3, the window alert shows "Agent with given name already exist, use different name."
  - After step 6, the alert "Agent with given name already exist, use different name." is not shown again, because the name "AgentTwo" does not exist.

### Test Case 6 — Covers Acceptance Criteria #1 - negative: a new unique name does not trigger the duplicate alert

- Preconditions:
  - User can open the application.
  - A multi agent named "AgentOne" exists. No agent named "BrandNewAgent" exists.
  - No agent uses the URL "https://example.com/new-agent".
- Tags: negative
- Steps:
  1. Open the application URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "BrandNewAgent" in the agent name field and "https://example.com/new-agent" in the URL field.
  4. Submit the form.
- Expected Result:
  - The alert "Agent with given name already exist, use different name." is not displayed.

### Test Case 7 — Covers Acceptance Criteria #1 - adversarial: the alert is shown for an existing name that has special characters

- Preconditions:
  - User can open the application.
  - A multi agent named "Agent_#1 (test) é" with URL "https://example.com/special" already exists.
- Tags: adversarial, edge
- Steps:
  1. Open the application URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "Agent_#1 (test) é" in the agent name field.
  4. Enter "https://example.com/special" in the URL field.
  5. Submit the form.
- Expected Result:
  - A window alert is displayed with the message "Agent with given name already exist, use different name."
  - The duplicate agent is not created.
