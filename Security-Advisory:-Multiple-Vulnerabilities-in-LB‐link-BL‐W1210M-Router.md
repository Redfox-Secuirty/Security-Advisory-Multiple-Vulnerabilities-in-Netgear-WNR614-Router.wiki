## **Overview:**
Our security analysis has uncovered multiple vulnerabilities in the LB-link BL-W1210M router. The identified vulnerabilities present risks of security protocol circumvention and unauthorized retrieval of sensitive data by local entities.  

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/5ad80ffc-81d2-4120-bdfa-c744bd70c5c8)

## **Affected Version**
The router variant impacted is the LB-link BL-W1210M, with the firmware iteration V1.0.0 / Open-MATCH-V1.02 / V1.2.8.

### **Timeline Report:** 

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/94bb916f-34df-439b-9c1c-8c71e18e9e8b)

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/5500bd7f-ac76-4022-9ecb-9c27724cf4c9)

### **TL;DR**

Security Advisory: Multiple Vulnerabilities in LB-link BL-W1210M Router

> * Multiple vulnerabilities found in LB-link BL-W1210M router (firmware versions V1.0.0, Open-MATCH-V1.02, V1.2.8).
> * Password Policy Bypass (CVE-2024-33373): Allows single-digit passwords, risking unauthorized access. Mitigation: Enforce complex passwords and multi-factor authentication.
> * Incorrect Access Control (CVE-2024-33374): Access to root terminal via UART/Serial without authentication, risking data breaches. Mitigation: Regular firmware updates, restrict access.
> * Cleartext Credentials (CVE-2024-33375): Credentials stored in plaintext, risking unauthorized access. Mitigation: Encrypt sensitive data, audit access logs.
> * Clickjacking (CVE-2024-33377): Vulnerable Administrator login page, leading to potential security breaches. Mitigation: Apply anti-clickjacking measures, educate users on safe browsing.


