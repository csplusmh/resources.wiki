# HIPAA Basics

HIPAA is a set of federal regulations focused on ensuring the privacy and security of health information. 

Many of the projects CS+MH teams work on will involve creating, accessing, storing, and transmitting health information. Even though health care providers are the only entities required to be in compliance with HIPAA regulations, these providers can not use applications that are not also HIPAA compliant.

In order for CS+MH projects to have maximum impact and be ready for use in the real-world it is imperative that all applications are either HIPAA compliant to begin with or can easily be made HIPAA compliant in the future.

There are three important policies that make up HIPAA: __Privacy Rule__, __Security Rule__, and __Breach Notification Rule__. Understanding the requirements and expectations of each policy before designing and building a new application or service can save _a lot_ of time and effort.

Before going over each policy, some helpful abbreviations are listed below.

| Abbreviation | Meaning                                             |
| ------------ | --------------------------------------------------- |
| HIPAA        | Health Insurance Portability and Accountability Act |
| PHI          | Protected Health Information                        |
| EPHI         | Electronic Protected Health Information             |
| HHS          | U.S. Department of Health and Human Services        |

## Privacy Rule

HIPAA's Privacy Policy main goal is to define the circumstances in which an individual's protected health information (abbreviated PHI) may be used or disclosed. Any PHI that is stored or transmitted is protected under HIPAA's Privacy Rule. This information includes:

- an individual's demographic data (name, address, birth date, social security number)
- an individual's past, present, or future physical or mental health or condition
- the provision of health care to an individual
- the past, present, or future payment for the provision of health care to the individual

### Disclosure

PHI may be disclosed to "facilitate treatment, payment, or health care operations" without a patient's authorization. When disclosing PHI a reasonable effort must be made to disclose only the minimum necessary information required to achieve its purpose.

Other disclosures of PHI require the written authorization from the individual. These disclosures should be recorded and an individual may request to see these disclosures.

The Privacy Rule requires that individuals are made aware of how their PHI will be used. Individuals can request their PHI, request changes to inaccurate PHI, and request their PHI be removed.

## Security Rule

The Security Rule goes hand-in-hand with the Privacy Rule. Its main goal is to ensure the security of stored and transmitted PHI. The Security Rule can be broken down into three parts: Administrative Safeguards, Physical Safeguards, and Technical Safeguards.

### Administrative Safeguards

It should be clear which personnel have access to EPHI and access to EPHI should be restricted to only those who need it. Any person working with EPHI should be aware of HIPAA policies and regulations.

A contingency plan should be in place for responding to emergencies. Backing up data and having disaster recovery procedures in place is necessary.

Routine internal audits are also required. Audits should focus on identifying potential security issues. The frequency and procedures of audits should be documented.

### Physical Safeguards

Any computer or system that stores or transmits EPHI should be carefully controlled and monitored. Computers with EPHI should not be in public places and access to these computers should be controlled.

### Technical Safeguards

Any EPHI that flows over an open network must be encrypted. While encryption is optional for completely closed networks, it is still recommended to always encrypt data during transmission. Furthermore, any EPHI that is stored must be encrypted.

Any access to EPHI requires authorization and should be logged.

## Breach Notification Rule

If a breach in security or privacy is detected the affected individuals and the U.S. Department of Health and Human Services must be notified as soon as possible.

## Action Items for Programmers (Max)

- Ensure that data is encrypted at rest (for example, the database is encrypted, and that server's hard drives are also encrypted)
- Ensure that data is encrypted in transit (basically, always use SSL. For example, data sent from your database to your server must be encrypted. Also, you must use HTTPS or some other secure protocol for client-server communication)
- Servers must be run on a dedicated machine (ex: AWS dedicated instance)
- If using a cloud provider, you must sign a BAA agreement with the provider.
- Accessing any PHI must be logged and saved for future audits