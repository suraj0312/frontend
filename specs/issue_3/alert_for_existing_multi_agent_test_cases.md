## Test Cases

### Create Multi Agent Form

### Test Case 1 — Alert shown when agent name already exists (same name and URL)

- Preconditions:
	- An agent named "AgentOne" with a URL already exists
	- User can open the "Create Multi Agent Form"
- Tags: happy-path, duplicate-agent-name, create-multi-agent
- Steps:
	1. Open the "Create Multi Agent Form".
	2. Enter "AgentOne" as the agent name.
	3. Enter the same URL that the existing "AgentOne" uses.
	4. Submit the form to create the agent.
- Expected Result:
	- A window alert is displayed with the message "Agent with given name already exist, use different name."
	- The duplicate agent is not created.

### Test Case 2 — Duplicate agent is not added after the alert

- Preconditions:
	- An agent named "AgentOne" already exists, and exactly one agent with this name is listed
	- User can open the "Create Multi Agent Form"
- Tags: negative, duplicate-agent-name, create-multi-agent
- Steps:
	1. Open the "Create Multi Agent Form".
	2. Enter "AgentOne" as the agent name.
	3. Enter the same URL that the existing "AgentOne" uses.
	4. Submit the form.
	5. Close the window alert.
	6. Look at the list of agents.
- Expected Result:
	- The alert "Agent with given name already exist, use different name." was displayed.
	- Only one agent named "AgentOne" exists. No duplicate was created.

### Test Case 3 — Alert shown again when the duplicate submission is repeated

- Preconditions:
	- An agent named "AgentOne" already exists
	- User can open the "Create Multi Agent Form"
- Tags: edge, duplicate-agent-name, create-multi-agent, repeated-action
- Steps:
	1. Open the "Create Multi Agent Form".
	2. Enter "AgentOne" as the agent name.
	3. Enter the same URL that the existing "AgentOne" uses.
	4. Submit the form and close the window alert.
	5. Submit the form again with the same name and URL.
- Expected Result:
	- The window alert "Agent with given name already exist, use different name." is displayed again on the second submission.
	- The duplicate agent is not created.
