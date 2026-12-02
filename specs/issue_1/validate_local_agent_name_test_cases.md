# Test Cases — Issue #1: Validate Local Agent Name for Special Characters

Source: https://github.com/suraj0312/frontend/issues/1 (issue body "Expected behavior" plus owner answers in comments).

Messages used below:
- Special-character message: "Local agent name cannot have special characters in name"
- Length message: "Local agent name cannot exceed 64 characters."

## Test Cases

## Create Local Agent form

### Test Case 1 — Name with special characters is rejected with alert

- Preconditions:
	- User is signed in and can open the app.
- Tags: negative, happy-path-of-validation, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. In the local agent name field, enter `My@Agent!`.
	3. Attempt to create the agent.
- Expected Result:
	- An alert is displayed with the text "Local agent name cannot have special characters in name".
	- The agent is not created.
	- After the alert, focus returns to the name field.

### Test Case 2 — Each rejected special character triggers the alert

- Preconditions:
	- User is signed in and can open the app.
- Tags: negative, data-driven, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter a name `Agent` followed by one character from the data list below (for example `Agent!`).
	3. Attempt to create the agent.
	4. Close the alert, clear the field, and repeat steps 2–3 for every character in the list.
- Data: `!` `@` `#` `$` `%` `^` `&` `*` `(` `)` `_` `+` `\` `-` `=` `[` `]` `{` `}` `;` `'` `:` `"` `|` `,` `.` `<` `>` `/` `?`
- Expected Result:
	- For every character, an alert is displayed with the text "Local agent name cannot have special characters in name".
	- No agent is created for any of them.
	- `_` and `-` are rejected like the other characters.

### Test Case 3 — Special character at start, middle and end of name

- Preconditions:
	- User is signed in and can open the app.
- Tags: negative, edge, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `#Agent`, then attempt to create the agent.
	3. Close the alert, enter `Ag#ent`, then attempt to create the agent.
	4. Close the alert, enter `Agent#`, then attempt to create the agent.
- Expected Result:
	- Each attempt shows the alert "Local agent name cannot have special characters in name".
	- No agent is created in any attempt.

### Test Case 4 — Characters outside the listed set are rejected

- Preconditions:
	- User is signed in and can open the app.
- Tags: negative, edge, data-driven, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter a name containing one of these: `Agent~`, ``Agent` ``, `Agenté`, `名前`, `Agent😀`.
	3. Attempt to create the agent.
	4. Close the alert and repeat steps 2–3 for each value.
- Expected Result:
	- Each value is rejected.
	- The agent is not created.
	- The special-character alert is displayed. (The issue answers say these characters "should be rejected"; the exact message for them was not stated, so the special-character message is assumed. Confirm if different.)

### Test Case 5 — Name with only letters and digits is accepted

- Preconditions:
	- User is signed in and can open the app.
	- No local agent named `Agent123` exists.
- Tags: happy-path, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `Agent123` in the local agent name field.
	3. Complete any other required fields on the form.
	4. Attempt to create the agent.
- Expected Result:
	- No special-character alert is displayed.
	- The agent creation is not blocked by name validation.

### Test Case 6 — Name longer than 64 characters is blocked

- Preconditions:
	- User is signed in and can open the app.
- Tags: negative, edge, local-agent-name, length
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter a name made of 65 letter characters (for example `a` repeated 65 times).
	3. Attempt to create the agent.
- Expected Result:
	- Submission is blocked.
	- The message "Local agent name cannot exceed 64 characters." is displayed.
	- The agent is not created.

### Test Case 7 — Name of exactly 64 characters is not blocked by length rule

- Preconditions:
	- User is signed in and can open the app.
- Tags: edge, boundary, local-agent-name, length
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter a name made of 64 letter characters (for example `a` repeated 64 times).
	3. Complete any other required fields on the form.
	4. Attempt to create the agent.
- Expected Result:
	- The message "Local agent name cannot exceed 64 characters." is not displayed.
	- Submission is not blocked by the length rule.

### Test Case 8 — Name with special character and more than 64 characters shows both messages

- Preconditions:
	- User is signed in and can open the app.
- Tags: negative, cross-ac, local-agent-name, length
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter a name of 65 or more characters that includes `@` (for example `a` repeated 70 times followed by `@`).
	3. Attempt to create the agent.
- Expected Result:
	- Both the message "Local agent name cannot have special characters in name" and the message "Local agent name cannot exceed 64 characters." are displayed.
	- The agent is not created.

### Test Case 9 — Length limit is counted before trimming

- Preconditions:
	- User is signed in and can open the app.
- Tags: edge, boundary, local-agent-name, length
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter one space followed by 64 letter characters (65 characters in total, before trimming).
	3. Attempt to create the agent.
- Expected Result:
	- The length is counted before trimming, so the name counts as 65 characters.
	- The message "Local agent name cannot exceed 64 characters." is displayed.
	- Submission is blocked and the agent is not created.

### Test Case 10 — Trimmed value is saved as the agent name

- Preconditions:
	- User is signed in and can open the app.
	- No local agent named `PaddedAgent` exists.
- Tags: happy-path, edge, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `  PaddedAgent  ` (two spaces before and after the name).
	3. Complete any other required fields on the form.
	4. Create the agent.
	5. Open the list of local agents and look at the new agent's name.
- Expected Result:
	- The saved agent name is `PaddedAgent` without leading or trailing spaces.

### Test Case 11 — Empty or blank name keeps the existing required-field behavior

- Preconditions:
	- User is signed in and can open the app.
- Tags: negative, edge, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Leave the name field empty, then attempt to create the agent.
	3. Enter only spaces in the name field, then attempt to create the agent.
- Expected Result:
	- The existing required-field message appears, unchanged by this issue. (Its exact text was not provided, so it is not asserted here.)
	- The agent is not created.

### Test Case 12 — Alert is shown again after correcting then re-entering an invalid name

- Preconditions:
	- User is signed in and can open the app.
- Tags: negative, repeated-action, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `My@Agent!` and attempt to create the agent.
	3. Close the alert.
	4. Attempt to create the agent again without changing the name.
- Expected Result:
	- The alert "Local agent name cannot have special characters in name" is displayed each time.
	- No agent is created.

### Test Case 13 — Corrected name is accepted after a rejection

- Preconditions:
	- User is signed in and can open the app.
	- No local agent named `MyAgent` exists.
- Tags: happy-path, cross-ac, local-agent-name
- Steps:
	1. Navigate to the "Create Local Agent" form.
	2. Enter `My@Agent!` and attempt to create the agent.
	3. Close the alert.
	4. Change the name to `MyAgent`.
	5. Complete any other required fields and attempt to create the agent.
- Expected Result:
	- The first attempt is rejected with the alert "Local agent name cannot have special characters in name".
	- The second attempt is not blocked by name validation.

## Import

### Test Case 14 — Import with an invalid name is rejected as a whole

- Preconditions:
	- User is signed in and can open the app.
	- An agent import file is available whose agent name contains special characters (for example `My@Agent!`).
- Tags: negative, import, local-agent-name
- Steps:
	1. Navigate to the page where local agents are imported.
	2. Use the import control to select the prepared import file.
	3. Start the import.
- Expected Result:
	- The whole import is rejected.
	- The agent name is not changed or renamed automatically.
	- The alert "Local agent name cannot have special characters in name" is displayed.
	- Focus returns to the import control.
	- No agent is created.

## Rename / edit existing agent

### Test Case 15 — Renaming an existing agent to a name with special characters is rejected

- Preconditions:
	- User is signed in and can open the app.
	- A local agent named `ExistingAgent` exists.
- Tags: negative, rename, local-agent-name
- Steps:
	1. Navigate to the list of local agents.
	2. Open the edit or rename option for `ExistingAgent`.
	3. Change the name to `My@Agent!`.
	4. Attempt to save the change.
- Expected Result:
	- The same validation as on create applies.
	- The alert "Local agent name cannot have special characters in name" is displayed.
	- The change is not saved and the agent keeps the name `ExistingAgent`.

### Test Case 16 — Renaming an existing agent to a name longer than 64 characters is rejected

- Preconditions:
	- User is signed in and can open the app.
	- A local agent named `ExistingAgent` exists.
- Tags: negative, rename, local-agent-name, length
- Steps:
	1. Navigate to the list of local agents.
	2. Open the edit or rename option for `ExistingAgent`.
	3. Change the name to 65 letter characters.
	4. Attempt to save the change.
- Expected Result:
	- The same validation as on create applies.
	- The message "Local agent name cannot exceed 64 characters." is displayed.
	- The change is not saved.

## Not covered (open or unclear)

- Spaces inside a name (for example `My Agent`): the owner said the proposed regex does not reject spaces, and rejection is conditional and undecided.
- Exact text of the existing required-field message: not provided.
- Existing agents whose names already contain special characters: question not answered.
- Exact message shown for characters outside the listed set (`~`, `` ` ``, non-ASCII, emoji): only "should be rejected" was stated.
- Whether the length message is an alert or inline text: not stated.
- The issue has no formal Acceptance Criteria section. The "Expected behavior" section and the owner's comment answers were used instead.
