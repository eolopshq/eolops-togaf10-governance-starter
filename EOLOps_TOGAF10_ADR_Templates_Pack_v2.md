# EOLOps V2.1 — Clean-Room TOGAF 10 ADR / TDR & Governance Markdown Pack
**Version:** 2.1 (CMMI Level 5 & TOGAF 10 ADM Aligned) | **License:** Internal Organizational Use
**Official Desks:** advisory@eolops.com · security@eolops.com · https://eolops.com · https://app.eolops.com
**Global + India Compliance Ready:** GxP (21 CFR Part 11 / EU Annex 11) · GDPR · HIPAA · India DPDP Act 2023 · CERT-In 2022 · IT Act 2000 (Sec 43A) · SOX · ISO/IEC 27001 · NIS2 · EU AI Act · IEC 62443

---
## Included Production Templates (Git / Confluence / Azure DevOps Ready)
1. **Template 1 (ADR-RET):** Full Application Retirement & Validated WORM Archival (Dedicated Infrastructure)
2. **Template 2 (ADR-CON):** ERP / BI / Identity Consolidation & Surgical Shared Unlink (SAP ECC 2027 / Shared Host)
3. **Template 3 (TDR-REM):** In-Place EOL Technical Remediation / Cloud Replatform (OS/DB Cliff Mitigation)
4. **Template 4 (ARB-SIGN):** Architecture Review Board (ARB / TDA) Sign-Off & Global/India Compliance Checklist

## TEMPLATE 1: ADR-RET — Full Application Retirement (Dedicated Decommission)
| Field | Specification |
| :--- | :--- |
| **ADR ID** | `ADR-2027-RET-001` |
| **Application & CMDB ID** | `[Application Name]` (`APP-XXX`) |
| **Business Unit** | `[Digital & Data / Mfg & Supply Chain / R&D & QA / Commercial / Corporate / Energy-OT]` |
| **Compliance Regimes** | `[GxP / GDPR / HIPAA / India DPDP Act 2023 / CERT-In 2022 / SOX / ISO 27001]` |
| **Infra Sharing Mode** | `Dedicated (Full Decommission)` |
| **Status / Date** | `Proposed -> ARB Approved` · `YYYY-MM-DD` |

### Mandatory 3-Option Evaluation Matrix
| Criterion | Option 1: Retire + WORM (RECOMMENDED) | Option 2: Replatform / Upgrade | Option 3: Tactical Retain |
| :--- | :--- | :--- | :--- |
| **3-Year Total Cost** | `$42,000` (One-time archive + decom) | `$485,000` (Build + 3-yr cloud run) | `$645,000` (Run + ESU penalties) |
| **Net 3-Year Savings** | **`+$513,000` (88% run-rate cut)** | `+$70,000` Marginal | `$0` (Escalating ESU drain) |
| **Audit Risk** | **LOW** (Validated SHA-256 WORM) | MEDIUM (Full Re-Validation) | CRITICAL (Open Audit Finding) |
| **Timeline** | **Wave 1 (60-90 Days)** | Wave 2-3 (6-9 Months) | Defers cliff 12 mos |

### Mandatory Execution Guardrails
- **Archival / Erasure Gate:** Final Full DB Backup -> Immutable WORM (`SHA-256`) -> 180-Day SIEM logs (`CERT-In 2022`) -> Lawful PII erasure (`India DPDP Act 2023 / GDPR`).
- **Zero-Disruption Gate:** NOC Monitoring Blackout -> **14-Day Scream Test** -> Terminate Dedicated VMs/DBs -> Clean DNS/Firewall/AD/Repos -> Set CMDB `Retired` -> Cancel Vendor PO -> Close **SRPE**.

## TEMPLATE 2: ADR-CON — ERP / Platform Consolidation & Surgical Shared Unlink
- **Target Scope:** Legacy BI Warehouses, SAP ECC 6.0 Satellites, Legacy ADFS Proxies.
- **STRICT ZERO-OUTAGE RULE:** When `Infra Sharing Mode = Shared (Unlink Only)`, NEVER power off the shared host. Repoint Control-M/Autosys/API feeds, drop legacy schema, revoke app DB/AD service accounts, uninstall binaries, and unlink CI relationship in CMDB while keeping host `Operational`.

## TEMPLATE 3: TDR-REM — In-Place EOL Technical Remediation / Cloud Replatform
- **Target Architecture:** Upgrade OS (`Win 2016 -> Win 2022 / RHEL 9`), DB (`SQL/Oracle -> Managed PaaS`), enforce TLS 1.3 & Entra ID/OIDC, validate ADS Domain 8 Port Flow Matrix, and retire legacy compute post-14-day Scream Test.

## TEMPLATE 4: ARB / TDA SIGN-OFF & GLOBAL + INDIA COMPLIANCE GATE
| Governance Role | Approver Name | Decision | ITSM Ticket & Date |
| :--- | :--- | :--- | :--- |
| **Principal Enterprise Architect** | `[Name]` | `[ ] Approved` | `[CHG-XXXX / YYYY-MM-DD]` |
| **Business System Owner (BSO)** | `[Name]` | `[ ] Approved` | `[RITM-XXXX / YYYY-MM-DD]` |
| **InfoSec / CISO Representative** | `[Name]` | `[ ] Approved` | `[RITM-XXXX / YYYY-MM-DD]` |
| **Quality / Privacy (GxP / DPDP / GDPR)** | `[Name]` | `[ ] Approved` | `[RITM-XXXX / YYYY-MM-DD]` |
| **FinOps / Procurement Lead** | `[Name]` | `[ ] Approved` | `[PO-XXXX / YYYY-MM-DD]` |

### Pre-Closure Compliance Checklist
- [ ] **GxP (21 CFR Part 11 / Annex 11):** Validated 10-yr WORM archive + SHA-256 hash + QA e-signature.
- [ ] **India DPDP Act 2023 & IT Act 2000 (Sec 43A/SPDI):** Non-statutory PII erased + DPO certificate.
- [ ] **CERT-In 2022 Directions (India):** 180-day immutable ICT/auth logs archived pre-IAM revoke.
- [ ] **GDPR / CCPA / SOX / HIPAA:** RoPA updated, 7-yr financial archive or NIST SP 800-88 wipe complete.
- [ ] **CMDB & FinOps Closure:** CMDB status = `Retired` and vendor maintenance PO formally terminated.
