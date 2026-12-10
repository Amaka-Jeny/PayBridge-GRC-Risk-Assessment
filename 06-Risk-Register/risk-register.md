# Information Security Risk Register – PayBridge Technologies Ltd.

## 1. Introduction

This document presents the five information security risks identified and assessed in the PayBridge Technologies Ltd. GRC project.

Each risk is associated with an identified information asset and includes its threat scenario, vulnerability, existing controls, likelihood, CIA impact ratings, risk score, risk owner and recommended treatment.

## 2. Risk Scoring Approach

The assessment uses the following formulas:

- **Overall Impact** = Highest of Confidentiality, Integrity and Availability.
- **Risk Score** = Likelihood × Overall Impact.

### Risk Classification

| Risk Score | Risk Level |
|---|---|
| 1–9 | Low |
| 10–17 | Medium |
| 18–25 | High |

## 3. Risk Register Summary

| Risk ID | Information Asset | Likelihood | Impact | Score | Rating |
|---|---|---:|---:|---:|---|
| R-001 | Customer Personal & KYC Data | 4 | 5 | 20 | High |
| R-003 | Transaction Records Database | 3 | 5 | 15 | Medium |
| R-005 | Mobile Wallet Application | 4 | 5 | 20 | High |
| R-007 | Payment Processing Infrastructure | 4 | 5 | 20 | High |
| R-009 | Employee & Administrator Credentials | 4 | 4 | 16 | Medium |

**Overall Assessment:** Three High risks and two Medium risks were identified.

## 4. Detailed Risk Assessment

### R-001: Unauthorised Access to Customer Personal and KYC Data

- **Asset ID:** AST-001
- **Risk Owner:** Data Protection Officer
- **Responsible Party:** IT Security Lead

**Threat:** A scammer gains access to a customer support account and views customers' personal information.

**Vulnerability:** Support staff may be able to see more customer information than they need. Access checks may not happen regularly.

**Existing Controls:** Support accounts are expected to have separate logins and role-based access. Regular access checks still need to be confirmed.

**Likelihood:** 4 – Likely

**Likelihood Justification:** Phishing is a common way to steal login details. If a support account is taken over, customer records could be exposed.

**CIA Impact Ratings:**
- Confidentiality: 5
- Integrity: 3
- Availability: 2

**Overall Impact:** 5

**Risk Calculation:** 4 × 5 = 20

**Risk Rating:** High

**Treatment Strategy:** Mitigate

**Recommended Controls:**
- Turn on MFA for support accounts.
- Limit staff access to the information they need.
- Keep access logs and review access regularly.

**Target Timeline:** January 2027

**Present Status:** Open

### R-003: Unauthorised Modification of Transaction Records

- **Asset ID:** AST-002
- **Risk Owner:** Chief Technology Officer
- **Responsible Party:** Database Administrator

**Threat:** Someone changes transaction records without permission, which could lead to wrong balances or financial loss.

**Vulnerability:** Some database users may have more access than they need. Changes may not be reviewed quickly.

**Existing Controls:** Database logins and backups are assumed to be in place. Production access should be limited to approved staff.

**Likelihood:** 3 – Possible

**Likelihood Justification:** Payment platforms can be targeted by attackers. The risk depends on whether they can first gain access to the app or database.

**CIA Impact Ratings:**
- Confidentiality: 5
- Integrity: 5
- Availability: 4

**Overall Impact:** 5

**Risk Calculation:** 3 × 5 = 15

**Risk Rating:** Medium

**Treatment Strategy:** Mitigate

**Recommended Controls:**
- Limit database permissions.
- Keep records of changes.
- Compare transactions during daily reconciliation.

**Target Timeline:** February 2027

**Present Status:** Open

### R-005: Customer Wallet Account Takeover

- **Asset ID:** AST-003
- **Risk Owner:** Head of Digital Channels
- **Responsible Party:** Application Security Lead

**Threat:** An attacker takes over a customer's wallet account and carries out transactions without permission.

**Vulnerability:** Customers may reuse weak passwords. Extra checks for unusual logins or transactions may not be strong enough.

**Existing Controls:** Password login and a transaction PIN are assumed to be used. Session timeout is also expected to be set.

**Likelihood:** 4 – Likely

**Likelihood Justification:** Account takeover attempts are common in online services. Phishing and reused passwords make this a realistic risk.

**CIA Impact Ratings:**
- Confidentiality: 4
- Integrity: 5
- Availability: 3

**Overall Impact:** 5

**Risk Calculation:** 4 × 5 = 20

**Risk Rating:** High

**Treatment Strategy:** Mitigate

**Recommended Controls:**
- Add extra checks for unusual logins.
- Limit repeated login attempts.
- Improve controls for new devices and transactions.

**Target Timeline:** January 2027

**Present Status:** Open

### R-007: Denial-of-Service Attack on Payment Processing Infrastructure

- **Asset ID:** AST-004
- **Risk Owner:** Chief Technology Officer
- **Responsible Party:** Infrastructure Lead

**Threat:** A denial-of-service attack makes the payment service slow or unavailable.

**Vulnerability:** The service may not have enough protection against a large amount of unwanted traffic.

**
