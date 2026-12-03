<a id="top"></a>

<div align="center">

# 🛡️ Solari Technologies Ltd.

### ISMS Leadership, Roles, Responsibilities & Authorities

**ISO/IEC 27001:2022 ISMS Implementation**

![DOC%20ID](https://img.shields.io/badge/DOC%20ID-SOL--GRC--ISMS--003-1B2A41?style=for-the-badge&logo=readthedocs&logoColor=white) ![VERSION](https://img.shields.io/badge/VERSION-1.0-374151?style=for-the-badge&logo=git&logoColor=white) ![STATUS](https://img.shields.io/badge/STATUS-DRAFT%20%E2%80%93%20PENDING%20REVIEW-6B7280?style=for-the-badge) ![TYPE](https://img.shields.io/badge/TYPE-SIMULATED%20GRC%20PORTFOLIO-9CA3AF?style=for-the-badge)

![ISO%2FIEC](https://img.shields.io/badge/ISO%2FIEC-27001%3A2022-1B2A41?style=flat-square) ![CLAUSES](https://img.shields.io/badge/CLAUSES-5.1%20%C2%B7%205.2%20%C2%B7%205.3-1B2A41?style=flat-square) ![ROLES](https://img.shields.io/badge/ROLES-11-1B2A41?style=flat-square) ![RACI%20ACTIVITIES](https://img.shields.io/badge/RACI%20ACTIVITIES-14-1B2A41?style=flat-square) ![EVIDENCE%20ITEMS](https://img.shields.io/badge/EVIDENCE%20ITEMS-10%20(0%20COLLECTED)-6B7280?style=flat-square) ![MANAGEMENT%20APPROVAL](https://img.shields.io/badge/MANAGEMENT%20APPROVAL-NOT%20OBTAINED-6B7280?style=flat-square)

[Governance Structure](#5-isms-governance-structure) · [Roles Register](#6-isms-roles-and-responsibilities-register) · [RACI Matrix](#8-raci-responsibility-matrix) · [Escalation](#10-risk-escalation-and-decision-authority) · [Evidence](#13-leadership-and-governance-evidence-register) · [ISO Mapping](#14-isoiec-270012022-requirements-mapping)

</div>

## Working Paper Information

| Field                | Detail                                          | Field               | Detail                                               |
|----------------------|-------------------------------------------------|---------------------|------------------------------------------------------|
| **Working paper**    | WP-ISMS-03                                      | **Document ID**     | SOL-GRC-ISMS-003                                     |
| **Prepared by**      | Simon Etim, GRC Analyst & Assessment Lead       | **Version**         | 1.0                                                  |
| **Reviewed by**      | Pending simulated review (Chinedu Okafor, CISO) | **Status**          | Draft – Pending Review                               |
| **Date prepared**    | 4 December 2026                                 | **Classification**  | Public – Simulated GRC Portfolio Project             |
| **Framework**        | ISO/IEC 27001:2022                              | **Project**         | ISO/IEC 27001:2022 ISMS Implementation               |
| **Source documents** | SOL-GRC-ISMS-001, SOL-GRC-ISMS-002              | **Related project** | Project 01, Enterprise Cybersecurity Risk Management |

> [!IMPORTANT]
> These governance arrangements are **proposed for the portfolio simulation**. All management and operational assignments are hypothetical, and no actual management approval has been obtained. See the [Portfolio Disclaimer](#portfolio-disclaimer).

---

## Contents

1. [Executive Summary](#1-executive-summary)
2. [Purpose](#2-purpose)
3. [Scope](#3-scope)
4. [Management Leadership and Commitment](#4-management-leadership-and-commitment)
5. [ISMS Governance Structure](#5-isms-governance-structure)
6. [ISMS Roles and Responsibilities Register](#6-isms-roles-and-responsibilities-register)
7. [Detailed Roles and Authorities](#7-detailed-roles-and-authorities)
8. [RACI Responsibility Matrix](#8-raci-responsibility-matrix)
9. [Integration with Enterprise Risk Management](#9-integration-with-enterprise-risk-management)
10. [Risk Escalation and Decision Authority](#10-risk-escalation-and-decision-authority)
11. [ISMS Governance Meeting Schedule](#11-isms-governance-meeting-schedule)
12. [Management Reporting Requirements](#12-management-reporting-requirements)
13. [Leadership and Governance Evidence Register](#13-leadership-and-governance-evidence-register)
14. [ISO/IEC 27001:2022 Requirements Mapping](#14-isoiec-270012022-requirements-mapping)
15. [Review and Continual Improvement](#15-review-and-continual-improvement)
16. [Document Review and Approval](#16-document-review-and-approval)
17. [Document Control](#17-document-control)

---

## 1. Executive Summary

Effective information security governance requires management commitment, clearly defined responsibilities, adequate resources and accountability across all organisational functions.

This document establishes a proposed governance structure for the Information Security Management System (ISMS) of Solari Technologies Ltd., a simulated technology and IT consulting organisation with approximately 150 employees based in Lagos, Nigeria.

The governance framework establishes how information security decisions, risk ownership, control implementation, compliance obligations and performance monitoring would be managed.

---

## 2. Purpose

The objectives of this document are to:

- Establish management accountability for information security.
- Define ISMS roles, responsibilities and authorities.
- Integrate information security into business operations.
- Establish clear reporting and escalation mechanisms.
- Define risk ownership and acceptance responsibilities.
- Promote continual improvement of the ISMS.
- Support alignment with ISO/IEC 27001:2022 leadership requirements.

---

## 3. Scope

This governance framework applies to personnel, business functions, information assets, technology infrastructure and relevant third-party relationships falling within the proposed ISMS scope established in SOL-GRC-ISMS-001.

Stakeholder responsibilities are informed by the Interested Parties and Requirements Register, SOL-GRC-ISMS-002.

---

## 4. Management Leadership and Commitment

Top management is responsible for providing strategic direction and oversight of the ISMS.

The proposed management commitments include:

- Aligning information security objectives with business strategy.
- Approving the information security policy.
- Providing adequate financial, technical and human resources.
- Integrating information security requirements into business processes.
- Establishing accountability for information security risks.
- Supporting security awareness and competence development.
- Reviewing ISMS performance.
- Promoting continual improvement.
- Ensuring significant information security risks receive appropriate management attention.

> [!NOTE]
> These commitments are proposed for the portfolio simulation. No actual management approval has been obtained.

---

## 5. ISMS Governance Structure

The proposed governance structure establishes three functional levels of accountability.

```mermaid
flowchart TD
    A["Strategic Governance<br/>Top management"] --> B["Risk and Compliance Oversight<br/>CISO and GRC function"]
    B --> C["Operational Implementation<br/>Managers, administrators,<br/>security personnel, process owners"]
    D["Independent Assurance<br/>Independent Internal Auditor"] -.->|"evaluates, without<br/>operational responsibility"| C

    classDef lvl1 fill:#1B2A41,stroke:#111827,color:#ffffff
    classDef lvl2 fill:#374151,stroke:#111827,color:#ffffff
    classDef lvl3 fill:#6B7280,stroke:#374151,color:#ffffff
    classDef aud fill:#E5E7EB,stroke:#6B7280,color:#1F2937,stroke-dasharray:5 3
    class A lvl1
    class B lvl2
    class C lvl3
    class D aud
```

### 5.1 Strategic Governance

Top management provides strategic direction, approves policies, allocates resources and oversees significant information security risks.

### 5.2 Risk and Compliance Oversight

The CISO and GRC function coordinate information security governance, monitor risks and compliance obligations, evaluate control performance and report ISMS performance to management.

### 5.3 Operational Implementation

Departmental managers, system administrators, security personnel and process owners implement and maintain controls within their respective areas.

> [!TIP]
> Independent assurance activities evaluate the effectiveness of these arrangements without assuming operational responsibility for the controls being audited.

---

## 6. ISMS Roles and Responsibilities Register

| Role ID     | Proposed role                      | Assigned individual        | Primary responsibility                                        |
|-------------|------------------------------------|----------------------------|---------------------------------------------------------------|
| **GOV‑001** | Chief Executive Officer            | Executive role – simulated | Strategic accountability and resource approval                |
| **GOV‑002** | Chief Information Security Officer | Chinedu Okafor             | ISMS oversight and performance reporting                      |
| **GOV‑003** | GRC Analyst & Assessment Lead      | Simon Etim                 | Risk assessment, compliance monitoring and ISMS documentation |
| **GOV‑004** | IT Operations Manager              | Tunde Adebayo              | Infrastructure security and IT risk ownership                 |
| **GOV‑005** | Managed Services Manager           | Emeka Obi                  | Client service security and operational risk management       |
| **GOV‑006** | Cybersecurity Team Lead            | Amaka Nwosu                | Security monitoring and technical control assurance           |
| **GOV‑007** | Compliance Manager                 | Funke Oladipo              | Compliance obligations and third-party governance             |
| **GOV‑008** | Human Resources Manager            | Ngozi Eze                  | Personnel security and awareness                              |
| **GOV‑009** | Finance Manager                    | Ibrahim Bello              | Financial control and resource planning                       |
| **GOV‑010** | Independent Internal Auditor       | Proposed independent role  | Objective ISMS and control assurance                          |
| **GOV‑011** | Employees and contractors          | In-scope personnel         | Compliance with applicable security requirements              |

> [!NOTE]
> All management and operational assignments are hypothetical. Simon Etim is the portfolio author and performs the GRC assessment role within the simulation.

---

## 7. Detailed Roles and Authorities

*Select a role to see its responsibilities and authority.*

<details open>
<summary><b>7.1 Chief Executive Officer</b> · GOV‑001</summary>

<br>

**Responsibilities**

- Provide strategic direction for the ISMS.
- Approve information security policy and objectives.
- Authorise appropriate resources.
- Review significant information security risks.
- Ensure security governance supports organisational objectives.

**Authority**

- Approve strategic information security initiatives.
- Authorise major security investments.
- Approve exceptional risk acceptance decisions within the proposed governance framework.

</details>

<details>
<summary><b>7.2 Chief Information Security Officer</b> · GOV‑002</summary>

<br>

**Responsibilities**

- Oversee ISMS establishment, implementation and maintenance.
- Coordinate information security governance.
- Monitor ISMS conformity with applicable requirements.
- Report ISMS performance to top management.
- Escalate significant information security risks.
- Coordinate security improvement initiatives.

**Authority**

- Request security-related information from departments.
- Recommend corrective and preventive measures.
- Escalate risks and control weaknesses.
- Coordinate security incident management activities.

</details>

<details>
<summary><b>7.3 GRC Analyst & Assessment Lead</b> · GOV‑003</summary>

<br>

**Responsibilities**

- Develop and maintain risk assessment documentation.
- Maintain the enterprise cybersecurity risk register.
- Coordinate risk treatment planning.
- Assess alignment with ISO/IEC 27001 requirements.
- Maintain compliance and control registers.
- Coordinate Statement of Applicability development.
- Review control evidence and document assessment findings.
- Monitor remediation activities.
- Prepare governance and risk reports.
- Support internal audit and management review preparation.

**Authority**

- Request relevant assessment evidence.
- Recommend risk ratings and treatment options.
- Identify and escalate control deficiencies.
- Recommend corrective actions and governance improvements.

**Limitations**

The GRC Analyst does not independently approve organisational risk acceptance, certify ISMS compliance or authorise expenditure.

</details>

<details>
<summary><b>7.4 IT Operations Manager</b> · GOV‑004</summary>

<br>

**Responsibilities**

- Maintain secure IT infrastructure.
- Manage identity and access controls.
- Oversee patch and configuration management.
- Maintain backup and recovery capabilities.
- Implement assigned technical risk treatments.
- Provide technical control evidence.

</details>

<details>
<summary><b>7.5 Managed Services Manager</b> · GOV‑005</summary>

<br>

**Responsibilities**

- Protect client information and managed environments.
- Maintain secure remote management services.
- Monitor client service-related information security risks.
- Support contractual information security requirements.
- Implement assigned operational risk treatments.

</details>

<details>
<summary><b>7.6 Cybersecurity Team Lead</b> · GOV‑006</summary>

<br>

**Responsibilities**

- Coordinate security monitoring and incident detection.
- Support vulnerability management.
- Review technical security control effectiveness.
- Maintain security monitoring evidence.
- Escalate significant security incidents and control weaknesses.
- Support security risk reassessments.

</details>

<details>
<summary><b>7.7 Compliance Manager</b> · GOV‑007</summary>

<br>

**Responsibilities**

- Maintain the compliance obligations register.
- Monitor applicable legal, regulatory and contractual requirements.
- Coordinate third-party security governance.
- Support policy development and compliance reporting.
- Escalate identified compliance gaps.

</details>

<details>
<summary><b>7.8 Human Resources Manager</b> · GOV‑008</summary>

<br>

**Responsibilities**

- Coordinate personnel security requirements.
- Support employee onboarding and offboarding controls.
- Maintain security awareness and training records.
- Protect employee personal information.
- Coordinate relevant disciplinary processes.

</details>

<details>
<summary><b>7.9 Finance Manager</b> · GOV‑009</summary>

<br>

**Responsibilities**

- Support information security budget planning.
- Maintain financial transaction controls.
- Review financial implications of proposed risk treatments.
- Support financial fraud prevention.
- Monitor approved security expenditure.

</details>

<details>
<summary><b>7.10 Independent Internal Auditor</b> · GOV‑010</summary>

<br>

**Responsibilities**

- Conduct objective ISMS audits.
- Assess control design and operating effectiveness.
- Review supporting audit evidence.
- Document audit findings.
- Report findings to appropriate management.
- Validate corrective action closure where assigned.

> [!NOTE]
> The auditor must maintain appropriate objectivity and independence from the activities being audited.

</details>

<details>
<summary><b>7.11 Employees and Contractors</b> · GOV‑011</summary>

<br>

**Responsibilities**

- Comply with applicable security policies.
- Protect organisational and client information.
- Report suspected security incidents.
- Complete required security awareness training.
- Follow approved access and information handling procedures.

</details>

---

## 8. RACI Responsibility Matrix

| Letter | Meaning                                  |
|:------:|------------------------------------------|
| **R**  | Responsible for performing the activity  |
| **A**  | Accountable for the activity or decision |
| **C**  | Consulted before decisions are made      |
| **I**  | Informed of progress or outcomes         |

| Activity                         |  CEO  | CISO  | GRC |   IT    | Risk Owner | Compliance | Auditor |
|----------------------------------|:-----:|:-----:|:---:|:-------:|:----------:|:----------:|:-------:|
| ISMS strategic direction         | **A** |   R   |  C  |    I    |     C      |     C      |    I    |
| Security policy approval         | **A** |   R   |  R  |    C    |     C      |     C      |    I    |
| ISMS conformity oversight        |   I   | **A** |  R  |    C    |     C      |     C      |    I    |
| Risk assessment                  |   I   |   C   |  R  |    C    |   **A**    |     C      |    I    |
| Risk register maintenance        |   I   | **A** |  R  |    C    |     C      |     C      |    I    |
| Risk treatment planning          |   I   |   C   |  R  |    C    |   **A**    |     C      |    I    |
| IT control implementation        |   I   |   C   |  C  | **R/A** |     C      |     I      |    I    |
| Risk treatment approval          |   I   |   C   |  C  |    C    |  **R/A**   |     C      |    I    |
| Statement of Applicability       |   I   | **A** |  R  |    C    |     C      |     C      |    I    |
| Compliance monitoring            |   I   |   C   |  R  |    C    |     C      |   **A**    |    I    |
| ISMS internal audit              |   I   |   C   |  C  |    C    |     C      |     C      | **R/A** |
| Management review                | **A** |   R   |  R  |    C    |     C      |     C      |    I    |
| Corrective action implementation |   I   |   C   |  C  |    R    |   **A**    |     C      |    I    |
| ISMS performance reporting       |   I   | **A** |  R  |    C    |     C      |     C      |    I    |

*Each activity has exactly one accountable party (A or R/A). Risk Owner represents the designated owner of the relevant risk or business process, rather than a separate department.*

---

## 9. Integration with Enterprise Risk Management

The ISMS governance structure maintains continuity with Project 01 — Enterprise Cybersecurity Risk Management.

| Risk ID     | Risk scenario                         |  Inherent score  | Proposed risk owner |
|-------------|---------------------------------------|:----------------:|---------------------|
| **RSK‑002** | Identity infrastructure compromise    | 🔴 20 – Critical | Tunde Adebayo       |
| **RSK‑004** | Remote management platform compromise | 🔴 20 – Critical | Emeka Obi           |
| **RSK‑005** | Cloud infrastructure compromise       | 🔴 20 – Critical | Tunde Adebayo       |
| **RSK‑014** | Privileged credential compromise      | 🔴 20 – Critical | Amaka Nwosu         |

These scenarios receive prioritised governance oversight.

Risk owners are responsible for reviewing assigned risks, agreeing treatment requirements, monitoring progress and documenting risk decisions.

The GRC function coordinates the process but does not replace business risk ownership.

> [!WARNING]
> Existing risk scores remain simulated inherent risk estimates. Current residual risk remains unassessed pending control validation.

---

## 10. Risk Escalation and Decision Authority

```mermaid
flowchart TD
    S["Risk scored<br/>(Likelihood × Impact)"] --> L1["Low · 1–4<br/>Routine monthly review"]
    S --> L2["Medium · 5–9<br/>Within 10 business days"]
    S --> L3["High · 10–16<br/>Within 3 business days"]
    S --> L4["Critical · 17–25<br/>Within 24 hours"]
    L1 --> A1["Risk owner"]
    L2 --> A2["Risk owner with<br/>GRC consultation"]
    L3 --> A3["Risk owner with<br/>CISO oversight"]
    L4 --> A4["Risk owner and<br/>executive management"]

    classDef s fill:#1B2A41,stroke:#111827,color:#ffffff
    classDef low fill:#1E8E3E,stroke:#14532D,color:#ffffff
    classDef med fill:#FFC000,stroke:#92400E,color:#1F2937
    classDef high fill:#E36C0A,stroke:#7C2D12,color:#ffffff
    classDef crit fill:#C00000,stroke:#7F1D1D,color:#ffffff
    classDef a fill:#E5E7EB,stroke:#6B7280,color:#1F2937
    class S s
    class L1 low
    class L2 med
    class L3 high
    class L4 crit
    class A1,A2,A3,A4 a
```

| Risk classification | Score | Proposed escalation timeframe | Decision authority                  |
|:-------------------:|:-----:|-------------------------------|-------------------------------------|
|     🟢 **Low**      |  1–4  | Routine monthly review        | Risk owner                          |
|    🟡 **Medium**    |  5–9  | Within 10 business days       | Risk owner with GRC consultation    |
|     🟠 **High**     | 10–16 | Within 3 business days        | Risk owner with CISO oversight      |
|   🔴 **Critical**   | 17–25 | Within 24 hours               | Risk owner and executive management |

**Risk acceptance decisions must document:**

- Risk identifier and description.
- Current risk assessment.
- Treatment options considered.
- Business justification.
- Relevant legal and contractual constraints.
- Compensating controls where applicable.
- Risk owner approval.
- Additional management authorisation where required.
- Acceptance expiry date and review requirements.

> [!WARNING]
> Risk acceptance cannot override applicable mandatory legal or contractual obligations.

> [!NOTE]
> All escalation timeframes and approval arrangements are proposed simulation assumptions and require formal approval for operational use.

---

## 11. ISMS Governance Meeting Schedule

| Governance activity                     | Proposed frequency                      | Responsible role             |
|-----------------------------------------|-----------------------------------------|------------------------------|
| Security operations review              | Weekly                                  | Cybersecurity Team Lead      |
| Risk treatment progress review          | Monthly                                 | GRC Analyst                  |
| Compliance obligations review           | Quarterly                               | Compliance Manager           |
| Information Security Steering Committee | Quarterly                               | CISO                         |
| Executive risk reporting                | Quarterly                               | CISO                         |
| ISMS management review                  | Annually and when necessary             | Top management               |
| Internal audit                          | According to risk-based audit programme | Independent Internal Auditor |
| Roles and responsibilities review       | Annually and following material changes | CISO                         |

---

## 12. Management Reporting Requirements

ISMS performance reporting should cover:

- Inherent and assessed residual risk exposure.
- Critical and High risks requiring attention.
- Risk treatment progress.
- Overdue remediation activities.
- Security incidents and significant control weaknesses.
- Compliance obligations and identified gaps.
- Internal audit findings.
- Corrective action status.
- Information security objectives and performance indicators.
- Resource requirements and improvement opportunities.

> [!IMPORTANT]
> Reports must clearly distinguish verified evidence, assumptions, estimates and outstanding validation activities.

---

## 13. Leadership and Governance Evidence Register

| Evidence status                          | Items  | Distribution (10 items) |
|------------------------------------------|:------:|:-----------------------:|
| 🟡 Drafted – simulated                   |   2    |      `▓▓░░░░░░░░`       |
| ⚪ Pending                               |   8    |      `▓▓▓▓▓▓▓▓░░`       |
| ✅ Collected and independently validated |   0    |      `░░░░░░░░░░`       |
| **Total**                                | **10** |      `▓▓▓▓▓▓▓▓▓▓`       |

*Each block represents one of the 10 evidence items.*

| Evidence ID     | Required evidence                        | ISO reference | Proposed owner   |         Status         |
|-----------------|------------------------------------------|:-------------:|------------------|:----------------------:|
| **EVD‑GOV‑001** | Approved information security policy     |      5.2      | CEO / CISO       |       ⚪ Pending       |
| **EVD‑GOV‑002** | ISMS roles and responsibilities register |      5.3      | CISO             | 🟡 Drafted – simulated |
| **EVD‑GOV‑003** | RACI responsibility matrix               |      5.3      | GRC Analyst      | 🟡 Drafted – simulated |
| **EVD‑GOV‑004** | Security resource allocation records     |      5.1      | CEO / Finance    |       ⚪ Pending       |
| **EVD‑GOV‑005** | Security objectives approval records     |   5.1 / 6.2   | CISO             |       ⚪ Pending       |
| **EVD‑GOV‑006** | Governance meeting minutes               |   5.1 / 9.3   | CISO             |       ⚪ Pending       |
| **EVD‑GOV‑007** | ISMS performance reports                 |   5.3 / 9.1   | GRC Analyst      |       ⚪ Pending       |
| **EVD‑GOV‑008** | Risk treatment approval records          |     6.1.3     | Risk owners      |       ⚪ Pending       |
| **EVD‑GOV‑009** | Responsibility communication records     |   5.3 / 7.4   | CISO / HR        |       ⚪ Pending       |
| **EVD‑GOV‑010** | Internal audit independence records      |      9.2      | Internal Auditor |       ⚪ Pending       |

> [!WARNING]
> No actual supporting evidence has been collected or independently validated.

---

## 14. ISO/IEC 27001:2022 Requirements Mapping

| Reference        | Requirement area                                | Proposed implementation                              |       Assessment status       |
|------------------|-------------------------------------------------|------------------------------------------------------|:-----------------------------:|
| **Clause 5.1**   | Leadership and commitment                       | Management accountability and resource governance    |     ✅ Design documented      |
| **Clause 5.2**   | Information security policy                     | Policy approval and communication process            | ⚪ Policy development pending |
| **Clause 5.3**   | Roles, responsibilities and authorities         | Role register, reporting structure and RACI matrix   |     ✅ Design documented      |
| **Annex A.5.2**  | Information security roles and responsibilities | Defined security responsibilities                    |          ⚪ Proposed          |
| **Annex A.5.3**  | Segregation of duties                           | Separation of implementation, approval and assurance |          ⚪ Proposed          |
| **Annex A.5.4**  | Management responsibilities                     | Management oversight and personnel accountability    |          ⚪ Proposed          |
| **Annex A.5.35** | Independent review of information security      | Independent assurance arrangements                   |          ⚪ Proposed          |

> [!NOTE]
> The mapping demonstrates intended alignment. It does not establish actual conformity or control implementation. Annex A control applicability will be formally evaluated during Statement of Applicability development.

---

## 15. Review and Continual Improvement

The governance framework should be reviewed following:

- Material organisational restructuring.
- Changes in legal or contractual obligations.
- Significant security incidents.
- Changes to information security risk exposure.
- Internal or external audit findings.
- Changes in leadership or assigned responsibilities.
- Management review recommendations.

Identified weaknesses should be recorded, assigned to responsible owners and monitored through the corrective action process.

---

## 16. Document Review and Approval

| Role               | Individual              |        Review status        |
|--------------------|-------------------------|:---------------------------:|
| Document author    | Simon Etim              |      🟢 Draft prepared      |
| ISMS oversight     | Chinedu Okafor          | 🟡 Pending simulated review |
| IT Operations      | Tunde Adebayo           | 🟡 Pending simulated review |
| Compliance         | Funke Oladipo           | 🟡 Pending simulated review |
| Executive approval | Chief Executive Officer |       ⚪ Not obtained       |

---

## 17. Document Control

| Version | Date            | Description                                                                         |
|:-------:|-----------------|-------------------------------------------------------------------------------------|
|   1.0   | 4 December 2026 | Initial simulated ISMS leadership, roles, responsibilities and authorities document |

### Related Documents

| Document                                                        | File                                                  |
|-----------------------------------------------------------------|-------------------------------------------------------|
| SOL-GRC-ISMS-001 — ISMS Scope                                   | Not yet in this repository                            |
| SOL-GRC-ISMS-002 — Interested Parties and Requirements Register | Not yet in this repository                            |
| SOL-GRC-RA-005 — Enterprise Cybersecurity Risk Register         | [View](SOL-GRC-RA-005-Cybersecurity-Risk-Register.md) |
| SOL-GRC-RA-007 — Enterprise Cybersecurity Risk Treatment Plan   | [View](SOL-GRC-RA-007-Risk-Treatment-Plan.md)         |

---

## Portfolio Disclaimer

> [!CAUTION]
> Prepared by Simon Etim as an independent, simulated GRC portfolio project. All roles, assignments, authorities, escalation arrangements and governance schedules are hypothetical. This document does not represent actual management approval, verified ISMS conformity, ISO/IEC 27001 certification or any official decision of Solari Technologies Ltd.

<div align="right">

[Back to top](#top)

</div>
