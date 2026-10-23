<!-- loioe01bb46b7e09427aa37ac2da40198cf2 -->

# Connecting Applications via Service Instances

You'll learn how to establish the technical connectivity between an application and an SAP Master Data Integration tenant using a service instance. In this scenario, the application assumes the role of a client of SAP Master Data Integration. For simplicity, the term "application" refers to both applications and application tenants. We use "client" to describe an application with established technical connectivity to an SAP Master Data Integration tenant.

You'll learn how to establish the technical connectivity between an application and an SAP Master Data Integration tenant using a service instance. In this scenario, the application assumes the role of a client of SAP Master Data Integration. For simplicity, the term "application" refers to both applications and application tenants. We use "client" to describe an application with established technical connectivity to an SAP Master Data Integration tenant.

Examples of applications that integrate via service instances are the following SAP-branded cloud applications and on-premise applications:

-   [SAP S/4HANA Cloud, public edition](../integration/integrating-with-sap-s-4hana-cloud-public-edition-b3bb16f.md) 
-   [SAP S/4HANA Cloud, private edition](../integration/integrating-with-sap-s-4hana-adbf8ef.md) 
-   [SAP S/4HANA \(on-premise\)](../integration/integrating-with-sap-s-4hana-adbf8ef.md) 
-   [SAP Master Data Governance, Cloud Edition](../integration/integrating-with-sap-master-data-governance-mdg-a9ef55b.md) 
-   [SAP SuccessFactors Employee Central, Payroll](../integration/integrating-with-sap-successfactors-3276e31.md) 
-   [SAP Ariba](../integration/integrating-with-sap-ariba-c7062ee.md) 
-   [SAP Customer Experience](../integration/integrating-with-sap-subscription-billing-1304ebb.md) 
-   [SAP Entitlement Management](../integration/integrating-with-sap-entitlement-management-b04dcc1.md) 
-   [SAP Fieldglass](../integration/integrating-with-sap-fieldglass-677569e.md) 
-   [SAP Subscription Billing](../integration/integrating-with-sap-subscription-billing-1304ebb.md) 
-   [SAP Field Service Management](../integration/integrating-with-sap-field-service-management-d294aa5.md) 



<a name="loioe01bb46b7e09427aa37ac2da40198cf2__prerequisites"/>

## Prerequisites

-   Have a `SAP Master Data Integration Tenant`. For more information, see [How to Create a Tenant](creating-tenants-6e3b768.md).



<a name="loioe01bb46b7e09427aa37ac2da40198cf2__create-a-service-instance"/>

## Create a Service Instance

For each application you connect, create a dedicated service instance of SAP Master Data Integration from the SAP BTP Marketplace. Every application connecting to an SAP Master Data Integration tenant must use its own dedicated service instance.

> ### Note:  
> Using the same service instance to connect multiple applications is not supported. This can lead to unexpected behavior and inconsistencies.



<a name="loioe01bb46b7e09427aa37ac2da40198cf2__procedure"/>

## Procedure

Go to SAP BTP Cockpit to create a new service instance in your subaccount. For more information, see [Creating Service Instances](https://help.sap.com/docs/service-manager/sap-service-manager/creating-instances-in-other-environments).

Enter the following Master Data Integration specific information to configure a new service instance:

1.  **Service** : `Master Data Integration` 

2.  **Plan** : The following are the available service plans:

    -   `sap-integration` : To connect to SAP-branded cloud applications. For example, SAP S/4HANA Cloud, SAP S/4HANA Cloud Private Edition, or SAP SuccessFactors Employee Central. It must not be used for connecting other applications.
    -   `s4hana-onpremise` : To connect to SAP S/4HANA systems. It must not be used for connecting other applications.


> ### Note:  
> The `s4hana-onpremise` service plan is visible as a service plan option, if and only if you create the service instance in a BTPEA-/CPEA-enabled or Pay-As-You-Go-enabled BTP account. For more information, see [Entitlements and Quotas](https://help.sap.com/viewer/65de2977205c403bbc107264b8eccf4b/latest/en-US/00aa2c23479d42568b18882b1ca90d79.html).

1.  **Parameters** : Configure the below instance parameters manually in the JSON format.

    a. The `businessSystemId` attribute serves as a display name for the client. For more information, see [Configuring businessSystemIds for Client Applications](https://help.sap.com/docs/master-data-integration/sap-master-data-integration-dev/configuring-businesssystemids-for-client-applications?state=DRAFT).

    b. Provide a value for the mandatory `application` attribute based on the application that you intend to connect:


    <table>
    <tr>
    <th valign="top">

    Application
    
    </th>
    <th valign="top">

    Attribute value
    
    </th>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Ariba
    
    </td>
    <td valign="top">
    
    ariba
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Cloud for Customer
    
    </td>
    <td valign="top">
    
    c4c
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Commerce Cloud
    
    </td>
    <td valign="top">
    
    commerceCloud
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Concur
    
    </td>
    <td valign="top">
    
    concur
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP CPQ
    
    </td>
    <td valign="top">
    
    cpq
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Customer Data Cloud
    
    </td>
    <td valign="top">
    
    cdc
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Customer Data Platform
    
    </td>
    <td valign="top">
    
    cdp
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Fieldglass
    
    </td>
    <td valign="top">
    
    fieldglass
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Integration Suite \(Coud Integration\)
    
    </td>
    <td valign="top">
    
    ci
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Master Data Governance
    
    </td>
    <td valign="top">
    
    mdg
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Order Management Foundation
    
    </td>
    <td valign="top">
    
    omf
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Subscription Billing
    
    </td>
    <td valign="top">
    
    hrc
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP SuccessFactors Employee Central
    
    </td>
    <td valign="top">
    
    sfsf
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP SuccessFactors Employee Central Payroll
    
    </td>
    <td valign="top">
    
    sfsf
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP S/4HANA Cloud
    
    </td>
    <td valign="top">
    
    s4
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Project and Resource Management
    
    </td>
    <td valign="top">
    
    resource management
    
    </td>
    </tr>
    <tr>
    <td valign="top">
    
    SAP Field Service Management
    
    </td>
    <td valign="top">
    
    fsm
    
    </td>
    </tr>
    </table>
    
    For an overview of attributes and their purpose, see [Configuring Clients](configuring-clients-0f2dc78.md).

    To update the service instance or the parameters, see [Updating Service Instances](https://help.sap.com/docs/service-manager/sap-service-manager/updating-service-instances).




<a name="loioe01bb46b7e09427aa37ac2da40198cf2__creating-a-service-binding"/>

## Creating a Service Binding

To specify authentication between SAP Master Data Integration and applications, create a service binding for the relevant service instance. For more information, see [Creating Service Bindings](https://help.sap.com/docs/service-manager/sap-service-manager/creating-service-bindings-in-other-environments).

The service binding parameters determine the authentication mechanism. To learn which authentication mechanism a specific application supports and where to configure the artifacts of the chosen authentication mechanism, consult the respective application documentation. For more details, see [Integration](../integration/integration-a504461.md).



<a name="loioe01bb46b7e09427aa37ac2da40198cf2__authentication-with-oauth-20-and-mtls-and-externally-managed-certificates"/>

## Authentication with OAuth 2.0 and mTLS and Externally Managed Certificates

This authentication method establishes trust by specifying the public part of a certificate that the application will use to authenticate itself. Concretely, you can specify the certificate in `xsuaa.x509.certificate` within the service binding parameters. The example below is a general recommendation which disables certificate pinning for an easier certificate rotation.

```
{
   "xsuaa": {
      "credential-type": "x509",
      "x509": {
         "certificate": "-----BEGIN CERTIFICATE-----...-----END CERTIFICATE-----",
         "certificate-pinning": false
      }
   }
}
```

For a full list of the available attributes and a detailed explanation, see [Parameters for Self-Managed X.509 Certificates](https://help.sap.com/docs/btp/sap-business-technology-platform/parameters-for-self-managed-x-509-certificates).

Copy the following values from the created service binding into the connected application to ensure proper authentication:

```
{... "uaa": {... "certurl": "https://mdi-demo-ngayoao5.authentication.cert.sap.hana.ondemand.com", "clientid": "sb-5a3aae05-f755-40c1-a52e-56f60c3aee7c!b275951|one-mds-master!b9046" }, "uri": "https://one-mds.cfapps.sap.hana.ondemand.com"}
```



<a name="loioe01bb46b7e09427aa37ac2da40198cf2__authentication-with-oauth-20-and-mtls-and-certificates-managed-by-sap-authorization-and-trust-management-service"/>

## Authentication with OAuth 2.0 and mTLS and Certificates Managed by SAP Authorization and Trust Management Service

This authentication method establishes trust by generating a certificate and key, which the application uses to authenticate itself. The below example will generate a certificate key pair:

```
{ "xsuaa": { "credential-type": "x509", "x509": { "key-length": 2048, "validity": 7, "validity-type": "DAYS" } }}
```

For a full list of the available attributes and a detailed explanation, see [Parameters for X.509 Certificates Managed by SAP Authorization and Trust Management Service](https://help.sap.com/docs/btp/sap-business-technology-platform/parameters-for-x-509-certificates-managed-by-sap-authorization-and-trust-management-service).

Copy the following values from the created service binding into the connected application to ensure proper authentication:

```
{... "uaa": {... "certificate": "-----BEGIN CERTIFICATE-----...-----END CERTIFICATE-----", "certurl": "someUrl", "clientid": "sb-5a3aae05-f755-40c1-a52e-56f60c3aee7c!b275951|one-mds-master!b9046", "key": "-----BEGIN RSA PRIVATE KEY-----...-----END RSA PRIVATE KEY-----\n" }, "uri": "https://one-mds.cfapps.sap.hana.ondemand.com"}
```



<a name="loioe01bb46b7e09427aa37ac2da40198cf2__oauth-20-with-client-credentials"/>

## OAuth 2.0 with Client Credentials

This authentication method establishes trust by generating a set of client credentials, which the connected application uses to authenticate itself. Specifying no parameters, will generate a set of client credentials:

```
{}
```

Copy the following values from the created service binding into the connected application to ensure proper authentication:

```
{... "uaa": {... "clientid": "sb-5a3aae05-f755-40c1-a52e-56f60c3aee7c!b275951|one-mds-master!b9046", "clientsecret": "336b167b-df07-4448-8b79-5763168c1975$zZG7FKWVAJMO2pfJplPUsgy1LnZfR3BzwicgnuYusLY=", "url": "https://mdi-demo-ngayoao5.authentication.sap.hana.ondemand.com" }, "uri": "https://one-mds.cfapps.sap.hana.ondemand.com"}
```

> ### Caution:  
> The newly connected client does not yet have permissions to access data. For more details on how to provide the desired permissions, see [Maintenance of the Distribution Model in Business Data Orchestration](configuring-distribution-models-b033b0a.md).

