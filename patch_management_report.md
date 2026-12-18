# The importance of patch management

**Oasis Infobyte · Security Analyst Internship · Task 6**  
Prashant Mishra

## Introduction

A patch is a software update that corrects a defect. Patch management is the process of identifying which systems need a fix, deciding how urgently to act, testing and installing the update, and checking that it worked. It connects the discovery of a vulnerability to its removal from the systems an organisation actually uses. An update can be available for weeks while a forgotten server remains exposed. [1]

## Why patches matter

A software vendor, researcher or user may discover a weakness and report it to the maintainer. A CVE Numbering Authority can assign a Common Vulnerabilities and Exposures (CVE) identifier. The published record gives teams a common way to refer to the problem, describes affected software and links to further information. For example, CVE-2017-5638 identifies a vulnerability in Apache Struts, a framework used in Java web applications. [2, 3]

A CVE identifier alone cannot tell an administrator whether a particular server is vulnerable. The administrator needs to match the vendor's advisory against the installed version and configuration. An attacker who can reach an affected component may exploit the defect to gain access or interrupt a service. The longer vulnerable copies remain in use, the longer this opportunity lasts.

**How to prioritise.** Check whether the weakness is already being exploited, whether the affected service is accessible from the internet and what data or operations depend on it. CISA's Known Exploited Vulnerabilities catalogue provides evidence of exploitation in real incidents. The NIST record for CVE-2017-5638 shows how this information appears alongside a vulnerability description. Absence from the catalogue does not establish safety. [1, 3]

## Two incidents caused by missed updates

### WannaCry and the NHS · May 2017

Microsoft released security bulletin MS17-010 on 14 March 2017. It addressed weaknesses in Windows Server Message Block (SMB), a protocol used for services such as file sharing. On 12 May, WannaCry ransomware spread between vulnerable computers using the mechanism known as EternalBlue. It encrypted files and disrupted access to systems. [4, 5]

The impact extended to patient care in England. NHS England identified **6,912 cancelled appointments** and estimated that the total exceeded **19,000**. The larger figure is an estimate that includes appointments missing from the recorded count. Some organisations also disconnected systems as a precaution, so disruption extended beyond infected computers. [5]

**Operational lesson.** Track update coverage across all connected devices. Where a machine cannot be updated promptly, restrict its network access, assign someone to manage the exception and set a date for review.

### Equifax · 2017

Equifax missed a security update for Apache Struts on a public-facing application. The US Federal Trade Commission (FTC) reported that the company issued an internal instruction to patch the software but failed to confirm that the work was complete. Attackers gained access to sensitive personal information. The breach affected approximately **147 million people**. [3, 6]

The 2019 settlement provided for at least **US$575 million** and potentially **US$700 million** in total payments. The US Consumer Financial Protection Bureau identified a **US$100 million civil penalty** within the settlement. Adding that penalty to the overall figure would count it twice. [6, 7]

**Operational lesson.** Assign each affected application to an owner and require evidence of the running version before closing the issue. An email requesting an update only establishes that someone sent the instruction.

## Consequences of delayed patching

| Consequence | Why it matters | Example or evidence |
|---|---|---|
| Data breach | Exposure of identity information can create long-term fraud risks for individuals. | Equifax affected about 147 million people. [6] |
| Ransomware and downtime | Unavailable records can interrupt essential services even when staff have backup procedures. | NHS England estimated over 19,000 cancellations. [5] |
| Compliance failures | Weak safeguards or missing evidence of remediation can lead to regulatory action where security obligations apply. | The FTC alleged that Equifax failed to take reasonable security measures. [6] |
| Financial penalties | An organisation may face penalties alongside compensation, investigation and recovery costs. | The Equifax settlement included a US$100 million civil penalty. [7] |

These outcomes depend on the circumstances. A missed update alone does not automatically establish a legal violation.

## The five phases of patch management

Consider a university that runs its examination portal on three application servers. The following example applies the five phases to a hypothetical security update. [1]

| Phase | What the administrator does | Evidence to retain |
|---|---|---|
| 1. Discovery | Check vendor notices and compare affected versions with all three servers, including the standby server. | Asset list, software versions and advisory reference |
| 2. Assessment | Check exposure, evidence of exploitation and the effect of downtime during exams. Assign an owner and deadline. | Priority, reason and due date |
| 3. Testing | Apply the update in a test environment. Use test accounts to check login, result display and PDF downloads. Rehearse recovery if the update fails. | Test results and recovery plan |
| 4. Deployment | Update one server, check its health and continue in stages if capacity allows. Restart services where required. | Deployment log and any failures |
| 5. Verification | Check the running version on every server, repeat the functional tests and review errors. Reopen unresolved cases. | Version evidence and signed-off test results |

**Worked example.** If two servers run the fixed version and the standby server still uses the old version, verified coverage is 2 ÷ 3 × 100 = **66.7%**. A successful login through one server cannot establish that all three are safe. The standby server still needs attention before it takes live traffic.

## Seven-step checklist in priority order

1. **Identify assets and owners.** Record operating systems, applications, embedded libraries, support dates and responsible staff.
2. **Triage urgent exposure.** Check vendor alerts and known exploitation. Prioritise reachable systems supporting essential services or sensitive data.
3. **Set deadlines and control exceptions.** Give each fix an owner and due date. For delays, record temporary safeguards and an expiry date.
4. **Prepare recovery.** Confirm that backups can be restored and agree on the conditions that would trigger a rollback.
5. **Test a representative system.** Obtain the update from a trusted source, verify its authenticity and test critical workflows.
6. **Deploy in stages.** Start with a small group, monitor service health and pause if failures appear. Maintain an accelerated process for urgent fixes.
7. **Verify and document.** Confirm running versions, check service health and investigate missing devices. Report overdue critical fixes separately from overall coverage. [1, 3]

## Common challenges and practical responses

| Challenge | Why patching slows down | Practical response |
|---|---|---|
| Legacy systems | The vendor may no longer provide updates or an application may depend on an old platform. | Isolate the device, restrict access and fund a replacement plan with a named owner and deadline. |
| Downtime concerns | Restarting a service during admissions or examinations could interrupt users. | Schedule maintenance, notify users and rotate servers when spare capacity is available. For a single server, agree on an outage and recovery window. |
| Testing requirements | A fix may break an integration or change application behaviour. | Maintain a representative test environment, automate essential checks and define when to stop deployment. |
| Incomplete inventory | Standby machines and bundled libraries may escape routine checks. | Compare application inventories with deployment records and assign discrepancies to service owners. |

## Conclusion

WannaCry illustrates how missed updates can interrupt essential services. Equifax shows how a patch request can remain unresolved without verification. The most useful question for an administrator is which affected systems still lack a verified fix. A current inventory, clear ownership and evidence from every running system make that question answerable.

## References

1. NIST (2022). [Guide to Enterprise Patch Management Planning, SP 800-40 Rev. 4](https://csrc.nist.gov/pubs/sp/800/40/r4/final).
2. CVE Program. [About CVE Records](https://www.cve.org/Resources/Media/Archives/OldWebsite/cve/identifiers/index.html).
3. NIST National Vulnerability Database. [CVE-2017-5638 and CISA known exploitation status](https://nvd.nist.gov/vuln/detail/CVE-2017-5638).
4. Microsoft (2017). [Security bulletin MS17-010, Security Update for Microsoft Windows SMB Server](https://learn.microsoft.com/en-us/security-updates/SecurityBulletins/2017/ms17-010).
5. UK National Audit Office (2017). [Investigation into the WannaCry cyber attack and the NHS](https://www.nao.org.uk/wp-content/uploads/2017/10/Investigation-WannaCry-cyber-attack-and-the-NHS.pdf).
6. US Federal Trade Commission (2019). [Equifax settlement related to the 2017 data breach](https://www.ftc.gov/news-events/news/press-releases/2019/07/equifax-pay-575-million-part-settlement-ftc-cfpb-states-related-2017-data-breach).
7. US Consumer Financial Protection Bureau (2019). [Equifax enforcement action and settlement terms](https://www.consumerfinance.gov/enforcement/actions/equifax-inc/).
