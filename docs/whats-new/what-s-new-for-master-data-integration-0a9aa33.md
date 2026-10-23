<!-- loio0a9aa33724b441ae97b3f944f0dbc43a -->

# What's New for Master Data Integration 





**2022 - 2026**


<table>
<tr>
<th valign="top">

Technical Component

</th>
<th valign="top">

Environment

</th>
<th valign="top">

Title

</th>
<th valign="top">

Description

</th>
<th valign="top">

Action

</th>
<th valign="top">

Lifecycle

</th>
<th valign="top">

Type

</th>
<th valign="top">

Line of Business

</th>
<th valign="top">

Modular Business Process

</th>
<th valign="top">

Product

</th>
<th valign="top">

Latest Revision

</th>
<th valign="top">

Available as of

</th>
</tr>
<tr>
<td valign="top">

Business Data Orchestration

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Deprecation of **Configure Monitoring**, **Configure Destination Mapping**, and **Display Distribution Status**.

</td>
<td valign="top">

The following applications will be deprecated in six months:

-   **Configure Monitoring**
-   **Configure Destination Mapping**
-   **Display Distribution Status**

These applications will remain available and fully functional during this period. After the six-month transition period, they will be retired and no longer supported.

</td>
<td valign="top">

Info only

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

Announcement

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

Business Data Orchestration

</td>
<td valign="top">

2026-03-12

</td>
<td valign="top">

2026-03-12

</td>
</tr>
<tr>
<td valign="top">

Business Data Orchestration

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Deprecation of Configure Context and Configure Object ID Behavior applications

</td>
<td valign="top">

With this release, the applications **Configure Context** and **Configure Object ID Behaviour** are now deprecated. There will be no direct replacement for these applications, as they are no longer needed for the continued distribution of master data between SAP S/4 HANA and other components.

However, please note the following:

-   Roles that were previously created will continue to function as before.
-   Newly created roles will no longer include these entries.



</td>
<td valign="top">

Info only

</td>
<td valign="top">

Deprecated

</td>
<td valign="top">

Announcement

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

Business Data Orchestration

</td>
<td valign="top">

2026-02-19

</td>
<td valign="top">

2026-02-19

</td>
</tr>
<tr>
<td valign="top">

Business Data Orchestration

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

New Key for Distribution Models

</td>
<td valign="top">

With this release, Distribution Models will now use two separate keys.

-   A system-generated Model-ID is introduced as the technical key for SAP S/4 HANA integration. The Model-ID is created automatically, cannot be changed, and is used as a filter value in the SAP S/4 HANA applications Monitor Replication and Replicate by Replicate Model.

-   A Model-Name is introduced as the business-relevant identifier and replaces the previously displayed Model-ID in the UI.

    The Model-Name can be defined and adjusted.


For existing Distribution Models, the Model-Name is automatically initialized with the previously used Model-ID.

</td>
<td valign="top">

Info only

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2026-01-15

</td>
<td valign="top">

2026-01-15

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Integration Models

</td>
<td valign="top">

A new master data type is released to production - sap.odm.procurement.orgunit.PurchasingOrganizationPlantAssignment

For more information, see [Integration Models](../about-this-service/integration-models-8882bf9.md)

</td>
<td valign="top">

Info only

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2025-07-30

</td>
<td valign="top">

2025-07-30

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

About This Service

</td>
<td valign="top">

Additional information related to Master Data Integration such as, links to service roadmap,technology blogs, customer stories etc, can be found in the newly renamed topic [Learning Journey](../about-this-service/learning-journey-12f9f4b.md).

</td>
<td valign="top">

Info only

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

Changed

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2025-04-25

</td>
<td valign="top">

2025-04-29

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Monitoring and Troubleshooting

</td>
<td valign="top">

The troubleshooting guide and FAQs for SAP Master Data Integtration is now available under [Monitoring and Troubleshooting](../monitoring-and-troubleshooting/monitoring-and-troubleshooting-25b9501.md). The content has been migrated from the Guided Answers tool, as its depricated.

</td>
<td valign="top">

Info only

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

Changed

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2025-04-17

</td>
<td valign="top">

2025-04-28

</td>
</tr>
<tr>
<td valign="top">

Business Data Orchestration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Deprecation of **Configure Context** and **Configure Object ID Behavior** applications

</td>
<td valign="top">

As of the end of this year, the applications **Configure Context** and **Configure Object ID Behavior** will be deprecated. There will be no direct replacement for these applications, as they are no longer needed for the continued distribution of master data between SAP S/4 HANA and other components.

However, please note the following:

-   The applications will remain available for the time being, including the option to access them via SAP S/4 HANA in Business Data Orchestration.
-   Roles that were previously created will continue to function as before.
-   Newly created roles will no longer include these entries.



</td>
<td valign="top">

Info only

</td>
<td valign="top">

Deprecated

</td>
<td valign="top">

Announcement

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2025-08-21

</td>
<td valign="top">

2025-08-21

</td>
</tr>
<tr>
<td valign="top">

Business Data Orchestration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Create a Destination with Client Certificate Authentication

</td>
<td valign="top">

You can use client certificate authentication to establish an HTTP connection between your Business Data Orchestration application running on an SAP BTP, ABAP environmentt and an SAP Destination service configured for "ClientCertificateAuthentication". See [Create a Destination with Client Certificate Authentication](https://help.sap.com/docs/master-data-integration/sap-master-data-orchestration-8ce78b673ef04cc1bcfeb01c93ef7885/connecting-clients?locale=en-US&version=CLOUD#create-a-destination-with-client-certificate-authentication).

</td>
<td valign="top">

Info only

</td>
<td valign="top">



</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2024-04-01

</td>
<td valign="top">

2024-04-01

</td>
</tr>
<tr>
<td valign="top">

Business Data Orchestration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Display Clients

</td>
<td valign="top">

You can now display read-only information of all clients connected to an SAP Master Data Integration tenant. For more information, see [Display Clients](https://help.sap.com/docs/master-data-integration/sap-master-data-orchestration-8ce78b673ef04cc1bcfeb01c93ef7885/display-clients-beta?locale=en-US&state=DRAFT&version=CLOUD).

</td>
<td valign="top">

Info only

</td>
<td valign="top">



</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2024-04-01

</td>
<td valign="top">

2024-04-01

</td>
</tr>
<tr>
<td valign="top">

Business Data Orchestration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Rebranding Changes

</td>
<td valign="top">

We have *renamed* the SAP Master Data Orchestration. The service will now be referred to as *Business Data Orchestration*.

</td>
<td valign="top">

Info only

</td>
<td valign="top">



</td>
<td valign="top">

Changed

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2024-04-01

</td>
<td valign="top">

2024-04-01

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Service Degradation

</td>
<td valign="top">

SAP Master Data Integration service is currently suffering from a service degradation. For more information, see [3344090](https://me.sap.com/notes/3344090) 

</td>
<td valign="top">

Info only

</td>
<td valign="top">



</td>
<td valign="top">

Announcement

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2023-06-15

</td>
<td valign="top">

2023-06-15

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Pricing Information

</td>
<td valign="top">

An overview of the two service plans for Master Data Integration service and their pricing schemes.

Action: For more information, see [What Is Master Data Integration?](../about-this-service/what-is-master-data-integration-dab76d5.md).

</td>
<td valign="top">

Info only

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

Announcement

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2023-02-13

</td>
<td valign="top">

2023-02-13

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

New ODM Entities Released

</td>
<td valign="top">

The following ODM entities have been released to production:

-   sap.odm.finance.ExchangeRate 4.0.0

-   sap.odm.assetmanagement.Equipment 5.1.0

-   sap.odm.assetmanagement.FunctionalLocation 5.0.0

-   sap.odm.product.Product 5.0.0

-   sap.odm.product.ProductGroup 5.0.0


Action: for more information, see [Integration Models](../about-this-service/integration-models-8882bf9.md).

</td>
<td valign="top">

Recommended

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2023-02-13

</td>
<td valign="top">

2023-01-26

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Optional GTID Instance Configuration

</td>
<td valign="top">

You can now configure the Globally Unique Tenant ID \(GTID\) for a client as `globalTenantId` for a service instance of Master Data Integration in the BTP cockpit. It is used to provide last significant writer’s logical system information to consumer client.

Action: For more information, see [Connecting Applications](../initial-setup-and-administration/connecting-applications-69ae614.md)

</td>
<td valign="top">

Required

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2023-01-18

</td>
<td valign="top">

2023-01-18

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Removal of Unused ODM Product Versions from Production

</td>
<td valign="top">

According to ODM and the IES, versions `2.3.0` as well as `4.0.0` of entity `sap.odm.product.Product` were never adopted, and hence are not used in any SAP solution. These versions are removed from the **SAP One Domain Model Support** documentation.

Action: for more information, see [Integration Models](../about-this-service/integration-models-8882bf9.md).

</td>
<td valign="top">

Info only

</td>
<td valign="top">

Deleted

</td>
<td valign="top">

Changed

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2023-01-18

</td>
<td valign="top">

2023-01-18

</td>
</tr>
<tr>
<td valign="top">

Master Data Orchestration

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Documentation for General Setup of SAP Master Data Orchestration

</td>
<td valign="top">

A documentation for the general setup of SAP Master Data Orchestration is now available. For more information, see [General Setup of Business Data Orchestration](https://help.sap.com/viewer/8ce78b673ef04cc1bcfeb01c93ef7885/CLOUD/en-US/0bed505b149b4ec6af24bf503a45708b.html "Get an overview of Business Data Orchestration, of master data distribution and push and pull modes.") :arrow_upper_right: 

</td>
<td valign="top">

Info only

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

SAP Business Technology Platform

</td>
<td valign="top">

2022-11-30

</td>
<td valign="top">

2022-11-30

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

`logSys` Service Instance Configuration

</td>
<td valign="top">

Consuming clients can request additional metadata for records via sending request. `logSys` metadata includes last significant writer's logical system information of an event.

Action: for more information, see [Connecting Applications](../initial-setup-and-administration/connecting-applications-69ae614.md) 

</td>
<td valign="top">

Recommended

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

 

</td>
<td valign="top">



</td>
<td valign="top">

2022-07-27

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Monitoring and Troubleshooting

</td>
<td valign="top">

Troubleshooting information for Master Data Integration are now available in the Guided Answers Tool.

Action: For more information, see [Monitoring and Troubleshooting](../monitoring-and-troubleshooting/monitoring-and-troubleshooting-25b9501.md) 

</td>
<td valign="top">

Recommended

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

 

</td>
<td valign="top">



</td>
<td valign="top">

2022-05-17

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Extensibility v1 API

</td>
<td valign="top">

To enable extensibility for Business Partners across APIs \(REST, SOAP and ODATA\) from one single API, we released Extensibility API v1. With this release it will be possible to extend ODM entities using SAP Master Data Orchestration. This is restricted to entities that are annotated with “@odm.extensible”.

Action: For more information, see [Extensibility](../initial-setup-and-administration/extensibility-7612e09.md) 

</td>
<td valign="top">

Required

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

 

</td>
<td valign="top">



</td>
<td valign="top">

2022-05-13

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Deprecation of v0 Extensibility for Business Partner \(SOAP and REST\)

</td>
<td valign="top">

As of Q2 2022, v0 API Extensibility is depricated. This is no longer used by customers or stakeholders, but only used internally by SAP Master Data Orchestration. The related SOAP and REST Extensibility documentation will be soon deleted.

</td>
<td valign="top">

Recommended

</td>
<td valign="top">

Deprecated

</td>
<td valign="top">

Changed

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

 

</td>
<td valign="top">



</td>
<td valign="top">

2022-05-13

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Document removal of SOAP APIs for Product and other related Product configurations

</td>
<td valign="top">

As of today, there is no productive customer usage on Product SOAP APIs and other Product related configurations. Hence, SOAP APIs for Product is planned for decommission by end of April 2022.

</td>
<td valign="top">

Info only

</td>
<td valign="top">

Deleted

</td>
<td valign="top">

Changed

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

 

</td>
<td valign="top">



</td>
<td valign="top">

2022-04-29

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Mandatory Write Permissions in Master Data Integration Configuration

</td>
<td valign="top">

Write permissions need to be explicitly configured when connecting clients with Master Data Integration.

Consequences:

-   Every new client connected to SAP Master Data Integration will by default have no permission to write any master data objects.
-   Existing integrations/configurations\(created until 31st of March 2022\) will continue to receive default write permissions to all available entities. It is recommended that clients update their existing SAP Master Data Integration service instance configurations accordingly.

Action: For more information, see [Connecting Applications](../initial-setup-and-administration/connecting-applications-69ae614.md) 

</td>
<td valign="top">

Recommended

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

Announcement

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

 

</td>
<td valign="top">



</td>
<td valign="top">

2022-04-01

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Safeguarding Mechanism for Disconnecting Clients

</td>
<td valign="top">

Deleting the last service instance of SAP Master Data Integrationfrom a subaccount has the effect of deleting the tenant of this subaccount together with all data to this tenant. If you do not intend to delete the tenant, make sure to always have at least one service instance of the Master Data Integration service in the subaccount.

Action: For more information, see [Disconnecting Applications](../initial-setup-and-administration/disconnecting-applications-d09d7b9.md) and Deleting a Tenant section in [Creating Tenants](../initial-setup-and-administration/creating-tenants-6e3b768.md) 

</td>
<td valign="top">

Required

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

Changed

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

 

</td>
<td valign="top">



</td>
<td valign="top">

2022-03-15

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Read Access Logging Enhancements

</td>
<td valign="top">

SAP Master Data Integration supports read access logging configuration by using the annotations from the ODM model.

Action: For more informatiom, see [Read Access Logging](../security/read-access-logging-52d0850.md) 

</td>
<td valign="top">

Recommended

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

 

</td>
<td valign="top">



</td>
<td valign="top">

2022-03-08

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Protect administrative access by Multi Factor Authentication

</td>
<td valign="top">

As part of securing our GenericConfiguration Odata API, we have introduced special scope check for GenericConfiguration. Customers are now required to access GenericConfiguration Odata API with a Business User. To assign the required scopes to the Business User please add`BusinessConfigurationAdmin` role to the user.

</td>
<td valign="top">

Recommended

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

New

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

 

</td>
<td valign="top">



</td>
<td valign="top">

2022-02-22

</td>
</tr>
<tr>
<td valign="top">

Master Data Integration 

</td>
<td valign="top">

-   Cloud Foundry



</td>
<td valign="top">

Removal of`BusConfignVersion` attribute from Business System Configuration.

</td>
<td valign="top">

As part of Improving the GenericConfiguration Odata API which stores Master Data Integration Business System name for Business Partner, the following two attributes are no longer required/supported:

1.  BusConfignVersion
2.  BusConfignIsDeleted



</td>
<td valign="top">

Required

</td>
<td valign="top">

General Availability

</td>
<td valign="top">

Changed

</td>
<td valign="top">

Technology

</td>
<td valign="top">

Not applicable

</td>
<td valign="top">

 

</td>
<td valign="top">



</td>
<td valign="top">

2022-02-18

</td>
</tr>
</table>

