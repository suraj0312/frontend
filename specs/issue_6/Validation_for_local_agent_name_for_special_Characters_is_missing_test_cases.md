## Test Cases

### Test Case 1 — Local agent is created with a valid name containing letters and digits

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "Agent123" exists.
- Tags: happy-path
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "Agent123" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "Agent123".
  - Other fields accept the entered values.
  - No alert is displayed and the local agent "Agent123" is created.

### Test Case 2 — Local agent name with special characters shows alert and blocks creation (story repro)

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "My@Agent!" exists.
- Tags: negative
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "My@Agent!" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "My@Agent!".
  - Other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.

### Test Case 3 — Local agent name with underscore is accepted

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "my_agent" exists.
- Tags: edge, data-driven
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "my_agent" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "my_agent".
  - Other fields accept the entered values.
  - No alert is displayed and the local agent "my_agent" is created (underscore is an allowed character).

### Test Case 4 — Local agent name with spaces is accepted

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "My Agent" exists.
- Tags: edge, data-driven
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "My Agent" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "My Agent".
  - Other fields accept the entered values.
  - No alert is displayed and the local agent "My Agent" is created (space is an allowed character).

### Test Case 5 — Local agent name mixing all allowed character types is accepted

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "Test_Agent 2 ABC xyz" exists.
- Tags: edge
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "Test_Agent 2 ABC xyz" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "Test_Agent 2 ABC xyz".
  - Other fields accept the entered values.
  - No alert is displayed and the local agent is created (uppercase and lowercase English letters, digits, spaces and underscore are all allowed).

### Test Case 6 — Local agent name with hyphen is rejected

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "my-agent" exists.
- Tags: negative, data-driven
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "my-agent" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "my-agent".
  - Other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.

### Test Case 7 — Local agent name with period is rejected

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "agent.v2" exists.
- Tags: negative, data-driven
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "agent.v2" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "agent.v2".
  - Other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.

### Test Case 8 — Local agent name with accented Latin letter is rejected

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "Agént" exists.
- Tags: negative, edge, data-driven
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "Agént" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "Agént".
  - Other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.

### Test Case 9 — Local agent name with non-English (Japanese) characters is rejected

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "エージェント" exists.
- Tags: negative, edge, data-driven
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "エージェント" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "エージェント".
  - Other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.

### Test Case 10 — Each symbol character in the name is rejected (data-driven)

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agents exist with the names used below.
- Tags: negative, data-driven
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "Agent!" in the local agent name field, fill in other required fields with valid values, click the button to create the agent, and dismiss the alert.
  4. Repeat step 3 for each of the following names, one at a time: "Agent@", "Agent#", "Agent$", "Agent%", "Agent^", "Agent&", "Agent*", "Agent(", "Agent)", "Agent+", "Agent=", "Agent[", "Agent]", "Agent{", "Agent}", "Agent;", "Agent:", "Agent'", "Agent\"", "Agent\\", "Agent|", "Agent,", "Agent<", "Agent>", "Agent/", "Agent?", "Agent~", "Agent`".
  5. Check the list of local agents.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - For "Agent!", an alert is displayed with the message "Local agent name cannot have special characters in name", and no agent is created.
  - For every other name, the same alert message is displayed and no agent is created.
  - None of the tested names appear in the list of local agents.

### Test Case 11 — Special character at the start, middle and end of the name is rejected

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agents exist with the names used below.
- Tags: negative, edge
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "@Agent" in the local agent name field, fill in other required fields with valid values, click the button to create the agent, and dismiss the alert.
  4. Enter "Ag@ent" in the local agent name field, click the button to create the agent, and dismiss the alert.
  5. Enter "Agent@" in the local agent name field, click the button to create the agent, and dismiss the alert.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - For "@Agent", an alert with the message "Local agent name cannot have special characters in name" is displayed and no agent is created.
  - For "Ag@ent", the same alert is displayed and no agent is created.
  - For "Agent@", the same alert is displayed and no agent is created.

### Test Case 12 — Name consisting only of special characters is rejected

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "!@#$%" exists.
- Tags: negative, edge
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "!@#$%" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "!@#$%".
  - Other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.

### Test Case 13 — Script-like input in the name is rejected

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
- Tags: adversarial, negative
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "<script>alert(1)</script>" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "<script>alert(1)</script>" as plain text and no script is executed.
  - Other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.

### Test Case 14 — SQL-injection-like input in the name is rejected

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
- Tags: adversarial, negative
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "'; DROP TABLE agents;--" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "'; DROP TABLE agents;--".
  - Other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.

### Test Case 15 — Emoji in the name is rejected

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
- Tags: adversarial, negative, edge
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "Agent😀" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "Agent😀".
  - Other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.

### Test Case 16 — Right-to-left (Arabic) characters in the name are rejected

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
- Tags: adversarial, negative, edge
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "وكيل" in the local agent name field.
  4. Fill in any other required fields on the form with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "وكيل".
  - Other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.

### Test Case 17 — Name can be corrected after the alert and the agent is then created

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "My Agent" or "My@Agent!" exists.
- Tags: cross-ac, negative, happy-path
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "My@Agent!" in the local agent name field and fill in other required fields with valid values.
  4. Click the button to create the agent, then dismiss the alert.
  5. Replace the name with "My Agent" and click the button to create the agent again.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "My@Agent!" and other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no agent is created.
  - The local agent "My Agent" is created with no alert displayed, and "My@Agent!" does not exist.

### Test Case 18 — Repeated clicks on create with an invalid name do not create an agent

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "Bad@Name" exists.
- Tags: adversarial, negative
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Enter "Bad@Name" in the local agent name field and fill in other required fields with valid values.
  4. Click the button to create the agent several times in quick succession.
  5. Dismiss all alerts and check the list of local agents.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The name field shows "Bad@Name" and other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name" for each submission attempt.
  - No local agent named "Bad@Name" exists in the list of local agents.

### Test Case 19 — Invalid name in the form stays blocked after page refresh and re-entry

- Preconditions:
  - The application is deployed and reachable at its base URL.
  - The user has access to the "Create Local Agent" form.
  - No local agent named "Agent#1" exists.
- Tags: edge, negative
- Steps:
  1. Open the application base URL.
  2. Navigate to the "Create Local Agent" form.
  3. Refresh the browser page and navigate to the "Create Local Agent" form again if needed.
  4. Enter "Agent#1" in the local agent name field and fill in other required fields with valid values.
  5. Click the button to create the agent.
- Expected Result:
  - The application loads.
  - The "Create Local Agent" form is displayed.
  - The form is displayed after the refresh.
  - The name field shows "Agent#1" and other fields accept the entered values.
  - An alert is displayed with the message "Local agent name cannot have special characters in name", and no local agent is created.
