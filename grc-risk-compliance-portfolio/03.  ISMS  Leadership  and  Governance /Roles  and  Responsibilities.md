<a id="top"></a>

<div align="center">

# 🛡️ Solari Technologies Ltd.

### ISMS Leadership, Roles, Responsibilities & Authorities

**Concise summary · ISO/IEC 27001:2022 ISMS Implementation**

![DOC%20ID](https://img.shields.io/badge/DOC%20ID-SOL--GRC--ISMS--003-1B2A41?style=for-the-badge) ![STATUS](https://img.shields.io/badge/STATUS-DRAFT%20%E2%80%93%20PENDING%20REVIEW-6B7280?style=for-the-badge) ![ISO%2FIEC](https://img.shields.io/badge/ISO%2FIEC-27001%3A2022-1B2A41?style=for-the-badge)

</div>

---

## Purpose

Defines who is accountable for information security at Solari Technologies Ltd. (simulated, about 150 employees, Lagos, Nigeria): management commitment, roles, authorities, risk ownership, escalation and independent assurance, aligned with ISO/IEC 27001:2022 clauses 5.1 to 5.3.

## Governance structure

```mermaid
flowchart TD
    A["Strategic Governance<br/>Top management"] --> B["Risk and Compliance Oversight<br/>CISO and GRC function"]
    B --> C["Operational Implementation<br/>Managers and process owners"]
    D["Independent Assurance<br/>Internal Auditor"] -.->|"evaluates"| C

    classDef l1 fill:#1B2A41,stroke:#111827,color:#ffffff
    classDef l2 fill:#374151,stroke:#111827,color:#ffffff
    classDef l3 fill:#6B7280,stroke:#374151,color:#ffffff
    classDef au fill:#E5E7EB,stroke:#6B7280,color:#1F2937
    class A l1
    class B l2
    class C l3
    class D au
```

## Roles register

| Role ID     | Role                               | Assigned individual        | Primary responsibility                                        |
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
> The GRC Analyst coordinates and advises but does not approve risk acceptance, certify ISMS compliance or authorise expenditure.

## RACI matrix

**R** Responsible · **A** Accountable · **C** Consulted · **I** Informed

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

## Risk escalation

| Risk classification | Score | Proposed escalation timeframe | Decision authority                  |
|:-------------------:|:-----:|-------------------------------|-------------------------------------|
|     🟢 **Low**      |  1–4  | Routine monthly review        | Risk owner                          |
|    🟡 **Medium**    |  5–9  | Within 10 business days       | Risk owner with GRC consultation    |
|     🟠 **High**     | 10–16 | Within 3 business days        | Risk owner with CISO oversight      |
|   🔴 **Critical**   | 17–25 | Within 24 hours               | Risk owner and executive management |

Risk acceptance must be documented and cannot override mandatory legal or contractual obligations. Timeframes are simulation assumptions.

## Governance evidence

| Evidence ID     | Required evidence                        |  ISO ref  | Owner            |         Status         |
|-----------------|------------------------------------------|:---------:|------------------|:----------------------:|
| **EVD‑GOV‑001** | Approved information security policy     |    5.2    | CEO / CISO       |       ⚪ Pending       |
| **EVD‑GOV‑002** | ISMS roles and responsibilities register |    5.3    | CISO             | 🟡 Drafted – simulated |
| **EVD‑GOV‑003** | RACI responsibility matrix               |    5.3    | GRC Analyst      | 🟡 Drafted – simulated |
| **EVD‑GOV‑004** | Security resource allocation records     |    5.1    | CEO / Finance    |       ⚪ Pending       |
| **EVD‑GOV‑005** | Security objectives approval records     | 5.1 / 6.2 | CISO             |       ⚪ Pending       |
| **EVD‑GOV‑006** | Governance meeting minutes               | 5.1 / 9.3 | CISO             |       ⚪ Pending       |
| **EVD‑GOV‑007** | ISMS performance reports                 | 5.3 / 9.1 | GRC Analyst      |       ⚪ Pending       |
| **EVD‑GOV‑008** | Risk treatment approval records          |   6.1.3   | Risk owners      |       ⚪ Pending       |
| **EVD‑GOV‑009** | Responsibility communication records     | 5.3 / 7.4 | CISO / HR        |       ⚪ Pending       |
| **EVD‑GOV‑010** | Internal audit independence records      |    9.2    | Internal Auditor |       ⚪ Pending       |

> [!WARNING]
> No evidence has been collected or independently validated.

## ISO/IEC 27001:2022 mapping

| Reference        | Requirement area                                | Proposed implementation                              |       Assessment status       |
|------------------|-------------------------------------------------|------------------------------------------------------|:-----------------------------:|
| **Clause 5.1**   | Leadership and commitment                       | Management accountability and resource governance    |     ✅ Design documented      |
| **Clause 5.2**   | Information security policy                     | Policy approval and communication process            | ⚪ Policy development pending |
| **Clause 5.3**   | Roles, responsibilities and authorities         | Role register, reporting structure and RACI matrix   |     ✅ Design documented      |
| **Annex A.5.2**  | Information security roles and responsibilities | Defined security responsibilities                    |          ⚪ Proposed          |
| **Annex A.5.3**  | Segregation of duties                           | Separation of implementation, approval and assurance |          ⚪ Proposed          |
| **Annex A.5.4**  | Management responsibilities                     | Management oversight and personnel accountability    |          ⚪ Proposed          |
| **Annex A.5.35** | Independent review of information security      | Independent assurance arrangements                   |          ⚪ Proposed          |

*The mapping shows intended alignment, not actual conformity.*

## Review status

| Role               | Individual              |           Status            |
|--------------------|-------------------------|:---------------------------:|
| Author             | Simon Etim              |      🟢 Draft prepared      |
| ISMS oversight     | Chinedu Okafor          | 🟡 Pending simulated review |
| Executive approval | Chief Executive Officer |       ⚪ Not obtained       |

---

> [!CAUTION]
> Prepared by Simon Etim as an independent, simulated GRC portfolio project. All roles and arrangements are hypothetical and do not represent actual approval, ISO/IEC 27001 certification or any decision of Solari Technologies Ltd.



[Back to top](#top)

</div>
