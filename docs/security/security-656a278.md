<!-- loio656a278ba9e145b5a0b7c4b024bf8a34 -->

# Security



<a name="loio656a278ba9e145b5a0b7c4b024bf8a34__auditing-and-logging"/>

## Auditing and Logging

SAP Master Data Integration uses BTP audit logging infrastructure to store its audit logs.

Please refer to [Audit Logging Events](audit-logging-events-973dedf.md) for details about the events that SAP Master Data Integration service logs.



<a name="loio656a278ba9e145b5a0b7c4b024bf8a34__data-protection-and-privacy"/>

## Data Protection and Privacy

Please refer to [Data Protection and Privacy](data-protection-and-privacy-0fd158f.md) for details about Data Protection and Privacy in SAP Master Data Integration.



<a name="loio656a278ba9e145b5a0b7c4b024bf8a34__identity-and-access-management"/>

## Identity and Access Management

There are no default users in SAP Master Data Integration.



<a name="loio656a278ba9e145b5a0b7c4b024bf8a34__network-and-communication-security"/>

## Network and Communication Security

SAP Master Data Integration uses networks of SAP cloud infrastructure on top of public cloud providers for communication within the same region. Beyond that, SAP Master Data Integration communicates over the Internet.

SAP Master Data Integration uses the TLS protocol to protect communications.

SAP Master Data Integration is available via HTTPS on the standard TCP port 443, under the addresses provided in the respective service-bindings/service-keys.



<a name="loio656a278ba9e145b5a0b7c4b024bf8a34__frontend-security"/>

## Frontend Security

SAP Master Data Integration does not provide any graphical user interfaces or active front-end components.

Its administrative tasks are done via BTP cockpit, [Business Data Orchestration service](https://help.sap.com/docs/SAP_MASTER_DATA_INTEGRATION/8ce78b673ef04cc1bcfeb01c93ef7885/0bed505b149b4ec6af24bf503a45708b.html), and via HTTP APIs over the Internet.You can find more information on these APIs in their respective documentation pages.



<a name="loio656a278ba9e145b5a0b7c4b024bf8a34__application--product-security"/>

## Application / Product Security

SAP Master Data Integration does not use cookies.



<a name="loio656a278ba9e145b5a0b7c4b024bf8a34__secure-delivery-configuration-and-change-management"/>

## Secure Delivery, Configuration and Change Management

SAP Master Data Integration uses SAP Authorization and Trust Management service \(XSUAA\) for authentication. Please refer to its Security Guide for guidance on how to use it securely.

SAP Master Data Integration is partly configured via the Business Data Orchestration service. Please refer to the Security Guide of Business Data Orchestration service for guidance on how to use it securely.

Please refer to the Security Guides of clients that integrate with Master Data Integration service for how to operate them securely when integrated with Master Data Integration service.



<a name="loio656a278ba9e145b5a0b7c4b024bf8a34__reporting-a-security-issue"/>

## Reporting a Security Issue

If you have found a security issue with SAP Master Data integration service, you can report it via SAP Security Management at [Report a security issue](https://www.sap.com/report-a-vulnerability).

