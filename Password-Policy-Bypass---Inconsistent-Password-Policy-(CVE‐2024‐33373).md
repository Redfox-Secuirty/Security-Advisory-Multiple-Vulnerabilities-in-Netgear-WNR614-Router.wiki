## **Description:**
An issue in the LB-LINK BL-W1210M v2.0 router allows attackers to bypass password complexity requirements and set single digit passwords for authentication. This vulnerability can allow attackers to access the router via a brute-force attack. 

## **Impact:**
The LB-LINK BL-W1210M router’s security vulnerability due to weak password protocols could lead to unauthorized access and data compromise.

### **Mitigation:**
Enforce complex password requirements and regular password updates.
Integrate multi-factor authentication to add an extra level of protection.

### **POC:**
The LB-link BL-W1210M router’s weak authentication, allowing Base64 credential cracking, poses a serious security risk.
 
![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/9cc61755-1793-454b-b249-d3766f5cb9e7)
`Figure: Password Policy Bypass`

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/1331ed86-c7d3-4681-bcd2-bcdd6206fea0)
`Figure: Inconsistent Password Policy`