<!-- loio6e3b768903744f04a98915c3a3ab2223 -->

# Creating Tenants

This document explains how to create a tenant of SAP Master Data Integration. A tenant provides data isolation, ensuring neither data nor configuration is shared between different tenants of SAP Master Data Integration.



<a name="loio6e3b768903744f04a98915c3a3ab2223__prerequisites"/>

## Prerequisites

To create a tenant and use the SAP Master Data Integration service, you need a **Global Enterprise Account** for the SAP Business Technology Platform. For more information on obtaining a global account, see [Getting a Global Account](https://help.sap.com/docs/btp/sap-business-technology-platform/getting-global-account). For a comprehensive overview of the account model of SAP BTP, refer to [Account Model](https://help.sap.com/docs/btp/sap-business-technology-platform/account-model).

> ### Note:  
> SAP Master Data Integration service does not support Trial Accounts or Free Tier.



<a name="loio6e3b768903744f04a98915c3a3ab2223__procedure"/>

## Procedure

1.  **Create a Subaccount**: You must create the subaccount in one of the regions where SAP Master Data Integration is available. Region availability is described in the [data center availability](../about-this-service/data-center-availability-ab183ca.md). To learn more about creating and managing subaccounts, see [Managing Subaccounts Using the Cockpit](https://help.sap.com/docs/btp/sap-business-technology-platform/managing-subaccounts-using-cockpit).

> ### Note:  
> Each subaccount can have only one tenant of SAP Master Data Integration. You need multiple subaccounts to have multiple tenants of SAP Master Data Integration.

1.  **Subscribe to `SAP Master Data Integration Tenant`**: This should be done in the subaccount created in Step 1. For more information, see [Subscribe to Multitenant Applications Using the Cockpit](https://help.sap.com/docs/btp/sap-business-technology-platform/subscribe-to-multitenant-applications-using-cockpit?version=Cloud).

> ### Note:  
> If you do not subscribe to `SAP Master Data Integration Tenant` in your subaccount, a tenant of SAP Master Data Integration will be created automatically when you create the first service instance. However, it's recommended to create the tenant via the subscription before creating the first service instance to have more explicit control over the tenant life cycle.



<a name="loio6e3b768903744f04a98915c3a3ab2223__best-practices"/>

## Best Practices

1.  It is recommended to create a tenant of SAP Master Data Integration per landscape. For example, if you are following the three-system landscape setup \(development, test, production\), it is advisable to have three different tenants. This avoids unintended data sharing between the landscapes.
2.  A subaccount for an SAP Master Data Integration tenant should be exclusively used for managing the SAP Master Data Integration tenant.

You have completed setting up the tenant of SAP Master Data Integration. To connect an application to the newly created tenant of SAP Master Data Integration, see [Connecting Applications](connecting-applications-69ae614.md).

