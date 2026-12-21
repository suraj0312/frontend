
## Test Cases

### Test Case 1 — Covers Acceptance Criteria — happy path: create local agent with English letters only

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: happy-path
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `MyAgent` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `MyAgent` because English letters are allowed.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed for the name, and the agent creation is not blocked by the special-character validation.

### Test Case 2 — Covers Acceptance Criteria — happy path: create local agent with digits

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent123` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `Agent123` because digits are allowed.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed for the name, and the agent creation is not blocked by the special-character validation.

### Test Case 3 — Covers Acceptance Criteria — happy path: create local agent with spaces

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My Agent` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `My Agent` because spaces are allowed.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed for the name, and the agent creation is not blocked by the special-character validation.

### Test Case 4 — Covers Acceptance Criteria — happy path: create local agent with underscore

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my_agent` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `my_agent` because underscore is allowed.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed for the name, and the agent creation is not blocked by the special-character validation.

### Test Case 5 — Covers Acceptance Criteria — negative: reject local agent name containing at-sign and exclamation mark

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My@Agent!` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `My@Agent!`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 6 — Covers Acceptance Criteria — negative: reject local agent name containing hyphen

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my-agent` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `my-agent`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 7 — Covers Acceptance Criteria — negative: reject local agent name containing period

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `agent.v2` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `agent.v2`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 8 — Covers Acceptance Criteria — negative: reject local agent name containing accented non-English letter

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agént` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agént`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 9 — Covers Acceptance Criteria — negative: reject local agent name containing Japanese characters

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `エージェント` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `エージェント`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 10 — Covers Acceptance Criteria — adversarial: reject local agent name containing script-like special characters

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: adversarial, negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `<script>alert(1)</script>` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `<script>alert(1)</script>`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 11 — Covers Acceptance Criteria — adversarial: reject local agent name containing SQL-like special characters

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: adversarial, negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent'; DROP TABLE agents;--` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent'; DROP TABLE agents;--`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 12 — Covers Acceptance Criteria — negative: reject local agent name containing emoji

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent😀` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent😀`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 13 — Covers Acceptance Criteria — adversarial: prevent duplicate invalid submissions from creating an agent

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: adversarial, negative
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My@Agent!` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent multiple times in rapid succession.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `My@Agent!`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented for the invalid name.

### Test Case 14 — Covers Acceptance Criteria — negative: reject tilde and backtick (characters outside the original symbol list)

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge, data-driven
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent~` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
  6. Dismiss the alert, replace the name with ``Agent` `` (the word Agent followed by a backtick) and attempt to create the local agent again.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent~`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.
  - The same alert is displayed for ``Agent` `` because only English letters, digits, spaces and underscore are allowed, and the agent creation is prevented.

### Test Case 15 — Covers Acceptance Criteria — negative: reject special character at the start, middle or end of the name

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge, data-driven
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `@Agent` (special character at the start) in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
  6. Dismiss the alert, replace the name with `Ag#ent` (special character in the middle) and attempt to create the local agent again.
  7. Dismiss the alert, replace the name with `Agent$` (special character at the end) and attempt to create the local agent again.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `@Agent`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.
  - The same alert is displayed for `Ag#ent`, and the agent creation is prevented.
  - The same alert is displayed for `Agent$`, and the agent creation is prevented.

### Test Case 16 — Covers Acceptance Criteria — negative: reject ASCII characters adjacent to the allowed letter, digit and underscore ranges

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge, data-driven
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Agent:` (colon, right after digit `9` in ASCII) in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
  6. Dismiss the alert, replace the name with `Agent/` (slash, right before digit `0`) and attempt to create the local agent again.
  7. Dismiss the alert, replace the name with `Agent[` (right after `Z`) and attempt to create the local agent again.
  8. Dismiss the alert, replace the name with `Agent{` (right after `z`) and attempt to create the local agent again.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Agent:`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.
  - The same alert is displayed for `Agent/`, and the agent creation is prevented.
  - The same alert is displayed for `Agent[`, and the agent creation is prevented.
  - The same alert is displayed for `Agent{`, and the agent creation is prevented.

### Test Case 17 — Covers Acceptance Criteria — negative: reject quotes and backslash in the name

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, adversarial, data-driven
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `"MyAgent"` (double quotes) in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
  6. Dismiss the alert, replace the name with `My'Agent` (single quote) and attempt to create the local agent again.
  7. Dismiss the alert, replace the name with `My\Agent` (backslash) and attempt to create the local agent again.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `"MyAgent"`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.
  - The same alert is displayed for `My'Agent`, and the agent creation is prevented.
  - The same alert is displayed for `My\Agent`, and the agent creation is prevented.

### Test Case 18 — Covers Acceptance Criteria — negative: reject other non-English scripts and full-width characters

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge, data-driven
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `Агент` (Cyrillic) in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
  6. Dismiss the alert, replace the name with `وكيل` (Arabic, right-to-left) and attempt to create the local agent again.
  7. Dismiss the alert, replace the name with `Agent１２３` (full-width digits) and attempt to create the local agent again.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `Агент`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.
  - The same alert is displayed for `وكيل`, and the agent creation is prevented.
  - The same alert is displayed for `Agent１２３` because only English letters and ASCII digits are allowed, and the agent creation is prevented.

### Test Case 19 — Covers Acceptance Criteria — happy path: create local agent with all allowed character types combined

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: happy-path, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My_Agent 123` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts `My_Agent 123` because uppercase letters, lowercase letters, underscore, spaces and digits are all allowed.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed for the name, and the agent creation is not blocked by the special-character validation.

### Test Case 20 — Covers Acceptance Criteria — negative: underscore does not mask a hyphen in the same name

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, edge, cross-ac
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `my_agent-1` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `my_agent-1`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented because the hyphen is not allowed even though the underscore is.

### Test Case 21 — Covers Acceptance Criteria — edge: leading and trailing spaces are not treated as special characters

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `  My Agent  ` (two leading and two trailing spaces) in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `  My Agent  `.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed, because spaces are allowed characters.

### Test Case 22 — Covers Acceptance Criteria — edge: very long names are validated by character, not by length

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: edge, data-driven
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter a 100-character name made only of allowed characters (for example `A` repeated 100 times) in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
  6. Open the "Create Local Agent" form again, enter a 100-character name made of `A` repeated 99 times followed by `!` and attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field accepts the 100-character name.
  - All other required fields contain valid values.
  - No alert stating "Local agent name cannot have special characters in name" is displayed for the name made only of allowed characters.
  - An alert is displayed stating "Local agent name cannot have special characters in name" for the name ending with `!`, and the agent creation is prevented.

### Test Case 23 — Covers Acceptance Criteria — negative: pasted name containing special characters is rejected

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
  - The text `My@Agent!` is available on the clipboard.
- Tags: negative, edge
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Paste the clipboard content into the local agent name input field instead of typing it.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `My@Agent!`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.

### Test Case 24 — Covers Acceptance Criteria — negative: rejected name does not create an agent in the agent list

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
  - No local agent named `My@Agent!` exists.
- Tags: negative, cross-ac
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My@Agent!` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent and dismiss the alert.
  6. Refresh the page and navigate to the page that lists the existing local agents.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `My@Agent!`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.
  - The list of local agents is displayed and does not contain an agent named `My@Agent!`.

### Test Case 25 — Covers Acceptance Criteria — negative: user can correct the name after the alert and then create the agent

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: negative, happy-path, cross-ac
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `My@Agent!` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent and dismiss the alert.
  6. Replace the name with `My Agent` and attempt to create the local agent again.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `My@Agent!`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", the agent creation is prevented, and the form remains usable with the entered values.
  - No special-character alert is displayed for `My Agent`, and the agent creation is not blocked by the special-character validation.

### Test Case 26 — Covers Acceptance Criteria — adversarial: reject path-like, URL-like and percent-encoded names

- Preconditions:
  - The application is available from a stable start page.
  - The user is authenticated, if authentication is required to access the Create Local Agent form.
  - Any required fields other than the local agent name can be populated with otherwise valid values.
- Tags: adversarial, negative, data-driven
- Steps:
  1. Open the application from the stable start page.
  2. Navigate to the "Create Local Agent" form.
  3. Enter `../etc/passwd` in the local agent name input field.
  4. Populate all other required fields with valid values, if any.
  5. Attempt to create the local agent.
  6. Dismiss the alert, replace the name with `http://example.com` and attempt to create the local agent again.
  7. Dismiss the alert, replace the name with `My%20Agent` and attempt to create the local agent again.
- Expected Result:
  - The application start page is available.
  - The "Create Local Agent" form is displayed.
  - The local agent name field contains `../etc/passwd`.
  - All other required fields contain valid values.
  - An alert is displayed stating "Local agent name cannot have special characters in name", and the agent creation is prevented.
  - The same alert is displayed for `http://example.com`, and the agent creation is prevented.
  - The same alert is displayed for `My%20Agent`, and the agent creation is prevented.
