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