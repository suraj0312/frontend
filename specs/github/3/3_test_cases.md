## Test Cases

### Test Case 1 — Duplicate agent name shows alert and blocks creation

- Preconditions:
	- The application is available from its normal entry point.
	- An agent already exists with the name `Existing Agent`.
- Tags: happy-path, create-multi-agent-form, duplicate-name
- Steps:
	1. Open the application from its normal entry point.
	2. Navigate to the "Create Multi Agent Form" functionality.
	3. Enter `Existing Agent` as the agent name.
	4. Enter a URL for the agent.
	5. Submit the form to create the agent.
- Expected Result:
	- A window alert is displayed with the exact message: "Agent with given name already exist, use different name."
	- The duplicate agent is not created.

### Test Case 2 — Duplicate agent name with a different URL still blocks creation

- Preconditions:
	- The application is available from its normal entry point.
	- An agent already exists with the name `Existing Agent` and URL `https://example.com/original`.
- Tags: negative, create-multi-agent-form, duplicate-name
- Steps:
	1. Open the application from its normal entry point.
	2. Navigate to the "Create Multi Agent Form" functionality.
	3. Enter `Existing Agent` as the agent name.
	4. Enter `https://example.com/different` as the agent URL.
	5. Submit the form to create the agent.
- Expected Result:
	- A window alert is displayed with the exact message: "Agent with given name already exist, use different name."
	- The duplicate agent is not created.

### Test Case 3 — Duplicate agent name with the same URL still blocks creation

- Preconditions:
	- The application is available from its normal entry point.
	- An agent already exists with the name `Existing Agent` and URL `https://example.com/original`.
- Tags: negative, create-multi-agent-form, duplicate-name
- Steps:
	1. Open the application from its normal entry point.
	2. Navigate to the "Create Multi Agent Form" functionality.
	3. Enter `Existing Agent` as the agent name.
	4. Enter `https://example.com/original` as the agent URL.
	5. Submit the form to create the agent.
- Expected Result:
	- A window alert is displayed with the exact message: "Agent with given name already exist, use different name."
	- The duplicate agent is not created.

### Test Case 4 — Repeated duplicate submission does not create duplicate agent

- Preconditions:
	- The application is available from its normal entry point.
	- An agent already exists with the name `Existing Agent`.
- Tags: edge, create-multi-agent-form, repeated-action, duplicate-name
- Steps:
	1. Open the application from its normal entry point.
	2. Navigate to the "Create Multi Agent Form" functionality.
	3. Enter `Existing Agent` as the agent name.
	4. Enter a URL for the agent.
	5. Submit the form to create the agent.
	6. Dismiss the window alert.
	7. Submit the form again without changing the agent name.
- Expected Result:
	- A window alert is displayed with the exact message: "Agent with given name already exist, use different name."
	- The duplicate agent is not created.

### Test Case 5 — Duplicate name among agents entered in the multi-agent form is blocked

- Preconditions:
	- The application is available from its normal entry point.
	- The "Create Multi Agent Form" functionality allows entering multiple agents before submitting.
- Tags: edge, create-multi-agent-form, duplicate-name
- Steps:
	1. Open the application from its normal entry point.
	2. Navigate to the "Create Multi Agent Form" functionality.
	3. Enter a first agent with name `Repeated Agent` and a URL.
	4. Enter another agent with name `Repeated Agent` and a URL.
	5. Submit the form to create the agents.
- Expected Result:
	- A window alert is displayed with the exact message: "Agent with given name already exist, use different name."
	- The duplicate agent is not created.
