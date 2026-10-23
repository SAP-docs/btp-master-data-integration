<!-- loiod187cb03f2dc4c3aba5a5393d22f5210 -->

# Monitoring

Monitoring in Business Data Orchestration offers an end-to-end monitoring of the distribution of master data. It visualizes the distribution process of the master data objects throughout the landscape via SAP Master Data Integration service. The distribution processes are configured by distribution models. The distribution model describes per connection\(combination of provider and consumer\), which master data objects are distributed and contains parameters controlling the distribution. Monitoring supports the administrator and the business user to check the correctness of the distribution setup, to observe the distribution of object changes and to resolve distribution errors.

You can have different views on the distribution statuses.

-   **Landscape-wise** : In `Monitor Master Data Distribution`, the clients and their connections are displayed with a graph. The coloring represents the status \(failed, warning, success\), the size and width the number of distributed objects.
-   **Connection-wise** : In `Display Distribution Status`, the status is displayed as per connection between clients. The app lists the individual object distribution status. They can be filtered by status. The detail of the distribution status shows warning or error messages \(if any\) as provided by the responsible application.
-   **Object-wise** : In `Locate Object`, you get the distribution status of a single master data object displayed. You get the information regarding the involved systems and individual distribution status there.



<a name="loiod187cb03f2dc4c3aba5a5393d22f5210__architecture-of-monitoring"/>

## Architecture of Monitoring

Any client sending or receiving master data objects reports the processing of the message as an SAP Passport Event to SAP Cloud ALM. These events also contain logging information regarding the objects contained in the message and their individual processing status.

The central monitoring platform for monitoring the integration of SAP products is SAP Cloud ALM, mainly with the application “Integration & Exception Monitoring”. There, you can configure business services, which represent the configured connections between the clients. In this context, SAP Cloud ALM also supports a correlation of the SAP Passport Events by the logging information between provider and consumer.

The logging information regarding the distributed master data is also used by Business Data Orchestration. Every five minutes, Business Data Orchestration imports the logging information from SAP Cloud ALM and aggregates it to the distribution status.

SAP Cloud ALM offers a message oriented and technical point of view to the distribution process, while SAP Master Data Orchestration has a master-data-object-oriented and distribution model-driven point of view.

Refer to [SOAP monitoring events](list-of-soap-events-5fd5903.md) for more details on SOAP events and to [REST monitoring events](list-of-rest-events-422e8f6.md) for more details on REST events that are sent to SAP Cloud ALM.



<a name="loiod187cb03f2dc4c3aba5a5393d22f5210__steps-to-configure-monitoring"/>

## Steps to Configure Monitoring

1.  You must subscribe to SAP Cloud ALM. This may result in additional costs depending on the amount of buffered data.

2.  You must register all clients participating at the master data replication to SAP Cloud ALM. Only then, the SAP Passport Events are accepted by it.

    -   In addition, the replication of the SAP Passport Events to SAP Cloud ALM must be set up individually for each client.
    -   Business Data Orchestration must be registered with “Configure Monitoring” in the same way. This step implicitly registers SAP Master Data Integration and enables the replication of the SAP Passport Events to SAP Cloud ALM.

3.  You must configure a mapping between the service instances used in Master Data Integration to the services known in SAP Cloud ALM. The services in SAP Master Data Integration service are defined in the Business Cloud Cockpit. The mapping enables Business Data Orchestration to read and identify the logging information from SAP Cloud ALM.




<a name="loiod187cb03f2dc4c3aba5a5393d22f5210__alerting"/>

## Alerting

Altering is a functionality of SAP Cloud ALM and the “Integration & Exception Monitoring”. It informs administrators in case of warnings or errors.



<a name="loiod187cb03f2dc4c3aba5a5393d22f5210__error-resolution"/>

## Error Resolution

If the reason of a distribution error is solved, the monitors of Business Data Orchestration can be used to retrigger the distribution of the failed master data objects.

> ### Note:  
> Do not disable or filter in SAP Cloud ALM for SAP Passport Events regarding master data replication. If the collection of the events is filtered, a comprehensive monitoring would not be possible anymore as events are missed.



<a name="loiod187cb03f2dc4c3aba5a5393d22f5210__restriction"/>

## Restriction

> ### Restriction:  
> The monitoring in SAP Master Data Orchestration focus on the distribution process. Changes of business-related status of the master data objects are not reflected in this monitoring.

The monitoring in Business Data Orchestration focus on the distribution process. Changes of business-related status of the master data objects are not reflected in this monitoring.

Currently, Business Data Orchestration only offers the connection-centric view with “Display Distribution Status”.



<a name="loiod187cb03f2dc4c3aba5a5393d22f5210__retry-mechanisms-with-soap-api"/>

## Retry Mechanisms with SOAP API

SOAP APIs for synchronization of business partners and business partner relationships are supporting a push based distribution model. For more information, see [Configuring SAP Master Data Integration — Business Partners for SOAP Scenario](../initial-setup-and-administration/configuring-distribution-models-b033b0a.md#loiob033b0a713984a7d85bbb79b426d40d9__configuring-sap-master-data-integration--business-partners-for-soap-scenario).

This feature enables SAP Master Data Integration service to push events to destinations. If pushing fails \(for example, due to an unavailable system or client\), the service can attempt to resend the messages using the retry mechanism.

Specifically, the service retries sending messages five times after a failure, with each attempt occurring at exponentially increasing intervals \(after 20, 40, 80, 160, 320 seconds\). This occurs when response codes `404, 408, 429, 500, 502, 503, 504` are retrieved.

A failure event is sent to SAP Cloud ALM, if the message is not sent after all retries.

