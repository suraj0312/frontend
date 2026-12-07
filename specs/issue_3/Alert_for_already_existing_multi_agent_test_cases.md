# Test Cases

Source: GitHub issue `suraj0312/frontend#3` — "Alert for already existing multi agent"

**Acceptance Criteria (expected behavior):**
> In the "Create Multi Agent Form" functionality, users are currently able to provide the same name and URL for multiple agents. This leads to ambiguity and potential data integrity issues.
>
> Expected behavior: If an agent with the provided name already exists, the system should display a window alert with the message: "Agent with given name already exist, use different name." and prevent the creation of the duplicate agent.

---

## Test Cases

### Test Case 1 — Creating an agent with a unique name succeeds (happy path)

- Preconditions:
  - User is authenticated and navigated to the "Create Multi Agent Form".
  - No agent with the intended name exists in the system.
- Tags: happy-path
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Enter a unique agent name, e.g. "ResearchBot", in the name field.
  3. Enter a valid URL, e.g. "https://research.example.com", in the URL field.
  4. Click the "Create"/submit button.
- Expected Result:
  - The agent is created successfully.
  - No alert is displayed.
  - The new agent appears in the agent list with name "ResearchBot".
  - Covers Acceptance Criteria — expected behavior (success path).

### Test Case 2 — Creating an agent whose name already exists shows the alert and prevents creation (core negative)

- Preconditions:
  - An agent named "ExistingBot" already exists.
  - User is on the "Create Multi Agent Form".
- Tags: negative
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Enter name "ExistingBot" (matching an existing agent) and a different URL "https://other.example.com".
  3. Click the "Create"/submit button.
- Expected Result:
  - A window alert is displayed with the exact message: "Agent with given name already exist, use different name."
  - The duplicate agent is NOT created (no new agent named "ExistingBot" is added).
  - The user is prevented from completing the creation.
  - Covers Acceptance Criteria — expected behavior.

### Test Case 3 — Alert displays the exact specified message text

- Preconditions:
  - An agent named "ExactMsg" exists.
  - User is on the form.
- Tags: negative, edge
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Enter name "ExactMsg" and URL "https://exact.example.com".
  3. Submit.
- Expected Result:
  - The alert text reads exactly: "Agent with given name already exist, use different name."
  - No extra characters, correct capitalization, comma placement, and period at the end.
  - Covers Acceptance Criteria — expected behavior (alert message).

### Test Case 4 — Duplicate-name rejection is a window/modal alert

- Preconditions:
  - An agent named "ModalBot" exists.
- Tags: edge
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Enter name "ModalBot" and URL "https://modal.example.com".
  3. Submit.
- Expected Result:
  - A window/modal-style alert (blocking overlay) appears — not merely inline placeholder text — with the specified message.
  - Covers Acceptance Criteria — "display a window alert".

### Test Case 5 — Form is prevented from submitting/partial-saving on duplicate name

- Preconditions:
  - An agent named "NoSaveBot" exists.
- Tags: negative
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Enter name "NoSaveBot" and URL "https://nosave.example.com".
  3. Attempt to submit.
- Expected Result:
  - Submission is blocked; no partial save occurs.
  - No agent named "NoSaveBot" is persisted.
  - Covers Acceptance Criteria — "prevent the creation of the duplicate agent".

### Test Case 6 — Sequential creation: second agent with a reused name is rejected (data-driven)

- Preconditions:
  - User is on the form; no agents exist yet.
- Tags: data-driven
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Create agent "SeqBot" with URL "https://seq1.example.com". Confirm it is saved.
  3. Create a second agent "SeqBot" again (same name) with URL "https://seq2.example.com".
- Expected Result:
  - The first agent is created successfully.
  - The second agent with the same name is rejected with the specified alert and not created.
  - Covers Acceptance Criteria — expected behavior.

### Test Case 7 — Empty/blank name is rejected (edge)

- Preconditions:
  - User is on the form; no agents exist.
- Tags: negative, edge
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Leave the name field blank.
  3. Enter a URL "https://blank.example.com".
  4. Submit.
- Expected Result:
  - The agent is not created.
  - An appropriate validation error is shown (name is required).
  - Note: AC focuses on duplicate-name handling; empty-name handling is inferred as required-field validation.

### Test Case 8 — Duplicate name comparison case sensitivity (edge / ambiguous)

- Preconditions:
  - An agent named "AgentOne" exists.
- Tags: edge, adversarial
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Enter name "agentone" (same letters, different case) and URL "https://case.example.com".
  3. Submit.
- Expected Result:
  - [ASSUMPTION — AC is silent on case sensitivity:] If the duplicate check is case-insensitive, the alert "Agent with given name already exist, use different name." is shown and creation is prevented. If case-sensitive, the agent is created successfully.
  - Covers Acceptance Criteria — expected behavior (interpretation-dependent).

### Test Case 9 — Duplicate name comparison ignores leading/trailing whitespace (edge / ambiguous)

- Preconditions:
  - An agent named "CleanName" exists.
- Tags: edge, adversarial
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Enter name " CleanName " (leading and trailing spaces) and URL "https://ws.example.com".
  3. Submit.
- Expected Result:
  - [ASSUMPTION — AC is silent on whitespace handling:] If whitespace is trimmed before comparison, the alert is shown and creation is prevented. If not trimmed, the agent is created.
  - Covers Acceptance Criteria — expected behavior (interpretation-dependent).

### Test Case 10 — Same URL with a different name: allowed or blocked? (ambiguous)

- Preconditions:
  - An agent named "First" with URL "https://shared-url.com" exists.
- Tags: edge, adversarial
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Enter name "Second" (different) and URL "https://shared-url.com" (same as existing).
  3. Submit.
- Expected Result:
  - [AMBIGUOUS — AC only mentions blocking on an existing NAME, not URL:] Per the literal AC, since the name is unique, the agent should be CREATED (allowed). However, the comments raise whether a duplicate URL (different name) should also be blocked. Expected result depends on the chosen rule.
  - Covers Acceptance Criteria — expected behavior (interpretation-dependent).

### Test Case 11 — Malicious/special-character name is handled safely (adversarial)

- Preconditions:
  - User is on the form.
- Tags: adversarial, edge
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Enter name "<script>alert('xss')</script>" and URL "https://xss.example.com".
  3. Submit.
- Expected Result:
  - No script executes; the input is sanitized.
  - The agent is not created (invalid name).
  - Covers Acceptance Criteria — data integrity (adversarial).

### Test Case 12 — Whitespace-only name is rejected (edge)

- Preconditions:
  - User is on the form; no agents exist.
- Tags: negative, edge
- Steps:
  1. Navigate to the "Create Multi Agent Form".
  2. Enter only spaces in the name field (e.g. "   ").
  3. Enter a URL "https://spaces.example.com".
  4. Submit.
- Expected Result:
  - The agent is not created.
  - An appropriate validation error is shown (name is required/non-empty).
