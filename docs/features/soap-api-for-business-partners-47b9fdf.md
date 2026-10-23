<!-- loio47b9fdfef2cd4e8995d81c0bccac69b6 -->

# SOAP API for Business Partners

SAP Master Data Integration service offers SOAP APIs for synchronization of business partners and business partner relationships. These SOAP APIs are compatible with the respective integration models of the SAP One Domain Model.

These SOAP APIs are compatible with SOAP APIs of the following applications:

-   SAP S/4HANA Cloud, public edition
-   SAP S/4HANA
-   SAP Cloud for Customer
-   SAP Marketing Cloud
-   SAP Field Service Management
-   SAP Configure Price Quote
-   SAP Subscription Billing

The above list is not exhaustive.

SOAP APIs for synchronization of business partners and business partner relationships are supporting a push based distribution model \(for further information, see [Configuring SAP Master Data Integration — Business Partners for SOAP Scenario](../initial-setup-and-administration/configuring-distribution-models-b033b0a.md#loiob033b0a713984a7d85bbb79b426d40d9__configuring-sap-master-data-integration--business-partners-for-soap-scenario)\). This enables SAP Master Data Integration service, to push events to destinations. In case pushing is not possible due to various different issues, SAP Master Data Integration service has retry capabilities in place. For further information, see [Monitoring](monitoring-d187cb0.md#loiod187cb03f2dc4c3aba5a5393d22f5210__retry-mechanisms-with-soap-api).

