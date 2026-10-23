<!-- loio2e4a3dd6565447569582f7b855afd0c0 -->

# Troubleshooting SAP Master Data Integration



<a name="loio2e4a3dd6565447569582f7b855afd0c0__deleting-a-sub-account"/>

## Deleting a Sub-Account

**Check the following:** 

-   To completely delete a subaccount, remove the last service instance.
-   Deleting the last service instance will lead to an error. You must update the instance to confirm deletion.
-   Update the service instance with the field `enableTenantDeletion` set to true.
-   For more information on disconnecting a client and deleting a tenant, refer to the [Disconnecting Applications](../initial-setup-and-administration/disconnecting-applications-d09d7b9.md).



<a name="loio2e4a3dd6565447569582f7b855afd0c0__requests-to-soap-inbound-is-failing"/>

## Requests to SOAP Inbound is Failing

**Check the following:** 

-   Check if the Generic Configuration is set or not.
-   Check if Sender `BusinessSystemID` is same as the business system ID configured in service instance in SAP BTP.
-   Check if Recipient `BusinessSystemID` is same as the business system ID configured in Generic Configuration.



<a name="loio2e4a3dd6565447569582f7b855afd0c0__business-partner-is-not-distributed-to-consuming-client-via-soap"/>

## Business Partner is not Distributed to Consuming Client via SOAP

**Check the following:** 

-   Check if the distribution model for Business Partner object is set to **Active**. A separate distribution model for business partner relationship object is not needed.
-   Check that the Filter criteria are suitable for data distribution.
-   Check that the **Destination** is configured correctly. For more information, see [Configuring Destinations for SOAP](../initial-setup-and-administration/configuring-destinations-for-soap-870fed9.md).
-   For SAP S/4HANA, check that the **Cloud Connector** configuration is present. For more information, see [Cloud Connector](https://help.sap.com/docs/connectivity/sap-btp-connectivity-cf/cloud-connector).



<a name="loio2e4a3dd6565447569582f7b855afd0c0__key-mapping-data-is-not-distributed-via-soap-service"/>

## Key Mapping Data is not Distributed via SOAP Service

**Solution:** 

In the distribution model for Business Partners, ensure to select the checkbox **"Distribute Key Mapping"**. Only then the **Kay Mapping filter** is shown.

For more information, see [Maintenance of the Distribution Model in the Business Data Orchestration](https://help.sap.com/docs/master-data-integration/sap-business-data-orchestration-8ce78b673ef04cc1bcfeb01c93ef7885/maintenance-of-distribution-model-in-sap-master-data-orchestration?version=CLOUD).



<a name="loio2e4a3dd6565447569582f7b855afd0c0__getting-401-or-403-errors-for-soap-inbound-requests"/>

## Getting 401 or 403 Errors for SOAP Inbound Requests

**Solution:** 

Verify whether the URL and Authorization information is correct. For more information, see [Endpoints for SOAP Replication for Business Partners](../development/endpoints-for-soap-replication-for-business-partners-6caf145.md).



<a name="loio2e4a3dd6565447569582f7b855afd0c0__a-failing-distribution-model-configuration"/>

## A Failing Distribution Model Configuration

**Issue:** 

-   Unable to create a BDO Distribution Model
-   Unable to activate a BDO Distribution Model

**Reason:** 

These issues are part of the SAP Business Data Orchestration service.

**Solution:** 

Refer to [SAP Business Data Orchestration documentation](https://help.sap.com/docs/master-data-integration/sap-business-data-orchestration-8ce78b673ef04cc1bcfeb01c93ef7885/general-setup-of-sap-master-data-orchestration?version=CLOUD) and verify the parameters provided for the required configuration.

If the issue persists, create an Incident Ticket with the component **LOD-MDM-ORC**.



<a name="loio2e4a3dd6565447569582f7b855afd0c0__unable-to-see-any-data-in-log-api-or-snapshot-api"/>

## Unable to see any data in Log API or Snapshot API

**Check the following:** 

-   Pull-based distribution model should be present.
-   Suitable filter criteria should be present.
-   Create separate distribution models for each business objects. For example, `BusinessPartner`, `BusinessPartnerRelationship`.

> To activate the newly created distribution model, click on **Activate**. For more information, see [Maintenance of the Distribution Model in the Business Data Orchestration](https://help.sap.com/docs/master-data-integration/sap-business-data-orchestration-8ce78b673ef04cc1bcfeb01c93ef7885/maintenance-of-distribution-model-in-sap-master-data-orchestration?version=CLOUD).

