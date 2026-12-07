## Test Cases

### Test Case 1 — Duplicate multi-agent creation is blocked when the provided agent name already exists

- Preconditions:
  - The application frontend URL is available.
  - A user account with permission to access the Create Multi Agent Form is available, if authentication is required.
  - An existing multi agent is already saved with name `Existing Agent` and URL `https://example.com/existing-agent`.
- Tags: happy-path
- Steps:
  1. Open the application frontend URL.
  2. If authentication is required, sign in with a user account that can access the multi-agent creation area.
  3. Navigate to the Create Multi Agent Form.
  4. Enter `Existing Agent` in the agent name field and `https://example.com/existing-agent` in the URL field.
  5. Submit the Create Multi Agent Form.
- Expected Result:
  - The application opens from a stable entry point.
  - The user is signed in and can access the multi-agent creation area, if authentication is required.
  - The Create Multi Agent Form is displayed.
  - The form contains the provided duplicate agent name and URL values.
  - Covers Acceptance Criteria #1 — the system displays a window alert with the exact message `Agent with given name already exist, use different name.` and prevents creation of the duplicate agent.

### Test Case 2 — Duplicate multi-agent creation remains blocked after dismissing the duplicate-name alert and resubmitting unchanged data

- Preconditions:
  - The application frontend URL is available.
  - A user account with permission to access the Create Multi Agent Form is available, if authentication is required.
  - An existing multi agent is already saved with name `Existing Agent` and URL `https://example.com/existing-agent`.
- Tags: negative, adversarial
- Steps:
  1. Open the application frontend URL.
  2. If authentication is required, sign in with a user account that can access the multi-agent creation area.
  3. Navigate to the Create Multi Agent Form.
  4. Enter `Existing Agent` in the agent name field and `https://example.com/existing-agent` in the URL field.
  5. Submit the form, dismiss the duplicate-name window alert, and submit the unchanged form again.
- Expected Result:
  - The application opens from a stable entry point.
  - The user is signed in and can access the multi-agent creation area, if authentication is required.
  - The Create Multi Agent Form is displayed.
  - The form contains the provided duplicate agent name and URL values.
  - Covers Acceptance Criteria #1 — each submission attempt with the existing agent name displays a window alert with the exact message `Agent with given name already exist, use different name.` and prevents creation of the duplicate agent.

### Test Case 3 — Rapid repeated submit attempts using an existing agent name do not create duplicate agents

- Preconditions:
  - The application frontend URL is available.
  - A user account with permission to access the Create Multi Agent Form is available, if authentication is required.
  - An existing multi agent is already saved with name `Existing Agent` and URL `https://example.com/existing-agent`.
- Tags: negative, adversarial
- Steps:
  1. Open the application frontend URL.
  2. If authentication is required, sign in with a user account that can access the multi-agent creation area.
  3. Navigate to the Create Multi Agent Form.
  4. Enter `Existing Agent` in the agent name field and `https://example.com/existing-agent` in the URL field.
  5. Trigger the form submission repeatedly in quick succession, such as by rapidly selecting the submit action more than once.
- Expected Result:
  - The application opens from a stable entry point.
  - The user is signed in and can access the multi-agent creation area, if authentication is required.
  - The Create Multi Agent Form is displayed.
  - The form contains the provided duplicate agent name and URL values.
  - Covers Acceptance Criteria #1 — the system displays a window alert with the exact message `Agent with given name already exist, use different name.` and prevents creation of any duplicate agent for the existing name.

### Test Case 4 — Existing agent name containing special characters is treated as a duplicate when entered exactly

- Preconditions:
  - The application frontend URL is available.
  - A user account with permission to access the Create Multi Agent Form is available, if authentication is required.
  - An existing multi agent is already saved with name `Agent <script> 🚀` and URL `https://example.com/special-agent`.
- Tags: edge, adversarial
- Steps:
  1. Open the application frontend URL.
  2. If authentication is required, sign in with a user account that can access the multi-agent creation area.
  3. Navigate to the Create Multi Agent Form.
  4. Enter `Agent <script> 🚀` in the agent name field and `https://example.com/special-agent` in the URL field.
  5. Submit the Create Multi Agent Form.
- Expected Result:
  - The application opens from a stable entry point.
  - The user is signed in and can access the multi-agent creation area, if authentication is required.
  - The Create Multi Agent Form is displayed.
  - The form contains the provided duplicate agent name and URL values, including the special characters and emoji.
  - Covers Acceptance Criteria #1 — the system displays a window alert with the exact message `Agent with given name already exist, use different name.` and prevents creation of the duplicate agent.

### Test Case 5 — Duplicate-name creation is blocked after browser refresh before submission

- Preconditions:
  - The application frontend URL is available.
  - A user account with permission to access the Create Multi Agent Form is available, if authentication is required.
  - An existing multi agent is already saved with name `Existing Agent` and URL `https://example.com/existing-agent`.
- Tags: edge
- Steps:
  1. Open the application frontend URL.
  2. If authentication is required, sign in with a user account that can access the multi-agent creation area.
  3. Navigate to the Create Multi Agent Form.
  4. Refresh the page, then enter `Existing Agent` in the agent name field and `https://example.com/existing-agent` in the URL field.
  5. Submit the Create Multi Agent Form.
- Expected Result:
  - The application opens from a stable entry point.
  - The user is signed in and can access the multi-agent creation area, if authentication is required.
  - The Create Multi Agent Form is displayed.
  - After refresh, the form can be filled with the duplicate agent name and URL values.
  - Covers Acceptance Criteria #1 — the system displays a window alert with the exact message `Agent with given name already exist, use different name.` and prevents creation of the duplicate agent.
