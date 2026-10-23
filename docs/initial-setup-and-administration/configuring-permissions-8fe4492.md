<!-- loio8fe4492db4114d5dbbf635e6cddfdd37 -->

# Configuring Permissions

Access permissions to specific master data records are controlled via distribution models. Distribution models describe data flow between a provider and a consumer for a specific master data type.

A distribution model that describes data flow between SAP Master Data Integration \(Provider\) and a client \(Consumer\), allows the client to read the data. Conversely, a distribution model which describes data flow between a client \(Provider\) and SAP Master Data Integration \(Consumer\) enables the client to modify the data.

Distribution models are maintained in the Business Data Orchestration service. For more information, see [Subscription Process for Business Data Orchestration](https://help.sap.com/viewer/8ce78b673ef04cc1bcfeb01c93ef7885/CLOUD/en-US/f3fc55879f8342ee9fbafda37db36019.html).



<a name="loio8fe4492db4114d5dbbf635e6cddfdd37__read-permissions"/>

## Read Permissions

Follow the steps to create a distribution model, which allows a client to read the master data from SAP Master Data Integration service. For more information, see [Maintenance of the Distribution Model in Business Data Orchestration](https://help.sap.com/docs/SAP_MASTER_DATA_INTEGRATION/8ce78b673ef04cc1bcfeb01c93ef7885/ef9398e6f60a44568d106f71ea4d5cfa.html).

When configuring the distribution model:

-   **Provider** section: Select SAP Master Data Integration from the **Business System** column.

-   **Consumer** section: Select the client that has permission to read the data. Identify clients by their `businessSystemId`. If the clients appear with technical identifiers, consider configuring businessSystemIds as outlined in [Connecting Applications via Service Instances](connecting-applications-via-service-instances-e01bb46.md).

-   **Parameters** section: Select the **Business Object Type** for which the client should be allowed to read.

-   **Object Selection** and **Data Scope** sections: Define which of the specified business object type shall be accessible to the client.


Activating the distribution model allows the client to read the data.



<a name="loio8fe4492db4114d5dbbf635e6cddfdd37__write-permissions"/>

## Write Permissions

Follow the steps to create a distribution model, which allows a client to modify the master data in SAP Master Data Integration service. For more information, see [Maintenance of the Distribution Model in Business Data Orchestration](https://help.sap.com/docs/SAP_MASTER_DATA_INTEGRATION/8ce78b673ef04cc1bcfeb01c93ef7885/ef9398e6f60a44568d106f71ea4d5cfa.html).

When configuring the distribution model :

-   **Provider** section: Select the client that has permission to modify data. Identify clients by their `businessSystemId`. If the clients appear with technical identifiers, consider configuring businessSystemIds as outlined in [Connecting Applications via Service Instances](connecting-applications-via-service-instances-e01bb46.md).

-   **Consumer** section: Select SAP Master Data Integration from the **Business System** column.

-   **Parameters** section: Select the **Business Object Type** for which the client should be allowed to modify.


Activating the distribution model allows the client to modify the data.

> ### Note:  
> SAP Master Data Integration service grants write permissions per business object type. Configuration provided in the Object Selection and Data Scope sections \(if supported by the client\) controls the concrete data set sent to the service. However, this configuration doesn't affect the effective write permissions on the service.

> ### Note:  
> Alternatively, you can configure writePermissions by editing the service instance parameters. Concretely, the write permissions are maintained in the `writePermissions` property of the service instance parameter JSON in this format:
> 
> ```
> "writePermissions": [
> 				{ "entityType": "<entityTypeOdmName1>" },
> 				{ "entityType": "<entityTypeOdmName2>" },
> 				...
> 				]
> ```

