# Control mapping

Indicative mapping of lab capabilities to NIST CSF 2.0 and ISO/IEC 27001:2022 Annex A.
Verify numbering against the standards before quoting formally.

| Lab capability | NIST CSF 2.0 | ISO/IEC 27001:2022 Annex A |
|---|---|---|
| Endpoint log collection (Sysmon + Wazuh agent) | DE.CM-09 | A.8.15 Logging |
| Continuous monitoring and alerting (Wazuh rules) | DE.CM-09, DE.AE-02 | A.8.16 Monitoring activities |
| Alert analysis mapped to ATT&CK | DE.AE-02, DE.AE-06 | A.5.25 Assessment and decision on information security events |
| Threat intelligence enrichment (VirusTotal) | DE.AE-07 | A.5.7 Threat intelligence |
| Alert triage and case creation (IRIS) | RS.MA-02, RS.MA-03 | A.5.26 Response to information security incidents |
| Investigation timeline, notes, evidence (IRIS) | RS.AN-03, RS.AN-06 | A.5.28 Collection of evidence |
| Automated containment (Active Response) | RS.MI-01 | A.5.26 Response to information security incidents |
| Vulnerability detection module | ID.RA-01 | A.8.8 Management of technical vulnerabilities |
| Backups and snapshots (Postgres dumps, VM snapshots) | PR.DS-11 | A.8.13 Information backup |
| Lessons learned and roadmap | ID.IM | A.5.27 Learning from incidents |
