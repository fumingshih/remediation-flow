# PRD: Agent Security Recommendation Cards

**Author:** [Your Name/Team]
**Date:** August 2, 2025
**Version:** 1.0

---

## 1. Introduction & Problem Statement

Security teams are tasked with managing the security posture of an ever-increasing number of AI agents across various platforms. Identifying and prioritizing vulnerabilities like lack of authentication, excessive permissions, or dormancy is a manual and time-consuming process. This leads to slow remediation times and an increased risk of security incidents.

To address this, we will develop a system of **Agent Security Recommendation Cards**. These cards will automatically detect common agent-related security issues and present them to the security team in a clear, actionable format. Each card will surface a specific vulnerability, explain the potential risk, and provide clear guidance for remediation, enabling teams to quickly understand and address critical security gaps.

---

## 2. Goals & Objectives

* **Primary Goal:** To improve the organization's AI security posture by proactively identifying and facilitating the remediation of agent-based vulnerabilities.
* **Key Objectives:**
    * Reduce the mean time to remediate (MTTR) critical agent vulnerabilities.
    * Increase visibility into the security configuration of all deployed agents.
    * Standardize the remediation process for common agent security issues.
    * Provide a centralized dashboard for tracking and managing agent security risks.

---

## 3. User Personas

* **Security Analyst (Primary):** Responsible for monitoring security alerts, investigating potential threats, and initiating remediation actions. They need clear, concise information to quickly assess risk and understand the required next steps.
* **IT/Platform Administrator:** Responsible for configuring and managing the agent platforms (e.g., MS Copilot Studio, ServiceNow). They will be tasked with implementing the remediation steps recommended by the security team.

---

## 4. Features & Requirements

This section outlines the display specifications for each confirmed agent detector within the recommendation cards.

### 4.1. Detector: Agent with No Authentication

* **Title:** Agent with No Authentication Detected (EXPOSED_AGENT_NO_AUTH)
* **Severity Label:** Critical
* **Category Label:** Posture
* **Platform Label:** [Agent Platform Name] e.g. MS Copilot Studio or ServiceNow
* **Impact:** X agents (X is the number of agent impacted)
* **Description:** We've identified agents that currently operate without any configured authentication mechanism. This lack of authentication presents a critical vulnerability, leaving these agents and potentially the applications they connect to exposed to unauthorized access and manipulation.
* **Remediation:** Immediate action is required. Implement robust authentication protocols for these agents. Ensure that all agents are configured with appropriate authentication mechanisms to secure their operations and prevent unauthorized access.

### 4.2. Detector: Agent with Excessive Permissions

* **Title:** Agent Identified with Excessive Permissions
* **Severity Label:** High
* **Category Label:** Posture
* **Platform Label:** [Agent Platform Name] e.g. MS Copilot Studio or ServiceNow
* **Impact:** X agents
* **Description:** Our analysis shows that certain agents possess over-privileged access to the applications they connect to. This occurs when agents are configured with broad permissions, such as "edit all" scopes, which is more than their operational needs dictate.
* **Remediation:** We strongly recommend reviewing and revoking unnecessary permissions for the identified agents. Adhere strictly to the principle of least privilege, granting only the minimum access required for their functions.

### 4.3. Detector: Agent with No Delegated Authentication

* **Title:** Agent Lacking Delegated Authentication
* **Severity Label:** High
* **Category Label:** Posture
* **Platform Label:** [Agent Platform Name] e.g. MS Copilot Studio or ServiceNow
* **Impact:** X agents
* **Description:** We've detected agents that are operating without delegated authentication to the applications they connect to. This configuration means the agent might inherit permissions from the service account or OAuth application it utilizes, potentially granting human users indirect access to resources they typically wouldn't be authorized to access.
* **Remediation:** Enable delegated permission for these agents to ensure permissions are explicitly managed and aligned with user entitlements. This will mitigate the risk of unintended access through inherited permissions.

### 4.4. Detector: Agent Dormancy

* **Title:** Dormant Agent Detected
* **Severity Label:** Medium
* **Category Label:** Posture
* **Platform Label:** [Agent Platform Name] e.g. MS Copilot Studio or ServiceNow
* **Impact:** X agents
* **Description:** We've identified agents that have shown no activity for over 30 days. Specifically, this indicates agents that have not engaged in any chat interactions within the last month. Dormant agents can become a security liability if compromised, as their inactivity might delay detection of malicious use.
* **Remediation:** Review the identified dormant agents to determine their necessity. If an agent is no longer required, deactivate or remove it to reduce potential attack surfaces.

### 4.5. Detector: Access to Sensitive Knowledge Bases

* **Title:** Agent Access to Sensitive Knowledge Bases
* **Severity Label:** High
* **Category Label:** Posture
* **Platform Label:** [Agent Platform Name] e.g. MS Copilot Studio or ServiceNow
* **Impact:** X agents
* **Description:** We detected agents with access to sensitive knowledge bases, [name] [link-to-sensitive-kb]. This raises a concern regarding potential data exposure if these agents are compromised or mishandle sensitive information.
* **Remediation:** Conduct an immediate review of these agents' access permissions to sensitive knowledge bases. Implement stricter access controls, ensuring that agents only have access to the specific information required for their designated functions.

---

## 5. Success Metrics

* **Adoption:** Number of security recommendations actioned (e.g., marked as "In Progress" or "Resolved") per week.
* **Effectiveness:** 25% reduction in the number of active "Critical" and "High" severity agent vulnerabilities within the first quarter post-launch.
* **Efficiency:** Reduction in the average time from vulnerability detection to remediation ticket creation.
* **User Satisfaction:** Positive feedback from Security Analysts and IT Admins via surveys or interviews (e.g., a Net Promoter Score of > 40).

---

## 6. Out of Scope

* **Automated Remediation:** This version will focus on detection and recommendation. Automatic remediation (e.g., automatically revoking permissions) will not be included in V1.
* **Custom Detector Configuration:** Users will not be able to create their own detection rules or modify the logic of the existing detectors in this initial release.
* **Detailed Forensic Logs:** While we will identify the issue, providing deep forensic logs for each finding is out of scope for V1.
