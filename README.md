MegaQuagga Web Application Penetration Test

A controlled web application penetration test performed against MegaQuagga Publishing's public-facing WordPress environment to identify real-world security weaknesses, validate exploitability, and assess business impact.



This project emulates an actual-world offensive security engagement that sought to identify vulnerabilities within a live WordPress environment, validate the exploitation via proof-of-concept testing, and ultimately deliver findings in the form of clear, actionable remediation guidance to reduce organizational risk.



An unauthenticated remote code execution vulnerability in the Social Warfare plugin running on WordPress installations was uncovered: CVE-2019-9978, CVSS 9.8.

Successfully executed a proof-of-concept payload delivery via a crafted malicious URL.

Gained post-exploitation access, extracted wp-config.php and credentials from the database, and obtained system write permissions.

Assessed business impact, including risk of full server compromise, data theft, site defacement, and lateral movement.

Provided remediation guidance such as plugin removal, WAF deployment, hardening of access, and security logging.


Tools & Techniques

Nmap, Nikto, WPScan, manual HTTP exploitation, reverse shell validation, CVE research, OWASP Top 10 mapping.



It demonstrates the following skills:

Web application penetration testing

Vulnerability validation

Exploit analysis

Risk assessment

Professional security reporting



Stephen Ettienne
Security+ Certified | Cybersecurity Analyst 
