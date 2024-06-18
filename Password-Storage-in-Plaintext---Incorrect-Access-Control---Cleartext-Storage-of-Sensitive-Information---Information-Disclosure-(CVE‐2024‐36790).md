## **Description:** 
Netgear WNR614 JNR1010V2/N300-V1.1.0.54_1.0.1 was discovered to store credentials in plaintext.

## **Impact:**
NETGEAR WNR614 router stores sensitive authentication credentials in cleartext, risking unauthorized access, router manipulation, and potential data exposure. Immediate action is essential for remediation.  

## **Mitigation:**
> * Use encryption to protect stored credentials.
> * Periodically change passwords and monitor for unauthorized access.

## **POC:**
NETGEAR routers’ practice of storing WiFi credentials in cleartext within their firmware or database creates a vulnerability that, if exploited through unauthorized access, could lead to network manipulation and unauthorized entry.

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/1db7dfd1-6144-4941-b9cd-e6c282780703)
`Figure: Password Storage in Plaintext`

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/cf6876a2-4446-4034-bdf1-e17a6ba2b1af)
`Figure: Incorrect Access Control`

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/31661a1d-d239-43bc-a589-89d28c76e6f7)
`Figure: Cleartext Storage of Sensitive Information`

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/c33fd0c2-7d89-46e8-9ee3-d943453bda07)
`Figure: Information Disclosure`