# Assessment Findings and Recommendations – PayBridge Technologies Ltd.

## 1. Summary

The information security risk assessment of PayBridge Technologies Ltd. identified five risk scenarios affecting five critical information assets.

The assessment evaluated each scenario based on its likelihood and potential impact on confidentiality, integrity and availability.

The results identified three High risks and two Medium risks. No Low risks were recorded.

The findings highlight the importance of strengthening access management, authentication, transaction security, infrastructure resilience and employee security awareness.

## 2. Key Assessment Findings

### Finding 1: Customer Information Requires Stronger Access Protection

The assessment identified a High risk associated with unauthorised access to customer personal and KYC information.

Excessive staff access and irregular access reviews could increase the likelihood of sensitive information being exposed.

**Related Risk:** R-001 – Customer Personal & KYC Data

**Recommendations:**
- Enforce multi-factor authentication (MFA).
- Apply least-privilege access.
- Conduct regular access reviews.
- Maintain access monitoring and audit logs.

### Finding 2: Transaction Database Integrity Needs Protection

Unauthorised modification of transaction records was classified as a Medium risk.

Excessive database permissions and delayed review of changes could affect transaction accuracy and financial records.

**Related Risk:** R-003 – Transaction Records Database

**Recommendations:**
- Restrict database permissions.
- Monitor database changes.
- Maintain reliable backups.
- Perform regular transaction reconciliation.

### Finding 3: Customer Wallet Accounts Face Account Takeover Risks

The mobile wallet application received a High risk rating.

Weak or reused passwords and insufficient monitoring of unusual login activity could expose customer accounts to unauthorised access.

**Related Risk:** R-005 – Mobile Wallet Application

**Recommendations:**
- Strengthen authentication controls.
- Monitor suspicious login activity.
- Introduce additional verification for new devices.
- Apply controls against repeated login attempts.

### Finding 4: Payment Infrastructure Requires Greater Resilience

The payment processing infrastructure received a High risk rating due to potential denial-of-service attacks.

Insufficient protection against large volumes of unwanted traffic could disrupt payment services.

**Related Risk:** R-007 – Payment Processing Infrastructure

**Recommendations:**
- Confirm DDoS protection arrangements.
- Implement appropriate traffic management.
- Monitor network activity.
- Test service recovery and incident response procedures.

### Finding 5: Employee Credentials Are Vulnerable to Phishing

Employee and administrator credential compromise was classified as a Medium risk.

Limited phishing awareness and incomplete MFA coverage could increase the likelihood of unauthorised access to company systems.

**Related Risk:** R-009 – Employee & Administrator Credentials

**Recommendations:**
- Enable MFA for privileged accounts.
- Conduct regular security awareness training.
- Encourage prompt reporting of suspicious emails.
- Review user permissions regularly.

## 3. Overall Risk Assessment Results

The assessment produced the following risk distribution:

| Risk Level | Number of Risks | Percentage |
|---|---:|---:|
| High | 3 | 60% |
| Medium | 2 | 40% |
| Low | 0 | 0% |
| **Total** | **5** | **100%** |

The results indicate that all five assessed scenarios require attention, with the three High risks receiving priority consideration.

## 4. Priority Recommendations

The following actions are recommended based on the assessment findings:

| Priority | Recommended Action | Related Risk |
|---|---|---|
| High | Strengthen access controls for customer data. | R-001 |
| High | Improve customer wallet authentication. | R-005 |
| High | Confirm DDoS protection and infrastructure resilience. | R-
