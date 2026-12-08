## Test Cases

### Test Case 1 — Existing multi agent name with a different URL is blocked

- Preconditions:
  - User has access to the application.
  - A multi agent named "AgentOne" already exists.
- Tags: happy-path, negative
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field.
  4. Enter "https://example.com/agent-one-copy" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "AgentOne".
  - The agent URL field contains "https://example.com/agent-one-copy".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.

### Test Case 2 — Existing multi agent name with the same URL is blocked

- Preconditions:
  - User has access to the application.
  - A multi agent named "AgentOne" with URL "https://example.com/agent-one" already exists.
- Tags: negative
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "AgentOne" in the agent name field.
  4. Enter "https://example.com/agent-one" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "AgentOne".
  - The agent URL field contains "https://example.com/agent-one".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.

### Test Case 3 — Duplicate-name alert message text matches the required copy exactly

- Preconditions:
  - User has access to the application.
  - A multi agent named "ExactMessageAgent" already exists.
- Tags: negative, edge
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "ExactMessageAgent" in the agent name field.
  4. Enter "https://example.com/exact-message-agent-copy" in the agent URL field.
  5. Submit the form and read the displayed window alert.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "ExactMessageAgent".
  - The agent URL field contains "https://example.com/exact-message-agent-copy".
  - The displayed window alert text is exactly "Agent with given name already exist, use different name." and the duplicate agent is not created.

### Test Case 4 — Dismissing the duplicate-name alert does not create a duplicate agent

- Preconditions:
  - User has access to the application.
  - Exactly one multi agent named "NoDuplicateAfterAlert" already exists.
- Tags: negative
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "NoDuplicateAfterAlert" in the agent name field.
  4. Enter "https://example.com/no-duplicate-after-alert-copy" in the agent URL field.
  5. Submit the form.
  6. Dismiss the window alert.
  7. Navigate to the list or location where created multi agents are displayed.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "NoDuplicateAfterAlert".
  - The agent URL field contains "https://example.com/no-duplicate-after-alert-copy".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.
  - The alert is dismissed.
  - There is still only one multi agent named "NoDuplicateAfterAlert"; no duplicate agent was created.

### Test Case 5 — Repeated duplicate submissions do not create duplicate agents

- Preconditions:
  - User has access to the application.
  - Exactly one multi agent named "RepeatedDuplicateAgent" already exists.
- Tags: edge, adversarial
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "RepeatedDuplicateAgent" in the agent name field.
  4. Enter "https://example.com/repeated-duplicate-agent-copy" in the agent URL field.
  5. Submit the form multiple times in quick succession.
  6. Dismiss any displayed window alert.
  7. Navigate to the list or location where created multi agents are displayed.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "RepeatedDuplicateAgent".
  - The agent URL field contains "https://example.com/repeated-duplicate-agent-copy".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented for each duplicate submission attempt.
  - Any displayed alert is dismissed.
  - There is still only one multi agent named "RepeatedDuplicateAgent"; no duplicate agent was created.

### Test Case 6 — Duplicate existing name containing special characters is blocked

- Preconditions:
  - User has access to the application.
  - A multi agent named "Agent_#1 & Co." already exists.
- Tags: edge
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "Agent_#1 & Co." in the agent name field.
  4. Enter "https://example.com/special-agent-copy" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "Agent_#1 & Co.".
  - The agent URL field contains "https://example.com/special-agent-copy".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.

### Test Case 7 — Duplicate existing name containing Unicode and emoji is blocked

- Preconditions:
  - User has access to the application.
  - A multi agent named "एजेंट🚀" already exists.
- Tags: edge
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "एजेंट🚀" in the agent name field.
  4. Enter "https://example.com/unicode-agent-copy" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "एजेंट🚀".
  - The agent URL field contains "https://example.com/unicode-agent-copy".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.

### Test Case 8 — Duplicate existing script-like name is blocked without creating another agent

- Preconditions:
  - User has access to the application.
  - A multi agent named "<script>alert(1)</script>" already exists.
- Tags: adversarial
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "<script>alert(1)</script>" in the agent name field.
  4. Enter "https://example.com/script-agent-copy" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "<script>alert(1)</script>".
  - The agent URL field contains "https://example.com/script-agent-copy".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.

### Test Case 9 — Duplicate existing very long name is blocked

- Preconditions:
  - User has access to the application.
  - A multi agent with a very long name already exists.
- Tags: edge
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter the same very long existing multi agent name in the agent name field.
  4. Enter "https://example.com/very-long-name-copy" in the agent URL field.
  5. Submit the form.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains the same very long existing multi agent name.
  - The agent URL field contains "https://example.com/very-long-name-copy".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.

### Test Case 10 — Concurrent duplicate creation attempts result in only one agent with the name

- Preconditions:
  - User has access to the application in two browser tabs.
  - No multi agent named "ConcurrentAgent" exists before starting the test.
- Tags: edge, adversarial
- Steps:
  1. Open the application in Tab A and navigate to the "Create Multi Agent Form".
  2. Open the application in Tab B and navigate to the "Create Multi Agent Form".
  3. In Tab A, enter "ConcurrentAgent" in the agent name field and "https://example.com/concurrent-agent-a" in the agent URL field.
  4. In Tab B, enter "ConcurrentAgent" in the agent name field and "https://example.com/concurrent-agent-b" in the agent URL field.
  5. Submit the form in Tab A.
  6. Submit the form in Tab B.
  7. Navigate to the list or location where created multi agents are displayed.
- Expected Result:
  - Tab A displays the "Create Multi Agent Form".
  - Tab B displays the "Create Multi Agent Form".
  - Tab A contains name "ConcurrentAgent" and URL "https://example.com/concurrent-agent-a".
  - Tab B contains name "ConcurrentAgent" and URL "https://example.com/concurrent-agent-b".
  - One submission creates the multi agent named "ConcurrentAgent".
  - The other submission displays a window alert with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.
  - There is only one multi agent named "ConcurrentAgent".

### Test Case 11 — Existing multi agent name remains blocked after changing only the URL and resubmitting

- Preconditions:
  - User has access to the application.
  - This case covers the issue acceptance criterion: if an agent with the provided name already exists, the duplicate-name alert is displayed and duplicate creation is prevented.
  - Exactly one multi agent named "RetryDuplicateAgent" already exists.
- Tags: negative, edge
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "RetryDuplicateAgent" in the agent name field.
  4. Enter "https://example.com/retry-duplicate-agent-first" in the agent URL field.
  5. Submit the form.
  6. Dismiss the window alert.
  7. Change only the agent URL field to "https://example.com/retry-duplicate-agent-second" while keeping the agent name as "RetryDuplicateAgent".
  8. Submit the form again.
  9. Navigate to the list or location where created multi agents are displayed.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "RetryDuplicateAgent".
  - The agent URL field contains "https://example.com/retry-duplicate-agent-first".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.
  - The alert is dismissed.
  - The agent name remains "RetryDuplicateAgent" and the agent URL field contains "https://example.com/retry-duplicate-agent-second".
  - A window alert is displayed again with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.
  - There is still only one multi agent named "RetryDuplicateAgent"; no duplicate agent was created.

### Test Case 12 — Existing multi agent name is blocked in a separate browser session

- Preconditions:
  - User has access to the application in a separate browser session or private browsing window.
  - This case covers the issue acceptance criterion: if an agent with the provided name already exists, the duplicate-name alert is displayed and duplicate creation is prevented.
  - Exactly one multi agent named "SeparateSessionAgent" already exists.
- Tags: negative, edge
- Steps:
  1. Open the application in the separate browser session or private browsing window.
  2. Navigate to the "Create Multi Agent Form".
  3. Enter "SeparateSessionAgent" in the agent name field.
  4. Enter "https://example.com/separate-session-agent-copy" in the agent URL field.
  5. Submit the form.
  6. Dismiss the window alert.
  7. Navigate to the list or location where created multi agents are displayed.
- Expected Result:
  - The application is open in the separate browser session or private browsing window.
  - The "Create Multi Agent Form" is displayed.
  - The agent name field contains "SeparateSessionAgent".
  - The agent URL field contains "https://example.com/separate-session-agent-copy".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.
  - The alert is dismissed.
  - There is still only one multi agent named "SeparateSessionAgent"; no duplicate agent was created.

### Test Case 13 — Existing multi agent name is blocked after refreshing the form before submission

- Preconditions:
  - User has access to the application.
  - This case covers the issue acceptance criterion: if an agent with the provided name already exists, the duplicate-name alert is displayed and duplicate creation is prevented.
  - Exactly one multi agent named "RefreshDuplicateAgent" already exists.
- Tags: negative, edge
- Steps:
  1. Open the application.
  2. Navigate to the "Create Multi Agent Form".
  3. Refresh the page.
  4. Enter "RefreshDuplicateAgent" in the agent name field.
  5. Enter "https://example.com/refresh-duplicate-agent-copy" in the agent URL field.
  6. Submit the form.
  7. Dismiss the window alert.
  8. Navigate to the list or location where created multi agents are displayed.
- Expected Result:
  - The application is open.
  - The "Create Multi Agent Form" is displayed.
  - The "Create Multi Agent Form" remains available after the page refresh.
  - The agent name field contains "RefreshDuplicateAgent".
  - The agent URL field contains "https://example.com/refresh-duplicate-agent-copy".
  - A window alert is displayed with the exact message "Agent with given name already exist, use different name." and creation of the duplicate agent is prevented.
  - The alert is dismissed.
  - There is still only one multi agent named "RefreshDuplicateAgent"; no duplicate agent was created.
