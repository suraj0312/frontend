# Test Cases — Alert for Already Existing Multi Agent

## Source

- **Repository:** `suraj0312/frontend`
- **GitHub issue:** #3 — Alert for already existing multi agent
- **Issue URL:** https://github.com/suraj0312/frontend/issues/3
- **Source type:** GitHub issue body and comments
- **Target URL/environment:** Not provided; test cases are written from the issue Acceptance Criteria/expected behavior only.

## Acceptance Criteria / Expected Behavior Under Test

> If an agent with the provided name already exists, the system should display a window alert with the message: `Agent with given name already exist, use different name.` and prevent the creation of the duplicate agent.

## Comments / Open Clarifications Considered

The issue already contains unanswered clarification questions about:

1. Whether uniqueness is based on agent name only or name + URL.
2. Whether duplicate URL with a different name is allowed.
3. Whether duplicate-name comparison is case-sensitive.
4. Whether leading/trailing whitespace should be ignored.
5. Whether the form should stay on the same screen and prevent any partial save after the alert.

Because those questions are already posted and unanswered, the cases below cover only the clearly stated expected behavior: an exactly matching existing agent name must show the exact alert and must not create another agent.

## Assumptions for Execution

These are execution setup assumptions only, not expected behavior beyond the issue:

- `<APP_URL>` is replaced with the environment URL under test.
- The tester has a user account with permission to open and submit the "Create Multi Agent Form".
- The application provides a way to view existing multi agents after submission so the tester can verify whether a duplicate was created.
- Unless specified otherwise, use exact same spelling and casing for duplicate-name checks to avoid the unresolved case-sensitivity question.

---

## TC-MA-001 — Existing agent name shows exact duplicate alert and blocks creation

- **Covers Acceptance Criteria:** If an agent with the provided name already exists, show exact window alert and prevent duplicate creation.
- **Type/Tag:** `happy-path`
- **Priority:** High

### Preconditions

- The user has access to `<APP_URL>`.
- The user can create multi agents.
- A multi agent named `AgentOne` already exists.
- Record the current count of agents named `AgentOne` as `1`.

### Steps

1. Open `<APP_URL>`.
2. Log in with a user account that can create multi agents.
3. Navigate to the "Create Multi Agent Form".
4. Enter `AgentOne` in the agent name field.
5. Enter a valid URL in the agent URL field.
6. Submit the form.
7. Observe the browser/window alert.
8. Dismiss the alert.
9. Navigate to or refresh the multi-agent list.
10. Search or filter for `AgentOne`, if the UI supports search/filtering.

### Expected Result

- A window alert is displayed with exactly this message: `Agent with given name already exist, use different name.`
- The duplicate agent is not created.
- Only the original `AgentOne` record exists.

---

## TC-MA-002 — Same existing name and same URL shows exact duplicate alert and blocks creation

- **Covers Acceptance Criteria:** Reported duplicate scenario where users provide the same name and URL for multiple agents.
- **Type/Tag:** `happy-path`
- **Priority:** High

### Preconditions

- The user has access to `<APP_URL>`.
- The user can create multi agents.
- A multi agent named `AgentOne` already exists with URL `https://example.com/agent-one`.
- Record the current count of agents named `AgentOne` as `1`.

### Steps

1. Open `<APP_URL>`.
2. Log in with a user account that can create multi agents.
3. Navigate to the "Create Multi Agent Form".
4. Enter `AgentOne` in the agent name field.
5. Enter `https://example.com/agent-one` in the agent URL field.
6. Submit the form.
7. Observe the browser/window alert.
8. Dismiss the alert.
9. Navigate to or refresh the multi-agent list.
10. Search or filter for `AgentOne`, if the UI supports search/filtering.

### Expected Result

- A window alert is displayed with exactly this message: `Agent with given name already exist, use different name.`
- The duplicate agent is not created.
- Only the original `AgentOne` record exists.

---

## TC-MA-003 — Duplicate name with a different URL is not created when exact existing name is submitted

- **Covers Acceptance Criteria:** Existing agent name prevents duplicate creation.
- **Type/Tag:** `edge`
- **Priority:** High

### Preconditions

- The user has access to `<APP_URL>`.
- The user can create multi agents.
- A multi agent named `AgentOne` already exists with URL `https://example.com/agent-one`.
- Record the current count of agents named `AgentOne` as `1`.

### Steps

1. Open `<APP_URL>`.
2. Log in with a user account that can create multi agents.
3. Navigate to the "Create Multi Agent Form".
4. Enter `AgentOne` in the agent name field.
5. Enter `https://example.com/another-agent-url` in the agent URL field.
6. Submit the form.
7. Observe the browser/window alert.
8. Dismiss the alert.
9. Navigate to or refresh the multi-agent list.
10. Search or filter for `AgentOne`, if the UI supports search/filtering.

### Expected Result

- A window alert is displayed with exactly this message: `Agent with given name already exist, use different name.`
- The duplicate agent is not created.
- Only the original `AgentOne` record exists.

### Note

- This case follows the issue's stated expected behavior: "If an agent with the provided name already exists...".
- Broader uniqueness rules are still pending clarification in the issue comments.

---

## TC-MA-004 — Repeated duplicate-name submissions continue to show the exact alert and do not create duplicates

- **Covers Acceptance Criteria:** Duplicate creation is consistently prevented when the same existing name is submitted.
- **Type/Tag:** `edge`
- **Priority:** High

### Preconditions

- The user has access to `<APP_URL>`.
- The user can create multi agents.
- A multi agent named `AgentOne` already exists.
- Record the current count of agents named `AgentOne` as `1`.

### Steps

1. Open `<APP_URL>`.
2. Log in with a user account that can create multi agents.
3. Navigate to the "Create Multi Agent Form".
4. Enter `AgentOne` in the agent name field.
5. Enter a valid URL in the agent URL field.
6. Submit the form.
7. Verify the duplicate-name alert text.
8. Dismiss the alert.
9. Submit the same duplicate-name form again without changing the name.
10. Verify the duplicate-name alert text again.
11. Dismiss the alert.
12. Navigate to or refresh the multi-agent list.
13. Search or filter for `AgentOne`, if the UI supports search/filtering.

### Expected Result

- Each duplicate submission displays a window alert with exactly this message: `Agent with given name already exist, use different name.`
- No duplicate `AgentOne` record is created after either attempt.
- Only the original `AgentOne` record exists.

---

## TC-MA-005 — Dismissing the duplicate alert does not save a duplicate record

- **Covers Acceptance Criteria:** Prevent duplicate creation after duplicate-name alert.
- **Type/Tag:** `negative`
- **Priority:** High

### Preconditions

- The user has access to `<APP_URL>`.
- The user can create multi agents.
- A multi agent named `AgentOne` already exists.
- Record the total multi-agent count as `N`.
- Record the count of agents named `AgentOne` as `1`.

### Steps

1. Open `<APP_URL>`.
2. Log in with a user account that can create multi agents.
3. Navigate to the "Create Multi Agent Form".
4. Enter `AgentOne` in the agent name field.
5. Enter a valid URL in the agent URL field.
6. Submit the form.
7. Confirm the duplicate-name alert is displayed.
8. Dismiss the alert.
9. Navigate to or refresh the multi-agent list.
10. Compare the total multi-agent count against the precondition count `N`.
11. Search or filter for `AgentOne`, if the UI supports search/filtering.

### Expected Result

- The alert text is exactly: `Agent with given name already exist, use different name.`
- The total multi-agent count remains `N`.
- Only the original `AgentOne` record exists.
- No duplicate agent is saved after the alert is dismissed.

---

## TC-MA-006 — Exact duplicate name containing special characters is blocked without creating another record

- **Covers Acceptance Criteria:** Duplicate-name rule applies to an existing name value, including special-character names.
- **Type/Tag:** `adversarial`
- **Priority:** Medium

### Preconditions

- The user has access to `<APP_URL>`.
- The user can create multi agents.
- A multi agent named `Agent_Test-123` already exists.
- Record the current count of agents named `Agent_Test-123` as `1`.

### Steps

1. Open `<APP_URL>`.
2. Log in with a user account that can create multi agents.
3. Navigate to the "Create Multi Agent Form".
4. Enter `Agent_Test-123` in the agent name field.
5. Enter a valid URL in the agent URL field.
6. Submit the form.
7. Observe the browser/window alert.
8. Dismiss the alert.
9. Navigate to or refresh the multi-agent list.
10. Search or filter for `Agent_Test-123`, if the UI supports search/filtering.

### Expected Result

- A window alert is displayed with exactly this message: `Agent with given name already exist, use different name.`
- The duplicate agent is not created.
- Only the original `Agent_Test-123` record exists.

---

## TC-MA-007 — Script-like duplicate name is blocked and not created again

- **Covers Acceptance Criteria:** Duplicate-name rule applies to an existing name value, including adversarial-looking text.
- **Type/Tag:** `adversarial`
- **Priority:** Medium

### Preconditions

- The user has access to `<APP_URL>`.
- The user can create multi agents.
- A multi agent named `<script>alert(1)</script>` already exists.
- Record the current count of agents named `<script>alert(1)</script>` as `1`.

### Steps

1. Open `<APP_URL>`.
2. Log in with a user account that can create multi agents.
3. Navigate to the "Create Multi Agent Form".
4. Enter `<script>alert(1)</script>` in the agent name field.
5. Enter a valid URL in the agent URL field.
6. Submit the form.
7. Observe the browser/window alert.
8. Dismiss the alert.
9. Navigate to or refresh the multi-agent list.
10. Search or filter for `<script>alert(1)</script>`, if the UI supports search/filtering.

### Expected Result

- A window alert is displayed with exactly this message: `Agent with given name already exist, use different name.`
- The duplicate agent is not created.
- Only the original `<script>alert(1)</script>` record exists.

---

## TC-MA-008 — Rapid repeated submit on a duplicate name does not create any duplicate record

- **Covers Acceptance Criteria:** Duplicate creation remains prevented under rapid repeated submissions.
- **Type/Tag:** `edge`
- **Priority:** High

### Preconditions

- The user has access to `<APP_URL>`.
- The user can create multi agents.
- A multi agent named `AgentOne` already exists.
- Record the current count of agents named `AgentOne` as `1`.

### Steps

1. Open `<APP_URL>`.
2. Log in with a user account that can create multi agents.
3. Navigate to the "Create Multi Agent Form".
4. Enter `AgentOne` in the agent name field.
5. Enter a valid URL in the agent URL field.
6. Click the form submit action repeatedly/rapidly.
7. Observe any browser/window alert displayed.
8. Dismiss all displayed alerts, if more than one appears.
9. Navigate to or refresh the multi-agent list.
10. Search or filter for `AgentOne`, if the UI supports search/filtering.

### Expected Result

- A window alert is displayed with exactly this message: `Agent with given name already exist, use different name.`
- No duplicate `AgentOne` record is created.
- Only the original `AgentOne` record exists.

---

## TC-MA-009 — Duplicate name submitted from a second tab is blocked after the name already exists

- **Covers Acceptance Criteria:** If the agent name already exists at submit time, duplicate creation is blocked.
- **Type/Tag:** `edge`
- **Priority:** High

### Preconditions

- The user has access to `<APP_URL>`.
- The user can create multi agents.
- The user is logged in in two browser tabs.
- No multi agent named `ConcurrentAgent` exists at the start of the test.

### Steps

1. In Tab A, open `<APP_URL>`.
2. Navigate to the "Create Multi Agent Form".
3. Enter `ConcurrentAgent` in the agent name field.
4. Enter a valid URL in the agent URL field.
5. Submit the form in Tab A so that `ConcurrentAgent` exists.
6. In Tab B, open `<APP_URL>`.
7. Navigate to the "Create Multi Agent Form".
8. Enter `ConcurrentAgent` in the agent name field.
9. Enter a valid URL in the agent URL field.
10. Submit the form in Tab B.
11. Observe the browser/window alert in Tab B.
12. Dismiss the alert.
13. Navigate to or refresh the multi-agent list.
14. Search or filter for `ConcurrentAgent`, if the UI supports search/filtering.

### Expected Result

- Tab B displays a window alert with exactly this message: `Agent with given name already exist, use different name.`
- No duplicate `ConcurrentAgent` record is created from Tab B.
- Only one `ConcurrentAgent` record exists.

---

## TC-MA-010 — Duplicate name after page refresh is still blocked

- **Covers Acceptance Criteria:** Existing-name validation is based on persisted existing agents, not only current form state.
- **Type/Tag:** `edge`
- **Priority:** Medium

### Preconditions

- The user has access to `<APP_URL>`.
- The user can create multi agents.
- A multi agent named `AgentOne` already exists.
- Record the current count of agents named `AgentOne` as `1`.

### Steps

1. Open `<APP_URL>`.
2. Log in with a user account that can create multi agents.
3. Navigate to the "Create Multi Agent Form".
4. Refresh the page.
5. Enter `AgentOne` in the agent name field.
6. Enter a valid URL in the agent URL field.
7. Submit the form.
8. Observe the browser/window alert.
9. Dismiss the alert.
10. Navigate to or refresh the multi-agent list.
11. Search or filter for `AgentOne`, if the UI supports search/filtering.

### Expected Result

- A window alert is displayed with exactly this message: `Agent with given name already exist, use different name.`
- The duplicate agent is not created.
- Only the original `AgentOne` record exists.

---

## Skipped Pending Clarification

The following scenarios are intentionally not covered with executable expected results because the issue comments already contain unanswered clarification questions:

1. **Same URL with a different name** — unclear whether URL uniqueness matters.
2. **Case-only name differences** such as `AgentOne` vs `agentone` — case-sensitivity is not defined.
3. **Leading/trailing whitespace** such as `AgentOne` vs ` AgentOne ` — trimming behavior is not defined.
4. **Form state after alert dismissal** — the issue defines the alert and blocked creation, but not whether entered values remain or whether the user stays on the same screen.
5. **Network/server failure while checking duplicates** — no expected error behavior is defined.
6. **Permissions/logged-out access** — the issue does not define role or authentication behavior for this story.

## Acceptance Criteria Coverage Summary

| Acceptance Criteria / Expected Behavior | Coverage | Test Cases | Notes |
|---|---|---|---|
| If an agent with the provided name already exists, display a window alert with exact message `Agent with given name already exist, use different name.` | Covered | TC-MA-001 through TC-MA-010 | Uses exact duplicate name values to avoid unresolved case/whitespace ambiguity. |
| Prevent creation of the duplicate agent | Covered | TC-MA-001 through TC-MA-010 | Verified by checking that only the original named record exists after submission. |
| Same name and URL duplicate scenario from issue description | Covered | TC-MA-002 | Directly covers the reported ambiguity/data-integrity issue. |
| URL-only uniqueness, case-sensitivity, whitespace trimming, post-alert form behavior | Not covered | N/A | Skipped pending clarification; questions already exist on the GitHub issue. |

## Live UI Notes

No target URL/environment was provided, so no live UI exploration was performed. Steps use the labels from the issue body: "Create Multi Agent Form", agent name, agent URL, and submit action.
