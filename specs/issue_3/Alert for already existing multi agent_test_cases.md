## Test Cases

### Test Case 1 — Covers Acceptance Criteria #1 — unique agent name does not trigger duplicate-name alert

- Preconditions:
  - The frontend application is available from a stable start URL.
  - A tester account can access the Create Multi Agent Form.
  - An existing multi agent named `Existing Agent` with URL `https://existing-agent.example.com` is already saved.
  - The test name `New Unique Agent` does not already exist.
- Tags: happy-path
- Steps:
  1. Open the frontend application from the stable start URL.
  2. Sign in with a tester account that can access multi-agent creation, if authentication is required.
  3. Navigate to the Create Multi Agent Form.
  4. Enter `New Unique Agent` in the agent name field and `https://new-unique-agent.example.com` in the agent URL field.
  5. Submit the Create Multi Agent Form.
- Expected Result:
  - The frontend application opens successfully.
  - The tester reaches an authenticated state with access to multi-agent creation, if authentication is required.
  - The Create Multi Agent Form is displayed.
  - The form contains the entered name `New Unique Agent` and URL `https://new-unique-agent.example.com`.
  - The duplicate-name alert `Agent with given name already exist, use different name.` is not displayed because the provided name does not already exist.

### Test Case 2 — Covers Acceptance Criteria #1 — duplicate existing name and same URL shows exact alert and blocks creation

- Preconditions:
  - The frontend application is available from a stable start URL.
  - A tester account can access the Create Multi Agent Form.
  - An existing multi agent named `Existing Agent` with URL `https://existing-agent.example.com` is already saved.
- Tags: negative
- Steps:
  1. Open the frontend application from the stable start URL.
  2. Sign in with a tester account that can access multi-agent creation, if authentication is required.
  3. Navigate to the Create Multi Agent Form.
  4. Enter `Existing Agent` in the agent name field and `https://existing-agent.example.com` in the agent URL field.
  5. Submit the Create Multi Agent Form.
- Expected Result:
  - The frontend application opens successfully.
  - The tester reaches an authenticated state with access to multi-agent creation, if authentication is required.
  - The Create Multi Agent Form is displayed.
  - The form contains the entered duplicate name `Existing Agent` and URL `https://existing-agent.example.com`.
  - A window alert is displayed with the exact message `Agent with given name already exist, use different name.`, and creation of the duplicate agent is prevented.

### Test Case 3 — Covers Acceptance Criteria #1 — repeated submission of an existing agent continues to block duplicate creation

- Preconditions:
  - The frontend application is available from a stable start URL.
  - A tester account can access the Create Multi Agent Form.
  - An existing multi agent named `Existing Agent` with URL `https://existing-agent.example.com` is already saved.
- Tags: negative, adversarial
- Steps:
  1. Open the frontend application from the stable start URL.
  2. Sign in with a tester account that can access multi-agent creation, if authentication is required.
  3. Navigate to the Create Multi Agent Form.
  4. Enter `Existing Agent` in the agent name field and `https://existing-agent.example.com` in the agent URL field.
  5. Submit the Create Multi Agent Form, dismiss the alert if required, and submit the same form values again.
- Expected Result:
  - The frontend application opens successfully.
  - The tester reaches an authenticated state with access to multi-agent creation, if authentication is required.
  - The Create Multi Agent Form is displayed.
  - The form contains the entered duplicate name `Existing Agent` and URL `https://existing-agent.example.com`.
  - Each submission attempt displays a window alert with the exact message `Agent with given name already exist, use different name.`, and creation of a duplicate agent is prevented.

### Test Case 4 — Covers Acceptance Criteria #1 — duplicate creation is blocked after reopening the form

- Preconditions:
  - The frontend application is available from a stable start URL.
  - A tester account can access the Create Multi Agent Form.
  - An existing multi agent named `Existing Agent` with URL `https://existing-agent.example.com` is already saved.
- Tags: edge
- Steps:
  1. Open the frontend application from the stable start URL.
  2. Sign in with a tester account that can access multi-agent creation, if authentication is required.
  3. Navigate to the Create Multi Agent Form.
  4. Leave the Create Multi Agent Form, then navigate back to the Create Multi Agent Form.
  5. Enter `Existing Agent` in the agent name field and `https://existing-agent.example.com` in the agent URL field, then submit the form.
- Expected Result:
  - The frontend application opens successfully.
  - The tester reaches an authenticated state with access to multi-agent creation, if authentication is required.
  - The Create Multi Agent Form is displayed.
  - The tester can return to the Create Multi Agent Form from a stable application state.
  - A window alert is displayed with the exact message `Agent with given name already exist, use different name.`, and creation of the duplicate agent is prevented.

### Test Case 5 — Covers Acceptance Criteria #1 — duplicate creation is blocked after page refresh before submission

- Preconditions:
  - The frontend application is available from a stable start URL.
  - A tester account can access the Create Multi Agent Form.
  - An existing multi agent named `Existing Agent` with URL `https://existing-agent.example.com` is already saved.
- Tags: edge
- Steps:
  1. Open the frontend application from the stable start URL.
  2. Sign in with a tester account that can access multi-agent creation, if authentication is required.
  3. Navigate to the Create Multi Agent Form.
  4. Refresh the page and return to the Create Multi Agent Form if the refresh moves the tester away from it.
  5. Enter `Existing Agent` in the agent name field and `https://existing-agent.example.com` in the agent URL field, then submit the form.
- Expected Result:
  - The frontend application opens successfully.
  - The tester reaches an authenticated state with access to multi-agent creation, if authentication is required.
  - The Create Multi Agent Form is displayed.
  - The Create Multi Agent Form is available after refresh or after returning to it from the refreshed application state.
  - A window alert is displayed with the exact message `Agent with given name already exist, use different name.`, and creation of the duplicate agent is prevented.
