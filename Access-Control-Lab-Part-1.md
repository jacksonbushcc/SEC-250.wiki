**Deliverable 1:**

Attempting to access Emable's webpage (successful)

<img width="476" height="346" alt="image" src="https://github.com/user-attachments/assets/93e923e5-d001-48bc-bd1c-2cb3893c5297" />

**Deliverable 2:**

Attempting to access Emable's webpage (blocked by firewall)

<img width="476" height="346" alt="image" src="https://github.com/user-attachments/assets/67ee0a36-4500-4229-8bc6-9339de51fc07" />


**Deliverable 3:** 

Neighbor 1 (Read/No write)

<img width="476" height="346" alt="image" src="https://github.com/user-attachments/assets/cbf3bc20-97ae-4486-b1f4-b82e4096648f" />

Neighbor 2 (Read/write)

<img width="476" height="346" alt="image" src="https://github.com/user-attachments/assets/0ce830dd-b541-4892-8215-410a69fb07a8" />


**Deliverable 4:**

**Q1:** Defense in layers is important to ensure that even if surface-level security measures are breached, there is still a possibility that an attacker will not be able to access sensitive information or certain accounts. In the lab, we used layers of security by having both passwords for the accounts and folder permissions in file explorer.

**Q2:** A situation in which I would need to allow access through a firewall while maintaining security would be having a public website for average users. A company may want these users' business (and thus allow them to conduct it on their website), but their access would still have to be monitored, with other security measures in place against attacks like SQL injections.

**Q3:** If a user accidentally was given full control permissions over a file with sensitive company financial data, a lot could happen. This user could use the financial information to use financial details to make fraudulent purchases, they could hold the data for ransom, they could tamper with the data, and much more. Depending on the scale of how much data the user can access, this mistake could be devastating for the company. On the other hand, it's possible the user would never notice they have full control permissions, as it is unlikely they are seeking out this data and intentionally attempting to access it. 

**Q4:** In a real production environment, this would be a terrible idea for at least two reasons. 

1. Users would likely be aware of each others passwords and be able to take malicious actions against each other using their accounts. This would be an insider attack.

2. An external attacker could easily bypass a simple password and be able to access high-level permissions and confidential data. 

Instead of simple passwords for sharing, production environments should use user passwords that are complex and change annually or biannually 

**Q5:** An average web service that I use likely implements a firewall and an IDS.