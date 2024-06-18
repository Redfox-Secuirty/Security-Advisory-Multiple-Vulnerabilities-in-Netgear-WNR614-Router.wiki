## **Description: **

Netgear WNR614 JNR1010V2 N300-V1.1.0.54_1.0.1 does not properly set the HTTPOnly flag for cookies. This allows attackers to possibly intercept and access sensitive communications between the router and connected devices.

## **Impact:**

The Netgear WNR614 router’s improper “HTTPOnly” cookie flag setting exposes critical data to potential interception, posing a substantial risk of unauthorized network access and compromise.

## **Mitigation:**

> * Manually configure the router to use HTTPS for all communications.
> * Use browser security features and extensions that enforce HTTPS connections.

## **POC:**
Due to not setting the “HTTPOnly” flag, this vulnerability risks sensitive data exposure through unencrypted channels, enabling attackers to potentially hijack sessions and compromise the network.

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/22588803-a337-4512-b3d2-44937092961d)
`Figure: Cookie Without HTTPOnly Flag Set`

![image](https://github.com/Redfox-Secuirty/Security-Advisory-Multiple-Vulnerabilities-in-Netgear-WNR614-Router/assets/173128884/6e8ed965-d8c2-482e-aca6-d1895b60f48a)
`Figure: Cookie Without Secure Flag Set`
