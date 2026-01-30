Stage 1: OSINT
Question 1: What version of Apache is this company using? Is it the current version?
Answer: TechNova Solutions is using Apache version 2.4.49. They are not using the latest version, as the latest version is 2.4.66.
This answer was found at the bottom of their homepage, under their copyright portion, on http://192.168.2.103/index.html

Stage 2: Research
Question 2: What CVE (Common Vulnerability and Exposure) is associated with Apache 2.4.49 that allows path traversal? What is path traversal?
Answer: CVE-2021-41773 is the CVE associated with Apache 2.4.49. Path traversal is a web vulnerability that is used to access files/directories which are outside the web root folder. 
This answer was found through some basic research, specifically NIST's National Vulnerability Database and OWASP's informational articles.

Stage 3: Threat Intelligence
Question 3: What is the MITRE ATT&CK Technique ID?
Answer: The Technique ID for "Exploit Public-Facing-Application" is T1190. 
I found this answer by viewing MITRE's ATT&CK framework article which covers the technique.

Stage 4: Network Discovery

