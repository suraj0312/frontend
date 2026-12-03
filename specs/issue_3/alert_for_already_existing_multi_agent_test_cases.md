## Test Cases

### Test Case 1 — Show alert when creating an agent with an existing name

- Preconditions:
	- The "Create Multi Agent Form" is available.
	- An agent already exists with the target name.
- Tags: happy-path, create-multi-agent-form
- Steps:
	1. Open the "Create Multi Agent Form".
	2. Enter a name that already exists for another agent.
	3. Submit the form to create the agent.
- Expected Result:
	- A window alert is displayed with the message: `Agent with given name already exist, use different name.`
	- The duplicate agent is not created.

### Test Case 2 — Prevent duplicate agent creation after alert is shown

- Preconditions:
	- The "Create Multi Agent Form" is available.
	- An agent already exists with the target name.
- Tags: edge, create-multi-agent-form
- Steps:
	1. Open the "Create Multi Agent Form".
	2. Enter a name that already exists for another agent.
	3. Submit the form to create the agent.
- Expected Result:
	- A window alert is displayed with the message: `Agent with given name already exist, use different name.`
	- The duplicate agent is not created.
