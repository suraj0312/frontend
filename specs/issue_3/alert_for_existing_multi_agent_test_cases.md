## Test Cases

### Create Multi Agent Form

### Test Case 1 — Alert shown when agent name already exists

- Preconditions:
	- A multi agent named "AgentOne" with URL "http://example.com/agent" already exists
- Tags: happy-path, duplicate-agent-name, create-multi-agent
- Steps:
	1. Open the "Create Multi Agent Form"
	2. Enter "AgentOne" as the agent name
	3. Enter "http://example.com/agent" as the URL
	4. Submit the form
- Expected Result:
	- A window alert is displayed
	- The alert message is: "Agent with given name already exist, use different name."

### Test Case 2 — Duplicate agent is not created

- Preconditions:
	- A multi agent named "AgentOne" with URL "http://example.com/agent" already exists
	- Note the number of agents currently listed
- Tags: negative, duplicate-agent-name, create-multi-agent
- Steps:
	1. Open the "Create Multi Agent Form"
	2. Enter "AgentOne" as the agent name
	3. Enter "http://example.com/agent" as the URL
	4. Submit the form
	5. Dismiss the window alert
	6. Check the list of multi agents
- Expected Result:
	- The duplicate agent is not created
	- The number of agents is the same as before the submission
	- Only one agent named "AgentOne" exists

### Test Case 3 — Alert shown again when the duplicate submission is repeated

- Preconditions:
	- A multi agent named "AgentOne" with URL "http://example.com/agent" already exists
- Tags: edge, duplicate-agent-name, create-multi-agent
- Steps:
	1. Open the "Create Multi Agent Form"
	2. Enter "AgentOne" as the agent name
	3. Enter "http://example.com/agent" as the URL
	4. Submit the form
	5. Dismiss the window alert
	6. Submit the form again with the same name and URL
	7. Dismiss the window alert
	8. Check the list of multi agents
- Expected Result:
	- The window alert with the message "Agent with given name already exist, use different name." is displayed after each submission
	- The duplicate agent is not created
	- Only one agent named "AgentOne" exists
