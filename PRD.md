Here is the PRD in raw Markdown format.

```markdown
# Product Requirements Document: Agent Security Risk Remediation

**Version:** 0.3 (Draft)
**Last Updated:** July 31, 2025
**Owner:** Fuming Shih
**Status:** Draft

## 1. Introduction & Problem Statement

### 1.1. The Problem

Our platform excels at identifying security risks and misconfigurations within our customers' SaaS agent ecosystem, such as identifying dormant or overly permissive agents. However, identifying these risks is only half the battle. Currently, users lack a streamlined, in-platform workflow to act on these recommendations. They are required to manually navigate to each agent's settings to perform remediation actions, a process that is time-consuming, error-prone, and does not scale when dealing with dozens or hundreds of identified issues. This friction leads to slower remediation times, increased security exposure, and a diminished user experience, as users cannot easily realize the full value of our security recommendations.

### 1.2. Proposed Solution

We will build a native, in-platform remediation workflow that allows users to act on security recommendations efficiently. This feature, initially conceptualized as "one-click remediation," will guide users through a structured process to review, select, and execute remediation actions across multiple agents directly from the security recommendations interface. This will empower users to close security gaps faster, improve their security posture, and gain more value from our platform.

## 2. Goals and Objectives

### 2.1. Business Goals

* Increase customer engagement and adoption of our security recommendation features.
* Improve customer security posture by reducing the mean time to remediate (MTTR) identified risks.
* Enhance the perceived value of the platform by providing actionable, closed-loop security workflows.

### 2.2. Product Goals

* Provide a seamless and intuitive user experience for remediating identified agent security risks.
* Empower users to perform bulk remediation actions with confidence and control.
* Ensure users are always informed about the state of their system and the outcome of their actions.

## 3. User Personas

* **Alex, the Security Administrator:** Alex is responsible for the overall security of the organization's SaaS applications. They need to quickly identify and neutralize threats. They value efficiency, clear reporting, and the ability to take decisive action.
* **Sam, the IT Operations Specialist:** Sam manages the day-to-day configuration and health of the SaaS agents. They are tasked with implementing the changes recommended by the security team. They need a simple, safe workflow that prevents accidental misconfigurations and provides clear feedback.

## 4. Scope & Features (Phase 1)

This PRD covers the initial implementation (Phase 1) of the Agent Security Risk Remediation feature.

| Feature ID | Feature Name | Description | Priority |
| :--- | :--- | :--- | :--- |
| REM-01 | Native Remediation Workflow | From a recommendation card, a user can initiate a remediation workflow. This will open a dedicated UI (e.g., side panel or modal) that guides the user through the process, rather than being a single, all-or-nothing click. | Must-Have |
| REM-02 | Bulk Selection of Items | Within the workflow, users will be presented with a list of all agents or items associated with the recommendation. Users can review this list and select a subset of items to act upon. | Must-Have |
| REM-03 | Initial Remediation Action: "Unpublish Agent" | The first remediation action supported will be to "unpublish" a dormant agent. The UI will be designed to be extensible for future action types. | Must-Have |
| REM-04 | Action Confirmation Screen | After selecting items and initiating the action, the user will be presented with a final confirmation screen summarizing the action to be taken and the items affected. | Must-Have |
| REM-05 | Post-Action "Revoke" Option | Immediately after a remediation action is successfully executed, the confirmation UI will provide a one-time option to "Revoke" or "Undo" the action. This gives users a safety net to immediately revert an unintended change. | Must-Have |
| REM-06 | Scan Latency Awareness | The UI must manage user expectations regarding the non-real-time nature of backend scanning. This will be achieved by: <br> a) Displaying the "Last Scan Time" clearly in the UI. <br> b) Providing a "Scan Now" button to allow users to manually trigger a fresh scan. | Must-Have |
| REM-07 | Contextual Filtering | When a user initiates a remediation workflow from a recommendation, the view (including the main agent table) will be filtered to the context of that recommendation. This ensures the user remains focused on the relevant set of agents. | Must-Have |
| REM-08 | Credential Verification & Prompt | Before executing a remediation action, the system will verify if it has the necessary credentials. If not, it will prompt the user, explain what is needed, and guide them to provide the credential securely (e.g., via a credential vault flow). | Must-Have |

## 5. User Flow & UX/UI Requirements

### 5.1. Generic Remediation User Flow

This flow describes the general process for a user acting on any security recommendation.

1.  **Initiation:** The user (Alex) sees a recommendation card, such as "\[Issue Type\] Detected" (e.g., "35 Dormant Agents Detected"). The card has a "Remediate" button.
2.  **Workflow Launch:** Alex clicks "Remediate." A side panel or modal opens, displaying the list of all affected items (e.g., agents) related to the recommendation.
3.  **Review & Select:** Alex reviews the list and uses checkboxes to select the items to act upon.
4.  **Action & Credential Check:** Alex clicks the primary action button (e.g., "Apply Remediation," "Unpublish Agents"). The system performs an automatic check for the required remediation credentials for the target platform.
    * **If Credentials Exist:** A selection prompt appears within the remediation modal. It will display a list of available, valid credentials for the target platform. Alex must select one and click "Confirm" to associate it with this specific remediation task. The chosen credential's usage will be logged for auditing.
    * **If Credentials Missing:** A modal appears: "Remediation requires administrator credentials for \[Platform Name\], but none were found. Please add a new credential in Credential Management to continue." The modal provides a primary CTA to "Go to Credential Management" and a secondary option to cancel the workflow. Clicking the CTA directs Alex to the dedicated Credential Management page. After securely adding a new credential, Alex can return to the remediation flow, where the newly added credential will now be available for selection.
5.  **Action Confirmation:** A confirmation dialog appears, summarizing the pending action: "You are about to \[Action Name\] \[Number\] items. This action cannot be undone after proceeding. \[Cancel\] \[Confirm Action\]".
6.  **Execution & Feedback:** Alex confirms. The system initiates the remediation task in the background. The UI provides immediate feedback with a toast notification ("Remediation task started...") and automatically navigates Alex to the **Remediation Task Management** page. This page displays the newly created task at the top of a list, showing a status of "Queued" or "In Progress."
7.  **Monitoring Progress:** On the task management page, Alex can see the overall progress of the bulk action. He can click on the task to view a detailed breakdown, showing the real-time status (e.g., Pending, Success, Failed, In Progress) for each individual agent being remediated.
8.  **Completion & Revoke:** Once the task completes, the overall status updates to "Completed." A success message appears: "Successfully applied \[Action Name\] to 18 of 20 items." For a limited time (e.g., 60 seconds), a "Revoke" button is visible on the task details page to undo the entire action for all successfully changed items. For any failed items, an error message is displayed with details.
9.  **System Refresh:** The UI indicates that the view will be updated after the next scan and displays the "Last Scan Time." Alex has the option to click "Scan Now" to see the results sooner.

### 5.2. Example Flow: Remediating Dormant Agents

This specific example follows the generic flow to address the "Dormant Agent" risk, illustrating both credential scenarios.

#### 5.2.1. Scenario A: Required Credential Exists

1.  **Initiation:** Alex sees the "35 Dormant Agents Detected" recommendation and clicks "Remediate."
2.  **Workflow Launch:** A side panel opens, listing the 35 dormant agents.
3.  **Review & Select:** Alex reviews the list and selects 20 agents to unpublish.
4.  **Action & Credential Check:** Alex clicks "Unpublish 20 Agents." The system finds two valid credentials for the target platform. A prompt appears in the modal: "Please select the credential to use for this action." A dropdown lists "Platform-Admin-Prod" and "Temp-Remediation-Cred-July".
5.  **Credential Selection:** Alex selects "Platform-Admin-Prod" and clicks "Confirm Credential."
6.  **Action Confirmation:** A dialog appears: "You are about to unpublish 20 agents using the 'Platform-Admin-Prod' credential. This action cannot be undone after proceeding. \[Cancel\] \[Confirm Unpublish\]".
7.  **Execution & Feedback:** Alex confirms. A toast notification confirms the task has started, and he is redirected to the Remediation Task Management page.
8.  **Monitoring Progress:** Alex sees the "Unpublish 20 Dormant Agents" task running. He clicks to see the status for each of the 20 agents updating in real-time.
9.  **Completion & Revoke:** The task finishes. The UI shows "Successfully unpublished 19 of 20 agents." One agent failed due to a permissions issue, which is clearly indicated. A "Revoke" button is available for 60 seconds to re-publish the 19 agents.
10. **System Refresh:** The UI notes that the agent status will be updated after the next scan.

#### 5.2.2. Scenario B: Required Credential is Missing

1.  **Initiation:** Alex sees the "35 Dormant Agents Detected" recommendation and clicks "Remediate."
2.  **Workflow Launch:** A side panel opens, listing the 35 dormant agents.
3.  **Review & Select:** Alex reviews the list and selects 20 agents to unpublish.
4.  **Action & Credential Check:** Alex clicks "Unpublish 20 Agents." The system finds no valid credentials for the target platform.
5.  **Credential Missing Prompt:** A modal appears: "Remediation requires administrator credentials for \[Platform Name\], but none were found. Please add a new credential in Credential Management to continue."
6.  **Redirect to Credential Management:** Alex clicks the "Go to Credential Management" button. He is taken to the Credential Management page. He adds a new credential with a 24-hour expiration and names it "One-time-unpublish-Aug1".
7.  **Return to Workflow:** Alex navigates back to the remediation workflow, which has maintained its state. He clicks "Unpublish 20 Agents" again.
8.  **Credential Selection:** This time, the system finds the "One-time-unpublish-Aug1" credential. Alex selects it and confirms.
9.  **Action Confirmation:** A dialog appears: "You are about to unpublish 20 agents... \[Cancel\] \[Confirm Unpublish\]".
10. **Execution & Completion:** The flow proceeds as in Scenario A.

### 5.3. UX/UI Components

* Remediation Panel/Modal: A clean, intuitive interface for listing and selecting items.
* Credential Prompt Modal: An interface to inform the user of missing credentials and direct them to the credential management/entry flow.
* Toast Notifications: To provide non-intrusive feedback on action status (e.g., "Remediation started," "Scan complete").
* Confirmation Dialogs: Clear and concise dialogs to prevent accidental actions.
* Remediation Task Management Page: A dedicated page to view and manage all active and past remediation tasks.

## 6. Success Metrics

* Adoption Rate: Percentage of users who engage with the remediation workflow after viewing a recommendation.
* Remediation Rate: Number of risks successfully remediated using the new workflow per week/month.
* Task Completion Time: Average time taken for a user to remediate a set of items from initiation to completion.
* Feature Satisfaction: User feedback collected via surveys or interviews (e.g., CSAT, NPS).

## 7. Credential Management (Reference)

### 7.1. Overview

To support both scanning and remediation, users must be able to securely provide and manage credentials for various integrated SaaS platforms. This will be handled on a centralized Credential Management page within the product's settings.

### 7.2. Requirements

* **Centralized View:** Users must be able to see a list of all credentials they have provided, sortable and filterable by platform, status, and expiration.
* **Credential Details & Status:** For each credential listed, the UI should clearly display:
    * The name of the SaaS platform it belongs to.
    * The purpose of the credential (e.g., "Scanning," "Remediation," or "Both").
    * A status indicator (e.g., "Valid," "Invalid/Expired").
    * The expiration date and time. Credentials with no expiration must be explicitly labeled as "Does not expire."
    * The date it was last updated.
    * User-defined metadata such as labels and descriptions.
* **Flexible Add/Edit Functionality:** The system must provide a clear and secure workflow for adding and updating credentials with the following options:
    * **Manual Entry:** A form for users to manually input the ID and secret/password.
    * **Vault Integration:** The ability to select a pre-existing secret from an integrated HashiCorp Vault. The UI should present a dropdown list of available secret names for the user to choose from.
    * **Metadata:** Users must be able to add descriptive metadata during creation or editing, such as a "Description" text field (e.g., "Used one-time for remediation of agent risk on 2025-07-31") and custom "Labels" for easier filtering.
* **Expiration Policy:**
    * By default, all manually created credentials will have an expiration time of 24 hours.
    * Users must have the option to set a different expiration date or mark the credential as non-expiring. This choice must be explicit.
* **Usage Auditing:**
    * A detailed audit trail must be maintained for every use of a credential within a remediation flow.
    * Users must be able to view a log for each credential that shows which remediation task it was used for, which user initiated the action, and the exact timestamp of its use.
* **Secure Storage:** All credentials must be stored securely, leveraging a vault-based system. Plain-text storage is not acceptable.
* **Credential Deletion:** Users must be able to delete credentials they no longer need.

## 8. Remediation Task Management

### 8.1. Overview

To provide users with transparency and control over potentially long-running remediation actions, a dedicated **Remediation Task Management** page is required. This page will serve as a central hub and audit log for all remediation tasks initiated by users, showing the real-time status of active tasks and a historical record of completed ones.

### 8.2. Requirements

* **Traceability to Recommendation:** Every remediation task must be explicitly linked to the source recommendation that triggered it. The UI should clearly state, "This task is remediating the issue: '\[Issue Name\]'."
* **Task-Level Status Tracking:** The main view of the management page will be a list of tasks, each with the following information:
    * **Task Name:** A descriptive name (e.g., "Unpublish 20 Dormant Agents").
    * **Overall Status:** A clear indicator of the task's state (e.g., `Queued`, `In Progress`, `Completed`, `Partially Completed`, `Failed`, `Canceled`).
    * **Initiator:** The user who approved and started the task.
    * **Timestamps:** When the task was created and when it was completed.
    * **Progress Summary:** A summary of the outcome (e.g., "19 of 20 successful").
* **Granular Item-Level Status:** Users must be able to click into a task to see a detailed, item-by-item breakdown. This view should list every agent targeted by the remediation and display its individual status:
    * `Pending`: The action has not yet started for this item.
    * `In Progress`: The action is currently being applied to this item.
    * `Success`: The action completed successfully.
    * `Failed`: The action failed. A clear, user-friendly error message must be provided (e.g., "Failed: Insufficient permissions.").
* **Reversibility and Undo Actions:**
    * For actions that are reversible, a prominent **"Revoke"** or **"Undo"** button will be available on the task details page for a short, time-limited window after completion (e.g., 60 seconds). This provides a safety net for immediate rollbacks.
    * For actions that are inherently irreversible (e.g., "delete agent"), the confirmation dialog (Step 5 in the user flow) must explicitly state: **"This action cannot be undone."** The task details page will not show a Revoke option for these tasks.
* **Auditability:** The Remediation Task Management page must serve as a permanent audit log. Users should be able to filter and search through historical tasks to understand when specific remediations were applied, by whom, and to which agents.

## 9. Future Considerations (Phase 2 and Beyond)

* Remediation Log: A dedicated page or section to provide a historical audit trail of all remediation actions taken, both manually and automatically.
* Expanded Action Types: Support for other remediation actions beyond "unpublish," such as "delete agent," "change permissions," etc.
* Auto-Remediation Rules: Allow users to create policies to automatically remediate certain types of findings in the future (e.g., "Always unpublish agents that have been dormant for more than 90 days").
* Integration with Ticketing Systems: Push remediation tasks to external systems like Jira or ServiceNow.

## 10. Out of Scope (for Phase 1)

* Automatic remediation based on user-defined rules.
* A full audit log for all remediation activities (beyond the task management page).
* Support for remediation actions other than "unpublish agent."
* Integration with any third-party systems.
* Automatic validation of credential permissions beyond a basic connectivity/authentication check.
```