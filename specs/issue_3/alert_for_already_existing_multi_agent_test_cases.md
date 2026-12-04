## Test Cases

### Create Multi Agent Form

### Test Case 1 — Alert when name matches an existing Multi Agent

- Preconditions:
	- A Multi Agent named "AgentOne" already exists
- Tags: happy-path, duplicate-name, create-multi-agent
- Steps:
	1. Open the "Create Multi Agent Form".
	2. Enter "AgentOne" in the agent name field.
	3. Fill in the other fields of the form.
	4. Submit the form to create the agent.
- Expected Result:
	- A window alert is displayed with the message "Agent with given name already exist, use different name."
	- The duplicate agent is not created.

### Test Case 2 — Alert when name matches an existing Local Agent

- Preconditions:
	- A Local Agent named "AgentOne" already exists
- Tags: negative, cross-agent-type, duplicate-name, create-multi-agent
- Steps:
	1. Open the "Create Multi Agent Form".
	2. Enter "AgentOne" in the agent name field.
	3. Fill in the other fields of the form.
	4. Submit the form to create the agent.
- Expected Result:
	- A window alert is displayed with the message "Agent with given name already exist, use different name."
	- The duplicate agent is not created.

### Test Case 3 — Alert when name matches an existing A2A Agent

- Preconditions:
	- An A2A Agent named "AgentOne" already exists
- Tags: negative, cross-agent-type, duplicate-name, create-multi-agent
- Steps:
	1. Open the "Create Multi Agent Form".
	2. Enter "AgentOne" in the agent name field.
	3. Fill in the other fields of the form.
	4. Submit the form to create the agent.
- Expected Result:
	- A window alert is displayed with the message "Agent with given name already exist, use different name."
	- The duplicate agent is not created.

### Test Case 4 — Alert when both name and URL match an existing agent

- Preconditions:
	- An agent named "AgentOne" with URL "http://example.com/agent" already exists
- Tags: negative, duplicate-name, duplicate-url, create-multi-agent
- Steps:
	1. Open the "Create Multi Agent Form".
	2. Enter "AgentOne" in the agent name field.
	3. Enter "http://example.com/agent" in the URL field.
	4. Submit the form to create the agent.
- Expected Result:
	- A window alert is displayed with the message "Agent with given name already exist, use different name."
	- The duplicate agent is not created.

### Test Case 5 — Repeat submission with an existing name

- Preconditions:
	- An agent named "AgentOne" already exists
- Tags: edge, repeated-action, duplicate-name, create-multi-agent
- Steps:
	1. Open the "Create Multi Agent Form".
	2. Enter "AgentOne" in the agent name field.
	3. Fill in the other fields of the form.
	4. Submit the form to create the agent.
	5. Close the alert.
	6. Submit the form again without changing the name.
- Expected Result:
	- A window alert is displayed with the message "Agent with given name already exist, use different name." each time the form is submitted.
	- The duplicate agent is not created.
