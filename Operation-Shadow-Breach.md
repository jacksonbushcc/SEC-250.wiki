**Stage 1: OSINT**

Question 1: What version of Apache is this company using? Is it the current version?

Answer: TechNova Solutions is using Apache version 2.4.49. They are not using the latest version, as the latest version is 2.4.66.
This answer was found at the bottom of their homepage, under their copyright portion, on http://192.168.2.103/index.html

**Stage 2: Research**

Question 2: What CVE (Common Vulnerability and Exposure) is associated with Apache 2.4.49 that allows path traversal? What is path traversal?

Answer: CVE-2021-41773 is the CVE associated with Apache 2.4.49. Path traversal is a web vulnerability that is used to access files/directories which are outside the web root folder. 
This answer was found through some basic research, specifically NIST's National Vulnerability Database and OWASP's informational articles.

**Stage 3: Threat Intelligence**

Question 3: What is the MITRE ATT&CK Technique ID?

Answer: The Technique ID for "Exploit Public-Facing-Application" is T1190. 
I found this answer by viewing MITRE's ATT&CK framework article which covers the technique.

**Stage 4: Network Discovery**

Question 4: What ports are open and what services are running? Which service can be used to start a remote session on the target VM?

Answer: Ports open include:
* 21/tcp (ftp)
* 22/tcp (ssh)
* 80/tcp (http) 

SSH can be used to start a remote session on the target VM. 

**Stage 5: Find a Username**

Question 5: What is the username of the privileged account? Could any of the other accounts be privileged?

Answer: The privileged accounts on the TechNova Solutions include:

* kali1
* luna
* lpatnode
* hermione
* arodriguez

I found this answer by creating an SSH connection into the previous IP address associated with TechNova Solutions. I then ran the command 'getent group sudo'

**Stage 6: Encrypted Passwords**

Question 6: What is the decrypted password?

Answer: The decrypted password is "Think-Collect-Practical-Best-Gift". 

I found this answer by plugging in the encrypted password into a Caesar Cipher decoder and shifting the phrase 17 letters forward.

**Stage 7: Put the Clues together...**

Question 7: What did you find? 

Answer: I found that the password matched for 'arodriguez's account. 

