# WSO2 Identity Server - Agent Management Operations Test Execution Instructions

## Overview
This document provides detailed end-to-end instructions for testing agent management operations in WSO2 Identity Server. The test validates that an administrator can register an MCP client application, create an MCP server with scopes, authorize the MCP client to access the server, and then perform various operations on AI agents, including registration, updates, deactivation, credential regeneration, role assignment, and deletion.

## Test Environment Requirements

### Prerequisites
- WSO2 Identity Server instance running and accessible at `https://localhost:9443/console`
- Administrator user credentials:
  - Username: `admin`
  - Password: `admin` (or configured admin password)
- Access to the WSO2 Identity Server Console

### Test Scope
This test suite validates the following operations:
0. Registering an MCP client application
1. Creating an MCP server with scopes
2. Authorizing the MCP client to access the MCP server
3. Registering a new AI agent
4. Updating agent information
5. Deactivating an agent
6. Regenerating agent credentials
7. Create a role and assigning it to an agent
8. Assigning a role to an agent
9. Viewing assigned roles of an agent
10. Deleting an agent

---

## Test Execution Steps

### Phase 1: Login and Navigation

#### Step 1: Navigate to WSO2 IS Console
1. Navigate to: `https://localhost:9443/console`
2. If prompted **Handle SSL Certificate Warning:**
   - **Chrome/Edge:** Click "Advanced" → Click "Proceed to localhost (unsafe)"
   - **Firefox:** Click "Advanced" → Click "Accept the Risk and Continue"

**Verification Point:** 
- ✅ WSO2 Identity Server login page is displayed
- ✅ URL shows: `https://localhost:9443/console`

---

#### Step 2: Login as Administrator
1. Locate the **Username** input field
2. Type: `admin`
3. Locate the **Password** input field
4. Type: `admin` (or your configured password)
5. Click the **Sign In** button

**Verification Point:**
- ✅ User is successfully logged in
- ✅ Console dashboard is displayed

---

### Phase 2: Register MCP Client Application

#### Step 3: Navigate to Applications Section
1. From the left navigation panel, locate **Applications**
2. Click on **Applications**

**Verification Point:**
- ✅ Applications page is displayed
- ✅ **+ New Application** button is visible

---

#### Step 4: Initiate New Application Registration
1. On the Applications page, click the **+ New Application** button

**Verification Point:**
- ✅ Application template selection wizard is displayed

---

#### Step 5: Select MCP Client Application Template
1. Locate and select **MCP Client Application** from the available templates

**Verification Point:**
- ✅ MCP Client Application creation wizard is displayed

---

#### Step 6: Configure MCP Client Application Details
Fill in the application details:

1. **Name Field:**
   - Locate input field for Name
   - Enter: `TestMCPClient`
   - **Note:** This is a mandatory field

2. **Authorized redirect URL:**
   - Locate input field for Authorized redirect URL
   - Enter: `http://localhost:3000/callback` (or appropriate redirect URL for your MCP client)

3. **Public client:**
   - Ensure the **Public client** checkbox is enabled (recommended for MCP clients)

4. **Create Application:**
   - Click the **Create** button

**Verification Point:**
- ✅ Application is created successfully
- ✅ Application details page is displayed
- ✅ Client ID and Client Secret (if not public) are generated

---

### Phase 3: Create MCP Server and Authorize

#### Step 7: Navigate to MCP Servers Section
1. From the left navigation panel, locate **Resources**
2. Expand **Resources** and click on **MCP Servers**

**Verification Point:**
- ✅ MCP Servers page is displayed
- ✅ List of existing MCP servers (if any) is visible
- ✅ **+ New MCP Server** button is visible

---

#### Step 8: Initiate New MCP Server Registration
1. On the MCP Servers page, click the **+ New MCP Server** button

**Verification Point:**
- ✅ New MCP Server creation wizard is displayed

---

#### Step 9: Configure MCP Server Details
Fill in the MCP server details:

1. **Identifier Field:**
   - Locate input field for Identifier
   - Enter: `https://example-mcp-server.com`
   - **Note:** This should be the URI of the MCP server

2. **Display Name Field:**
   - Locate input field for Display Name
   - Enter: `Test MCP Server`
   - **Note:** This is a mandatory field

3. **Click Next:**
   - Click the **Next** button to proceed to the Scopes tab

**Verification Point:**
- ✅ Scopes tab is displayed

---

#### Step 10: Add Scopes to MCP Server
In the Scopes tab, add the required scopes:

1. **Add First Scope:**
   - Click **Add Scope**
   - **Scope (Permission):** Enter: `read-files`
   - **Display Name:** Enter: `Read Files`
   - **Description:** Enter: `Permission to read files from the MCP server`

2. **Add Second Scope:**
   - Click **Add Scope** again
   - **Scope (Permission):** Enter: `write-files`
   - **Display Name:** Enter: `Write Files`
   - **Description:** Enter: `Permission to write files to the MCP server`

4. **Create MCP Server:**
   - Click the **Create** button

**Verification Point:**
- ✅ MCP Server is created successfully
- ✅ Success notification appears
- ✅ MCP Server details page is displayed

---

#### Step 11: Authorize MCP Client to Access MCP Server
1. From the left navigation panel, locate **Applications**
2. Click on **Applications**

**Verification Point:**
- ✅ Applications page is displayed

---

#### Step 12: Select the MCP Client Application
1. Locate and click on the **TestMCPClient** application from the list

**Verification Point:**
- ✅ Application details page for TestMCPClient is displayed

---

#### Step 13: Navigate to Authorization Tab
1. On the application details page, click the **Authorization** tab

**Verification Point:**
- ✅ Authorization tab is displayed
- ✅ **Authorize a resource** button is visible

---

#### Step 14: Initiate Resource Authorization
1. Click the **Authorize a resource** button

**Verification Point:**
- ✅ Resource authorization wizard is displayed

---

#### Step 15: Select MCP Server Resource
1. In the **Resource** dropdown, select **Test MCP Server** (the MCP server created earlier)

**Verification Point:**
- ✅ MCP server is selected

---

#### Step 16: Select Authorized Scopes
1. In the **Authorized Scopes** section, select the following scopes:
   - ✅ Read Files
   - ✅ Write Files
   - ✅ Execute Tools

**Verification Point:**
- ✅ All required scopes are selected

---

#### Step 17: Complete Authorization
1. Click the **Finish** button

**Verification Point:**
- ✅ Authorization is completed successfully
- ✅ Success notification appears
- ✅ MCP server appears in the authorized resources list for the application

---

### Phase 4: Register New Agent

#### Step 18: Navigate to Agents Section
1. From the left navigation panel, locate **Agents**
2. Click on **Agents**

**Verification Point:**
- ✅ Agents page is displayed
- ✅ List of existing agents (if any) is visible
- ✅ **+ New Agent** button is visible

---

#### Step 19: Initiate New Agent Registration
1. On the Agents page, click the **+ New Agent** button

**Verification Point:**
- ✅ New Agent creation form/modal is displayed

---

#### Step 20: Configure Agent Details
Fill in the agent details:

1. **Agent Name Field:**
   - Locate input field for Name
   - Enter: `TestAgent`
   - **Note:** This is a mandatory field

2. **Description (Optional):**
   - Locate input field for Description
   - Enter: `Test AI agent for validation purposes`

3. **Create Agent:**
   - Click the **Create** button
   - A modal or page with agent details should appear including Agent ID and Agent Secret
   - Click **OK** or close the modal if needed

**Verification Point:**
- ✅ Modal closes
- ✅ Agent details page is displayed
- ✅ Agent name "TestAgent" is visible
- ✅ Agent ID is generated and displayed
- ✅ Agent Secret is displayed (note it down securely)
- ✅ Success notification may appear (e.g., "Agent created successfully")

---

### Phase 5: Execute Assertions

#### Assertion 1: Verify Agent Registration Success

**Objective:** Validate that the agent was created successfully with all required details.

**Steps:**
1. Ensure you are on the agent details page for "TestAgent"
2. Verify the following fields are present:
   - Agent ID (unique identifier)
   - Agent Secret (credential)
   - Name: TestAgent
   - Description: Test AI agent for validation purposes

**Expected Outcome:**
- ✅ Agent ID is present and unique
- ✅ Agent Secret is NOT displayed 
- ✅ Name and Description match entered values

**Test Result:**
- ✅ **PASS**: If all details are present and correct
- ❌ **FAIL**: If any required detail is missing

---

#### Assertion 2: Verify Agent Information Update

**Objective:** Validate that agent information can be updated successfully.

**Steps:**
1. On the agent details page, click the **General** tab (if not already active)
2. Modify the **Description** field to: `Updated test AI agent`
3. Click the **Update** button
4. **Wait for response** (5-10 seconds)

**Verification Point:**
- ✅ Success notification appears (e.g., "Agent updated successfully")
- ✅ Description is updated to the new value

**Expected Outcome:**
- ✅ Update button is clickable
- ✅ Changes persist after saving
- ✅ No error messages appear

**Test Result:**
- ✅ **PASS**: If update succeeds with success message
- ❌ **FAIL**: If error message appears or changes don't persist

---

#### Assertion 3: Verify Agent Deactivation

**Objective:** Validate that an agent can be deactivated successfully.

**Steps:**
1. On the agent details page, scroll to the **Danger Zone** section
2. Locate the **Block Agent** toggle
3. Turn on the toggle to deactivate the agent
4. Confirm the action if prompted

**Verification Point:**
- ✅ Agent status shows as blocked/deactivated
- ✅ Success notification appears

**Expected Outcome:**
- ✅ Toggle can be switched
- ✅ Agent is deactivated without errors

**Test Result:**
- ✅ **PASS**: If deactivation succeeds
- ❌ **FAIL**: If deactivation fails or errors occur

---

#### Assertion 4: Verify Credential Regeneration

**Objective:** Validate that agent credentials can be regenerated.

**Steps:**
1. On the agent details page, click the **Credentials** tab
2. Click the **Regenerate** button under **Agent Secret**
3. Confirm the regeneration if prompted

**Verification Point:**
- ✅ New Agent Secret is generated and displayed
- ✅ Previous secret is invalidated

**Expected Outcome:**
- ✅ Regeneration succeeds
- ✅ New secret is provided

**Test Result:**
- ✅ **PASS**: If new secret is generated
- ❌ **FAIL**: If regeneration fails

---

#### Assertion 5: Verify Role Assignment to Agent

**Objective:** Validate that a role can be assigned to an agent.

**Steps:**
1. **Create a New Role:**
   - Navigate to **Roles** section under **User Management**
   - Click the **New Role** button
   - Enter Role Name: `TestAgentRole`
   - Select the role audience: `Organization`
   - Click **Next**
   - Under Permission Selection, In the **Select API Resource** dropdown, select **Test MCP Server** (the MCP server created earlier)
   - Click **Finish**

2. **Assign Role to Agent:**
   - Navigate to **Roles** section under **User Management**
   - Select `TestAgentRole`
   - Click the **Agents** tab
   - Click **+ Assign Agent**
   - Select "TestAgent" from the list
   - Click **Save**

2. **Assign Role to Agent:**
   - Go back to **Agents** section
   - Click on "TestAgent" from the agents list
   - Click the **Roles** tab
   - Check whether "TestAgentRole" is available in the roles list

**Verification Point:**
- ✅ Role is created successfully
- ✅ Agent is assigned to the role
- ✅ Success notification appears
- ✅ Role appears in agent's assigned roles list

**Expected Outcome:**
- ✅ New role creation succeeds
- ✅ Role assignment succeeds
- ✅ Agent appears in the role's assigned agents list (if accessible)

**Test Result:**
- ✅ **PASS**: If role creation and assignment both succeed
- ❌ **FAIL**: If role creation or assignment fails

---

#### Assertion 6: Verify Viewing Assigned Roles

**Objective:** Validate that assigned roles can be viewed for an agent.

**Steps:**
1. Go back to **Agents** section
2. Click on "TestAgent"
3. Click the **Roles** tab

**Verification Point:**
- ✅ Assigned roles are listed
- ✅ Previously assigned role is visible

**Expected Outcome:**
- ✅ Roles tab is accessible
- ✅ Assigned roles are displayed correctly

**Test Result:**
- ✅ **PASS**: If roles are visible
- ❌ **FAIL**: If roles are not displayed

---

### Write Results in following format to a new file named `test_results.md`

| Phase | Step | Description | Status | Notes |
|-------|------|-------------|--------|-------|
| Phase 1 | Step 1 | Navigate to Console | ✅/❌ | |
| Phase 1 | Step 2 | Login as Admin | ✅/❌ | |
| Phase 2 | Step 3 | Navigate to Applications | ✅/❌ | |
| Phase 2 | Step 4 | Initiate New Application | ✅/❌ | |
| Phase 2 | Step 5 | Select MCP Client Template | ✅/❌ | |
| Phase 2 | Step 6 | Configure MCP Client Details | ✅/❌ | |
| Phase 3 | Step 7 | Navigate to MCP Servers | ✅/❌ | |
| Phase 3 | Step 8 | Initiate New MCP Server | ✅/❌ | |
| Phase 3 | Step 9 | Configure MCP Server Details | ✅/❌ | |
| Phase 3 | Step 10 | Add Scopes to MCP Server | ✅/❌ | |
| Phase 3 | Step 11 | Navigate to Applications | ✅/❌ | |
| Phase 3 | Step 12 | Select MCP Client Application | ✅/❌ | |
| Phase 3 | Step 13 | Navigate to Authorization Tab | ✅/❌ | |
| Phase 3 | Step 14 | Initiate Resource Authorization | ✅/❌ | |
| Phase 3 | Step 15 | Select MCP Server Resource | ✅/❌ | |
| Phase 3 | Step 16 | Select Authorized Scopes | ✅/❌ | |
| Phase 3 | Step 17 | Complete Authorization | ✅/❌ | |
| Phase 4 | Step 18 | Navigate to Agents | ✅/❌ | |
| Phase 4 | Step 19 | Initiate New Agent | ✅/❌ | |
| Phase 4 | Step 20 | Configure Agent Details | ✅/❌ | |
| Phase 5 | Assertion 1 | Agent Registration Success | ✅/❌ | |
| Phase 5 | Assertion 2 | Agent Information Update | ✅/❌ | |
| Phase 5 | Assertion 3 | Agent Deactivation | ✅/❌ | |
| Phase 5 | Assertion 4 | Credential Regeneration | ✅/❌ | |
| Phase 5 | Assertion 5 | Role Assignment | ✅/❌ | |
| Phase 5 | Assertion 6 | View Assigned Roles | ✅/❌ | |
| Phase 5 | Assertion 7 | Agent Deletion | ✅/❌ | |

### Overall Test Status
- ✅ **PASS**: All assertions passed
- ❌ **FAIL**: One or more assertions failed
- ⚠️ **PARTIAL**: Some assertions passed, some failed

### Detailed Findings

#### Assertion 1: Agent Registration
- **Result:** [PASS/FAIL]
- **Evidence:** [Describe what was observed]
- **Error Messages:** [If any]

#### Assertion 2: Information Update
- **Result:** [PASS/FAIL]
- **Evidence:** [Describe what was observed]
- **Error Messages:** [If any]

#### Assertion 3: Deactivation
- **Result:** [PASS/FAIL]
- **Evidence:** [Describe what was observed]
- **Error Messages:** [If any]

#### Assertion 4: Credential Regeneration
- **Result:** [PASS/FAIL]
- **Evidence:** [Describe what was observed]
- **Error Messages:** [If any]

#### Assertion 5: Role Assignment
- **Result:** [PASS/FAIL]
- **Evidence:** [Describe what was observed]
- **Error Messages:** [If any]

#### Assertion 6: View Roles
- **Result:** [PASS/FAIL]
- **Evidence:** [Describe what was observed]
- **Error Messages:** [If any]

#### Assertion 7: Deletion
- **Result:** [PASS/FAIL]
- **Evidence:** [Describe what was observed]
- **Error Messages:** [If any]

---

## Known Issues and Troubleshooting

### Issue 1: Agent Creation Fails

**Symptom:** Error when creating a new agent.

**Possible Causes:**
1. Insufficient permissions
2. Duplicate agent name
3. Server issues

**Troubleshooting Steps:**
1. Verify admin permissions
2. Check for existing agents with the same name
3. Check server logs

### Issue 2: Update Fails

**Symptom:** Cannot update agent information.

**Solution:**
- Ensure all required fields are filled
- Check network connectivity
- Verify permissions

---

## Automation Notes

### Wait Strategies
- Default timeout: 10 seconds
- Use explicit waits for all elements
- Wait for success notifications: 10 seconds

---

## Post-Test Cleanup (Optional)

If running this test repeatedly, you may want to clean up test data:

1. Ensure no test agents remain
2. Delete any test roles created

---

## References

- WSO2 Identity Server Documentation: https://is.docs.wso2.com/
- Agent Management: [Link to agent docs]

---

## Document Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-15 | Test Automation | Initial document created for agent operations |

---

## Contact Information

For questions or issues regarding this test suite:
- **Test Owner:** [Your Name/Team]
- **Email:** [Contact Email]
- **Issue Tracker:** [Link to issue tracker]