Mediroza General Hospital — Black-Box Penetration Test (Training Write-Up)

⚠️ Educational / training project. This engagement was conducted against a fictional target (medirozahospital.com) as part of a guided, authorised Networkwalks penetration-testing training exercise, in a controlled environment. All patient names, staff records, salaries, and shareholder data referenced in this write-up are fabricated training data, not real individuals. These techniques must never be used against any system without explicit written permission from its owner.

Overview

5-day black-box web application penetration test. Objective: identify vulnerabilities, exploit them to demonstrate real impact, and document everything in a professional client-facing report.

Engagement type: Black-box Penetration Test
Duration: 5 days
Target: https://medirozahospital.com (training lab)

Tools Used
Category	Tools
Recon / enumeration	curl, dirb, gobuster, whatweb, wafw00f
Exploitation	sqlmap, manual SQL injection testing
Password recovery	pdf2john, John the Ripper (rockyou.txt)
Methodology (summary)
Reconnaissance — checked robots.txt, which disclosed three "hidden" paths (/patient/, /staff/, /old/), then brute-forced the directory structure with dirb / gobuster and fingerprinted the stack with whatweb / wafw00f.
Exploitation — found an unauthenticated, world-readable directory listing at /old/ exposing a full SQL database backup. Separately, tested the patient portal login (/patient/login.php) for SQL injection–based authentication weaknesses.
Password recovery — extracted hashes from three password-protected patient PDF reports with pdf2john and cracked all three offline with John the Ripper against rockyou.txt.
Reporting — documented every finding with a CVSS-style risk rating (Critical / High / Medium / Low) and concrete remediation steps.
Key Findings
Finding	Risk
Unauthenticated directory listing exposing a full SQL database backup (simulated staff PII + salary + shareholder data)	Critical
Suspected SQL injection / authentication bypass on the patient portal login	Critical*
Weak, dictionary-crackable passwords protecting confidential patient PDF reports	High
Sensitive directory paths disclosed via robots.txt	Low

* Marked Critical on a precautionary basis — see the full report for details on confirmation status.

What's in this repo
Mediroza_Pentest_Report.pdf — the full professional penetration testing report (executive summary, methodology, findings with evidence, risk ratings, and remediation recommendations).
evidence/ — supporting screenshots referenced in the report (reconnaissance output, exploitation steps, password-cracking proof).
Skills Demonstrated

Black-box recon methodology · directory/file enumeration · SQL injection testing · offline password/hash cracking · vulnerability risk rating · professional security report writing.

Disclaimer

This repository is shared for educational and portfolio purposes only. No real individuals, hospitals, or systems are represented. Do not apply these techniques to any system without explicit written authorisation.

Author: Shayan
