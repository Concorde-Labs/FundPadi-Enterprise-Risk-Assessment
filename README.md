# FundPadi | Enterprise Risk Assessment

## Project Overview

This project presents an independent, scenario-based Enterprise Risk Assessment of FundPadi Digital Financial Services Ltd., a financial technology company providing digital payments, electronic fund transfers and merchant collection services in Nigeria.

The assessment was conducted to identify significant risks, evaluate security control weaknesses, quantify potential financial exposure and recommend practical risk treatment strategies that support informed management decisions.

**Industry:** Financial Technology (FinTech)  
**Project Type:** Individual Enterprise Risk Assessment  
**Completed:** November 2026

## Business Context

FundPadi's rapid business growth has outpaced the development of its risk management practices, raising concerns around information security, customer transactions and third-party service dependencies.

| Business Profile | Details |
|---|---|
| Headquarters | Lagos, Nigeria |
| Employees | 180 |
| Registered Users | 350,000 |
| Registered Merchants | 6,500 |

## Assessment Scope

The assessment focused on three critical business assets:

- Customer database
- Mobile application
- Third-party cloud infrastructure and services

## Frameworks & Methodology

The assessment was guided by:

- **ISO 31000:2018:** Risk identification, analysis, evaluation, treatment, monitoring and review.
- **ISO/IEC 27001:2022:** Information security risk assessment and Annex A control mapping.
- **5 × 5 Risk Matrix:** Qualitative risk scoring using likelihood and impact.
- **Quantitative Risk Analysis:** Financial exposure estimation using SLE, EF, ARO and ALE.

## Key Risk Findings

| Risk ID | Risk Area | Current Score | Risk Level |
|---|---|---|---|
| R-01 | Customer Database Security | 20/25 | Critical |
| R-02 | Mobile Application Security | 20/25 | Critical |
| R-03 | Third-Party Vendor Service Disruption | 16/25 | High |

Significant findings included:

- Absence of multifactor authentication for administrator and customer accounts.
- Shared administrator credentials.
- Insufficient evidence of periodic privileged access reviews.
- Inadequate automated security monitoring.
- Increasing complaints of unauthorised customer transactions.
- Insufficient third-party security assurance and business continuity evidence.

All three risks exceeded the proposed risk acceptance threshold.

## Financial Exposure Analysis

Quantitative risk analysis was conducted to estimate the potential financial consequences of the identified risks.

| Risk ID | Single Loss Expectancy (SLE) | Annual Rate of Occurrence (ARO) | Annual Loss Expectancy (ALE) |
|---|---:|---:|---:|
| R-01 | ₦30,000,000 | 0.5 | ₦15,000,000 |
| R-02 | ₦12,000,000 | 1.5 | ₦18,000,000 |
| R-03 | ₦5,000,000 | 2.0 | ₦10,000,000 |
| **Total** | | | **₦43,000,000** |

The combined estimated Annual Loss Expectancy of **₦43 million** provides additional context for management's risk treatment and resource allocation decisions.

These figures represent scenario-based estimates, not confirmed financial losses.

## Risk Treatment & Control Recommendations

Risk mitigation was selected as the appropriate treatment strategy for all three identified risks.

| Recommended Control | ISO 27001 Annex A Reference |
|---|---|
| Multifactor authentication | A.8.5 |
| Individual administrator identities | A.5.16 |
| Secure management of authentication information | A.5.17 |
| Periodic access reviews | A.5.18 |
| Automated security and transaction monitoring | A.8.16 |
| Application security requirements and rate limiting | A.8.26 |
| Supplier security assessments | A.5.19 |
| Supplier security agreements | A.5.20 |
| Periodic supplier reviews | A.5.22 |
| ICT readiness for business continuity | A.5.30 |

## Projected Residual Risk

| Risk ID | Current Risk | Projected Residual Risk | Projected Reduction |
|---|---|---|---:|
| R-01 | Critical (20/25) | High (10/25) | 50% |
| R-02 | Critical (20/25) | High (10/25) | 50% |
| R-03 | High (16/25) | Medium (8/25) | 50% |

Although the recommended controls are projected to reduce each risk score by 50%, all three residual risks remain outside the proposed risk appetite.

Further treatment or formally authorised risk acceptance would therefore be required.

These projections are conditional on successful control implementation and verification of effectiveness.

## Key Risk Indicators (KRIs)

Six KRIs were developed to support continuous risk monitoring and early identification of increasing risk exposure.

| Key Risk Indicator | Proposed Warning Threshold | Monitoring Frequency |
|---|---|---|
| Administrator accounts without MFA | Above 0% | Weekly |
| Unexplained suspicious administrator logins | 1 or more | Daily |
| Confirmed unauthorised transactions | More than 1 per 10,000 | Weekly |
| Customer accounts without MFA | Above 0% after rollout | Weekly |
| Unplanned service disruptions | More than 1 in 3 months | Monthly |
| Overdue vendor security reviews | Above 0% | Quarterly |

## Management Recommendations

- Prioritise immediate and parallel treatment of the two Critical risks.
- Strengthen authentication, privileged access management and security monitoring.
- Investigate reported unauthorised transactions.
- Improve third-party security oversight and business continuity arrangements.
- Establish clear risk ownership, implementation responsibilities and monitoring arrangements.
- Verify control effectiveness before confirming residual risk reductions.

## Project Deliverables

### 1. Enterprise Risk Assessment Workbook

A structured Excel workbook covering:

- Document control
- Risk assessment methodology
- Asset register
- Threat and vulnerability analysis
- Risk register
- Risk treatment plan
- Inherent risk heat map
- Residual risk assessment and heat map
- Financial exposure analysis
- KRI register
- Risk dashboard

[Enterprise Risk Assessment Workbook](https://github.com/Concorde-Labs/FundPadi-Enterprise-Risk-Assessment/blob/main/FundPadi%20Enterprise%20Risk%20Assessment--Workbook.xlsx)


### 2. Enterprise Risk Assessment Report

A 23-page management report documenting the assessment methodology, findings, financial exposure, recommended controls, residual risk projections and management recommendations.

[Enterprise Risk Assessment Report](https://github.com/Concorde-Labs/FundPadi-Enterprise-Risk-Assessment/blob/main/FUNDPADI%20DIGITAL%20FINANCIAL%20SERVICES%20LTD__FINAL%20REPORT.pdf)


### 3. Management Presentation

A 14-slide executive briefing translating technical risk findings into business impacts, treatment priorities and management decisions.

[Management Presentation](https://github.com/Concorde-Labs/FundPadi-Enterprise-Risk-Assessment/blob/main/FundPadi%20Management%20presentation%20slides.pdf)

## Skills Demonstrated

- Enterprise and operational risk management
- Qualitative and quantitative risk assessment
- Asset identification and data classification
- Threat and vulnerability analysis
- Risk register development
- Security control mapping
- Risk appetite and tolerance analysis
- Financial risk quantification
- Third-party risk management
- Key Risk Indicator development
- Risk treatment and remediation planning
- Executive reporting and stakeholder communication

## Assessment Limitations

The assessment was based on information supplied within the case study. Existing control effectiveness was not independently verified, the root cause of reported unauthorised transactions remained unconfirmed, and vendor assurance documentation was incomplete.

Financial estimates, residual risk projections and KRI thresholds remain subject to validation.

## Conclusion

This project demonstrates the practical application of enterprise risk management principles to information security and operational challenges within a financial technology environment.

The assessment integrates qualitative risk scoring, quantitative financial analysis, security control recommendations and ongoing monitoring to support risk-based management decisions.

## Author

**Concord Ekwonna**  

