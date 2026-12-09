Risk Assessment Methodology

1. Introduction

This document explains the methodology used to identify, evaluate and classify information security risks affecting PayBridge Technologies Ltd.

The assessment uses a structured approach based on likelihood, confidentiality, integrity and availability impact ratings.

The scoring parameters are based on the Risk Assessment Methodology worksheet in the accompanying Excel assessment.

2. Likelihood Assessment

Likelihood measures how probable it is that an identified risk scenario will occur.

Each risk is assigned a score from 1 to 5.

Score

Likelihood Level

Description

1

Rare

May occur only in exceptional circumstances.

2

Unlikely

Could occur, but is not expected.

3

Possible

Might occur, with some history of occurrence in the organisation or industry.

4

Likely

Will probably occur in most circumstances.

5

Very Likely

Expected to occur frequently or already occurring.

Frequency and Probability Guidance

Score

Frequency / Probability

1

Not expected within five years; less than 5% annual probability.

2

Once in 2–5 years; approximately 5%–25% annual probability.

3

Once in 1–2 years; approximately 25%–50% annual probability.

4

At least once a year; approximately 50%–80% annual probability.

5

Several times a year, monthly or more; greater than 80% annual probability.

Likelihood ratings are estimates for this sample assessment and should be updated when actual incident records or other supporting evidence become available.

3. Impact Assessment

Impact measures the potential consequences of a risk scenario on the organisation and its customers.

The assessment evaluates impact across three core information security principles:

Confidentiality (C)

Integrity (I)

Availability (A)

Each principle receives an independent score from 1 to 5.

Impact Rating Scale

Score

Impact Level

1

Insignificant

2

Minor

3

Significant

4

Major

5

Severe

3.1 Confidentiality Impact

Confidentiality concerns the protection of information against unauthorised disclosure.

Score

Description

1

Disclosure of public or trivial internal information with no meaningful consequence.

2

Limited disclosure of internal information to unauthorised internal parties; no personal or confidential data affected.

3

Disclosure of confidential information or limited personal data to unauthorised parties.

4

Disclosure of restricted information or large volumes of personal data.

5

Mass disclosure of highly sensitive, restricted or personal data with permanent harm to individuals or the organisation.

3.2 Integrity Impact

Integrity concerns maintaining the accuracy and reliability of information and systems.

Score

Description

1

Minor, easily detected error with no effect on decisions or records; corrected immediately.

2

Inaccuracy in non-critical data requiring some effort to correct.

3

Corruption or unauthorised change of important data affecting business decisions or customer records.

4

Widespread corruption or manipulation of critical data; integrity of key systems cannot be trusted.

5

Complete loss of trust in critical data or systems; irrecoverable or undetected manipulation.

3.3 Availability Impact

Availability concerns ensuring that information and services remain accessible when required.

Score

Description

1

Outage of a non-critical service for less than one hour with no noticeable customer effect.

2

Service disruption for 1–4 hours, or a critical service for less than one hour.

3

Disruption of a critical service for 4–24 hours.

4

Disruption of critical services for 1–3 days.

5

Disruption of critical services for more than three days or permanent loss of capability.

4. Risk Scoring Methodology

The assessment calculates risk scores using the following formula:

Overall Impact = Highest of Confidentiality, Integrity and Availability

Risk Score = Likelihood × Overall Impact

For example, if a risk has:

Likelihood = 4

Confidentiality = 5

Integrity = 3

Availability = 2

The calculation is:

Overall Impact = MAX(5, 3, 2) = 5

Risk Score = 4 × 5 = 20

The resulting risk score is 20.

5. Risk Classification

Risk scores are grouped into three categories.

Risk Score

Risk Level

Classification

1–9

Low

Green

10–17

Medium

Yellow

18–25

High

Red

A score of 17 is classified as Medium, while a score of 18 is classified as High.

6. Risk Treatment Strategies

The assessment recognises four possible risk treatment approaches:

Strategy

Meaning

Mitigate

Introduce controls to reduce the likelihood or impact of a risk.

Accept

Retain the risk and formally document the reason for accepting it.

Avoid

Stop the activity responsible for creating the risk.

Transfer

Share some of the risk with another party, such as an insurer or service provider.

For the five scenarios assessed in this project, the selected treatment strategy is Mitigate.

7. Interpretation and Limitations

Likelihood ratings are estimates based on the sample scenarios.

Impact ratings reflect potential consequences for the organisation and its customers.

The highest of the three CIA impact ratings determines the overall impact score.

The methodology produces a numerical baseline for comparing the identified risks.

Actual organisational evidence and relevant business teams should be used to validate ratings in a real assessment.

8. Conclusion

This methodology provides a consistent approach for evaluating the five information security risk scenarios identified in the PayBridge assessment.

By applying defined likelihood and impact parameters, the organisation can prioritise risks and recommend appropriate treatment measures based on their potential consequences.
