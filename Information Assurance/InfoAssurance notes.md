## Incident Response Plan
It is aligned with NIST SP 800-61 

### 6 Phases
#### 1. Preparation
* Develop IRP and Policies
* Establish IR team (CIRT)
* Acquire tools and resources
* Train staff and run tabletops
* Define communication channels
* Baseline systems and logging

#### 2. Identification
* Detect anomalies (SIEM/IDS)
* Triage and validate alerts
* Classify incident severity
* Document initial findings
* Assign incident owner
* Notify stakeholders (P1 -P4)

#### 3. Containment 
* Short term: Isolate affected systems
* Long term:  Patch root cause
* Preserve forensic evidence 
* Implement network blocks
* Revoke compromised credentials
* Engage legal/compliance

#### 4. Eradication
* Remove malware/threat actor
* Patch exploited vulnerabilities
* Sanitize affected systems
* Rebuild from known-good state
* Verify IOCs cleared
  (IOC: (Indicator of Compromise) In simple words, an IOC is digital evidence
  left behind on a computer or network that tells you a cyberattack has already happened or is happening right now.
* Update threat signatures

#### 5. Recovery
* Restore systems to production
* Monitor for re-infection
* Validate functionality
* Lift network containment
* Notify stakeholders of resolution
* Update CMDB and asset records

#### 6. Lessons Learned
* Conduct post-incident review
* Document timeline and actions
* Identify gaps and failures
* Update IRP and playbooks
* Share threat intel (ISACs)
* Report to management/board



## NIST SP 800 - 61 | Rev. 2 (2012) 
### Organizing IR Capability
* Establish IR policy, plan and procedures
* Create CIRT (Computer Incident Response Team)
* Outsourcing considerations and SLAs (Service-Level Agreement)
* Incident response hotline and ticketing system
* Interfaces with law enforcement

### Handling Incidents
* Preparation -> Detection -> Containment -> Eradication -> Recovery -> Post-incident
* Incident severity categorization (CAT 0-6)
* Prioritization based on functional/info impact
* Evidence preservation and chain of custody
* Notifications: management, legal, USCERT (United States Computer Emergency Readiness Team)

### Coordination and Information Sharing
* Coordinate with external parties (ISACs, CISA)
* Granular information sharing (Only what needs to be shared)
* STIX/TAXII for structured threat intel sharing
  (Note: STIX (Structured Threat Information eXpression) and TAXII (Trusted Automated eXchange of 
  Intelligence Information) are paired cybersecurity standards, managed under OASIS.)
* Media and PR-communications handling
* Cross-sector sharing via US-CERT/ISAC portals

### Attach Vectors Covered
* External/removable media attacks
* Attrition (brute force, Dos/DDoS)
* Web-based attacks (SQL Injection, XSS, SSRF)
* Email (Phishing, malicious attachments)
* Impersonation, improper usage, supply chain


## COBIT
(Control Objectives for Information and Related Technologies)
COBIT is a framework focused on IT governance, 'the rules and oversight' for how a business manages its technology. It helps the executives and managers ensure that IT is aligned with the company's overall goals and objectives.
It defines 'what' and 'why' the appropriate steps should be taken.

### Where do we use it
It is used by executives, auditors, and IT directors to make big picture decisions, manage risk, and prove compliance.
Following are some of its use cases:

#### Preparing for a Government or Financial Audit:
COBIT provides the controls and documentation needed to pass the audit.

#### Aligning IT Spending with Business Goals:
COBIT helps leadership evaluate which investment creates more business value and carries less risk.

#### Managing Third Party Vendor Risks:
COBIT guides the management team in assessing the vendor's security, legal compliance, and reliability before signing the contract.
i.e., A hospital using a new cloud provider to store patient records.

#### Post-Merger IT integration:
When two companies merge, executives use COBIT to set unified security policies, data rules, and governance structures across both IT departments.



## ITIL
(Information Technology Infrastructure Library)
It is focued on IT service management, improving day to day IT services.
It provides practical guidance on 'how' the steps should be taken.

### Where to we use it
ITIL is used by IT managers, help desk teams, and system administrators to keep daily tech services running smoothly.

#### Handling a Major Website Outage:
An e-commerce site crashes during a big sale. ITIL’s Incident Management process helps the team log the issue, alert the right engineers, restore the site quickly, and later run a Problem Management review to make sure it doesn't happen again.

#### Rolling Out a Software Update:
The process of updating an existing software which is being used by a number of employees can be done swiftly using the ITIL principles (`Change enablement process`).

#### Setting up a Customer Help Desk:
A software company gets flooded with user questions and bug reports. ITIL helps them organize a structured Service Desk with priority levels (so urgent bugs get fixed before minor questions).

