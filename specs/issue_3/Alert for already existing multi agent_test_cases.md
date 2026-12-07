# Test Cases — Issue #3: Alert for already existing multi agent

Source: https://github.com/suraj0312/frontend/issues/3

## Scope

These test cases cover the clear Acceptance Criteria from issue #3:

> If an agent with the provided name already exists, the system should display a window alert with the message: "Agent with given name already exist, use different name." and prevent the creation of the duplicate agent.

No target URL/environment was provided, so the steps are written from the issue Acceptance Criteria without live UI exploration.

## Test Cases

### Test Case 1 — Existing agent name shows exact window alert and prevents duplicate creation

- Preconditions:
  - The application is available to open from its normal entry URL.
  - The tester has access to create multi agents.
  - An agent with the exact name `AgentOne` already exists.
  - Record the current number of agents named exactly `AgentOne` before starting the test.
- Tags: happy-path
- Steps:
  1. Open the application entry URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter `AgentOne` in the agent name field.
  4. Enter a URL value in the URL field.
  5. Submit the form.
  6. Dismiss the window alert.
  7. Navigate to the location where existing multi agents can be viewed.
  8. Check the number of agents named exactly `AgentOne`.
- Expected Result:
  - The "Create Multi Agent Form" is available.
  - The submitted agent name matches the name of an existing agent.
  - A window alert is displayed with the exact message: `Agent with given name already exist, use different name.`
  - The duplicate agent is not created.
  - The number of agents named exactly `AgentOne` remains the same as it was before the test.

### Test Case 2 — Existing agent name with same URL is blocked

- Preconditions:
  - The application is available to open from its normal entry URL.
  - The tester has access to create multi agents.
  - An agent exists with the exact name `AgentOne` and URL `https://example.com/agent-one`.
  - Record the current number of agents named exactly `AgentOne` before starting the test.
- Tags: negative, edge
- Steps:
  1. Open the application entry URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter `AgentOne` in the agent name field.
  4. Enter `https://example.com/agent-one` in the URL field.
  5. Submit the form.
  6. Dismiss the window alert.
  7. Navigate to the location where existing multi agents can be viewed.
  8. Check the number of agents named exactly `AgentOne`.
- Expected Result:
  - A window alert is displayed with the exact message: `Agent with given name already exist, use different name.`
  - The duplicate agent is not created.
  - The number of agents named exactly `AgentOne` remains the same as it was before the test.

### Test Case 3 — Existing agent name with a different URL is blocked

- Preconditions:
  - The application is available to open from its normal entry URL.
  - The tester has access to create multi agents.
  - An agent with the exact name `AgentOne` already exists.
  - Record the current number of agents named exactly `AgentOne` before starting the test.
- Tags: negative, edge
- Steps:
  1. Open the application entry URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter `AgentOne` in the agent name field.
  4. Enter a URL that is different from the existing `AgentOne` URL.
  5. Submit the form.
  6. Dismiss the window alert.
  7. Navigate to the location where existing multi agents can be viewed.
  8. Check the number of agents named exactly `AgentOne`.
- Expected Result:
  - Because an agent with the provided name already exists, a window alert is displayed with the exact message: `Agent with given name already exist, use different name.`
  - The duplicate agent is not created.
  - The number of agents named exactly `AgentOne` remains the same as it was before the test.

### Test Case 4 — Alert message is exact and appears as a window alert

- Preconditions:
  - The application is available to open from its normal entry URL.
  - The tester has access to create multi agents.
  - An agent with the exact name `AgentOne` already exists.
- Tags: edge
- Steps:
  1. Open the application entry URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter `AgentOne` in the agent name field.
  4. Enter a URL value in the URL field.
  5. Submit the form.
  6. Inspect the alert shown by the browser/application.
- Expected Result:
  - A window alert is displayed.
  - The alert message is exactly: `Agent with given name already exist, use different name.`
  - The message text matches the Acceptance Criteria capitalization, punctuation, and spelling.
  - The duplicate agent is not created.

### Test Case 5 — Duplicate submission with existing name does not create an agent

- Preconditions:
  - The application is available to open from its normal entry URL.
  - The tester has access to create multi agents.
  - An agent with the exact name `AgentOne` already exists.
  - Record the current number of agents named exactly `AgentOne` before starting the test.
- Tags: adversarial, edge
- Steps:
  1. Open the application entry URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter `AgentOne` in the agent name field.
  4. Enter a URL value in the URL field.
  5. Submit the form twice in rapid succession, if the UI allows repeated submission.
  6. Dismiss any window alert displayed.
  7. Navigate to the location where existing multi agents can be viewed.
  8. Check the number of agents named exactly `AgentOne`.
- Expected Result:
  - A window alert is displayed with the exact message: `Agent with given name already exist, use different name.`
  - No duplicate agent is created from either submission attempt.
  - The number of agents named exactly `AgentOne` remains the same as it was before the test.

### Test Case 6 — Browser refresh after duplicate-name alert does not create the duplicate

- Preconditions:
  - The application is available to open from its normal entry URL.
  - The tester has access to create multi agents.
  - An agent with the exact name `AgentOne` already exists.
  - Record the current number of agents named exactly `AgentOne` before starting the test.
- Tags: adversarial, edge
- Steps:
  1. Open the application entry URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter `AgentOne` in the agent name field.
  4. Enter a URL value in the URL field.
  5. Submit the form.
  6. Dismiss the window alert.
  7. Refresh the browser page.
  8. Navigate to the location where existing multi agents can be viewed.
  9. Check the number of agents named exactly `AgentOne`.
- Expected Result:
  - A window alert is displayed with the exact message: `Agent with given name already exist, use different name.`
  - The duplicate agent is not created after the original submission.
  - The duplicate agent is not created as a side effect of refreshing the page.
  - The number of agents named exactly `AgentOne` remains the same as it was before the test.

### Test Case 7 — Two tabs submit the same existing agent name and no duplicate is created

- Preconditions:
  - The application is available to open from its normal entry URL.
  - The tester has access to create multi agents.
  - An agent with the exact name `AgentOne` already exists.
  - Record the current number of agents named exactly `AgentOne` before starting the test.
- Tags: adversarial, edge
- Steps:
  1. Open the application entry URL in Tab A.
  2. Open the application entry URL in Tab B.
  3. Navigate both tabs to the "Create Multi Agent Form".
  4. In Tab A, enter `AgentOne` in the agent name field and enter a URL value in the URL field.
  5. In Tab B, enter `AgentOne` in the agent name field and enter a URL value in the URL field.
  6. Submit the form in Tab A.
  7. Dismiss the window alert in Tab A.
  8. Submit the form in Tab B.
  9. Dismiss the window alert in Tab B.
  10. Navigate to the location where existing multi agents can be viewed.
  11. Check the number of agents named exactly `AgentOne`.
- Expected Result:
  - Tab A displays a window alert with the exact message: `Agent with given name already exist, use different name.`
  - Tab B displays a window alert with the exact message: `Agent with given name already exist, use different name.`
  - No duplicate agent is created from either tab.
  - The number of agents named exactly `AgentOne` remains the same as it was before the test.

### Test Case 8 — Duplicate existing name containing special characters is blocked

- Preconditions:
  - The application is available to open from its normal entry URL.
  - The tester has access to create multi agents.
  - An agent with the exact name `Agent_ñ-測試 <1>` already exists.
  - Record the current number of agents named exactly `Agent_ñ-測試 <1>` before starting the test.
- Tags: edge, adversarial
- Steps:
  1. Open the application entry URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter `Agent_ñ-測試 <1>` in the agent name field.
  4. Enter a URL value in the URL field.
  5. Submit the form.
  6. Dismiss the window alert.
  7. Navigate to the location where existing multi agents can be viewed.
  8. Check the number of agents named exactly `Agent_ñ-測試 <1>`.
- Expected Result:
  - Because an agent with the provided name already exists, a window alert is displayed with the exact message: `Agent with given name already exist, use different name.`
  - The duplicate agent is not created.
  - The number of agents named exactly `Agent_ñ-測試 <1>` remains the same as it was before the test.

### Test Case 9 — Duplicate existing name containing script-like text is blocked without creating a duplicate

- Preconditions:
  - The application is available to open from its normal entry URL.
  - The tester has access to create multi agents.
  - An agent with the exact name `<script>alert('x')</script>` already exists.
  - Record the current number of agents named exactly `<script>alert('x')</script>` before starting the test.
- Tags: adversarial, edge
- Steps:
  1. Open the application entry URL.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter `<script>alert('x')</script>` in the agent name field.
  4. Enter a URL value in the URL field.
  5. Submit the form.
  6. Dismiss the duplicate-name window alert.
  7. Navigate to the location where existing multi agents can be viewed.
  8. Check the number of agents named exactly `<script>alert('x')</script>`.
- Expected Result:
  - Because an agent with the provided name already exists, a window alert is displayed with the exact message: `Agent with given name already exist, use different name.`
  - The duplicate agent is not created.
  - The number of agents named exactly `<script>alert('x')</script>` remains the same as it was before the test.

## Acceptance Criteria Coverage Summary

| Acceptance Criteria | Coverage | Test Cases | Notes |
| --- | --- | --- | --- |
| If an agent with the provided name already exists, show a window alert with the message `Agent with given name already exist, use different name.` | Covered | 1, 2, 3, 4, 5, 6, 7, 8, 9 | Expected result uses the issue's exact message. |
| Prevent creation of the duplicate agent when the provided name already exists | Covered | 1, 2, 3, 5, 6, 7, 8, 9 | Covered using count/list verification after attempted submission. |

## Clarifications Already Present on the GitHub Issue

The following clarification questions were already asked in existing issue comments, so no duplicate clarification comment was posted:

1. Should uniqueness be based on agent name only, or the name + URL combination?
2. If the URL already exists for another agent but the name is different, should creation be allowed or blocked?
3. Should the duplicate-name check be case-sensitive?
4. Should leading/trailing whitespace be ignored when checking duplicates?
5. Besides showing the alert, should the form stay on the same screen and prevent any partial save/submission?

## Acceptance Criteria Skipped Pending Clarification

No explicit Acceptance Criteria were skipped. However, test cases were not added for URL-only duplicates, case-variant names, or leading/trailing whitespace variants because the existing comments show those rules are still awaiting clarification.

## Live UI Notes

No target URL/environment was provided. Browser exploration was not performed, and no live UI discrepancies were observed.
