<!-- loio4c705c45b63946708a1d9dc26cfa9695 -->

# Deletion of Master Data

The main responsibility of SAP Master Data Integration service is to enable applications to synchronize their master data. The synchronization of possibly sensitive data, such as personal data, must also include the permanent deletion of it. In SAP Master Data Integration this is realized by features, which can be integrating in applications or administrators.

Once the deletion of a data record is triggered, the record and all associated attributes are **permanently deleted at the latest after 28 days**.

A notification is sent to consuming clients when the deletion was triggered. However, the permanent deletion of the specific data record can occur before the end 28 days deletion period. This can happen if there are multiple changes occurring between two subsequent delta loads of a consuming client.

Clients that did not synchronize for 28 days get an error response indicating that the delta token is outdated. Those clients have to perform an initial load such that the deletion is performed.



<a name="loio4c705c45b63946708a1d9dc26cfa9695__disconnecting-clients-deletion-of-master-data-records"/>

## Disconnecting Clients: Deletion of Master Data Records

Master data is not automatically deleted from SAP Master Data Integration when a client is disconnected. If there are still active Master Data Integration service instances, the data is still available.

Therefore, we recommend you to complete the following steps before disconnecting a client:

-   Determine all master data in the overall client landscape that is not required by other clients connected to the same Master Data Integration tenant. This data does not serve any business purpose after the deleted client is off-boarded.

-   Ensure deletion of such data when disconnecting the client.

    -   Deletion of master data can be initiated by clients.

        For more information on disconnecting clients, see [Disconnecting Applications](../initial-setup-and-administration/disconnecting-applications-d09d7b9.md).

    -   For business partner master data, refer to [Deletion of Business Partner in Master Data Integration](deletion-of-master-data-4c705c4.md#loio4c705c45b63946708a1d9dc26cfa9695__deleting-of-business-partner-in-sap-master-data-integration).




<a name="loio4c705c45b63946708a1d9dc26cfa9695__deleting-of-master-data-records-in-sap-master-data-integration"/>

## Deleting of Master Data Records in SAP Master Data Integration

The main responsibility of SAP Master Data Integration is to maintain a consistent state regarding master data across connected clients by distributing change events. Change events may contain personal data, therefore Master Data Integration also must guarantee that personal data is deleted. To balance between these requirements, the service applies a general deletion strategy.

-   Deletion of master data records can be triggered by clients connected to Master Data Integration.
-   After successfully processing a delete request from a client, Master Data Integration informs all downstream clients that have access to this record about this deletion event.
-   Each downstream client is expected to take care of deletion in local persistence upon receiving the corresponding event from Master Data Integration.
-   Deletion events can only be retrieved by clients within 28 days after the deletion of a master data record.



<a name="loio4c705c45b63946708a1d9dc26cfa9695__deleting-of-business-partner-in-sap-master-data-integration"/>

## Deletion of Business Partner in SAP Master Data Integration

In SAP Master Data Integration, the deletion of a business partner record is a consequence of a request to block the record.Blocking means restricting access to data under the condition that processing of personal data is no longer required for its primary business purpose.This condition is called **end-of-purpose**.

-   For Business Partner master data type, deletion of records can only be initiated via SAP S/4HANA, SAP S/4HANA Cloud Public Edition or SAP S/4HANA Cloud Private Edition via EoP check and Block API calls. For more information, refer to:

    -   [Blocking Master Data in SAP S/4HANA](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/c9b5e9de6e674fb99fff88d72c352291/bf4e8b4b479c45a0a7dafa0960250986.html?locale=en-US&version=2023.003)
    -   [Simplified Blocking and Deletion in SAP S/4HANA Cloud Public Edition](https://help.sap.com/docs/SAP_S4HANA_CLOUD/55a7cb346519450cb9e6d21c1ecd6ec1/4ebfaca493ed488796aadb2fe59023f4.html?locale=en-US&version=2502.500)

-   SAP Master Data Integration does not support unblocking of Business Partner.
-   SAP Master Data Integration does not perform any business purpose validation in connected applications or business systems before responding to End of Purpose check and block requests.



<a name="loio4c705c45b63946708a1d9dc26cfa9695__configuration-for-sap-s4hana"/>

## Configuration for SAP S/4HANA or SAP S/4HANA Cloud Private Edition

To maintain the SAP Information Lifecycle Management service configuration for blocking and deletion in the SAP S/4HANA client, refer to [SAP Information Lifecycle Management](https://help.sap.com/viewer/7ce8e5dc89d7407e8baa9de7b775f31f/LATEST/en-US/7fe188e04fdd462e8ec330bb80efc389.html).



<a name="loio4c705c45b63946708a1d9dc26cfa9695__soa-manager-configuration-for-blocking-and-end-of-purpose-check-interfaces"/>

## SOA Manager Configuration for Blocking and End-of-Purpose Check Interfaces

Once you complete the SAP Information Lifecycle Management of purpose configuration, you need to configure SOA Manager, which is required to send end-of-purpose check and block request to the SAP Master Data Integration tenant.

*Proxy Information for SOA Manager Configuration* 


<table>
<tr>
<th valign="top">

Internal Name

</th>
<th valign="top">

Name

</th>
<th valign="top">

Namespace

</th>
<th valign="top">

Description

</th>
</tr>
<tr>
<td valign="top">

CO\_ABABUSINESS\_PARTNER\_EOPREMO

</td>
<td valign="top">

ABABusinessPartnerEOPRemoteOut

</td>
<td valign="top">

`http://sap.com/xi/ABA` 

</td>
<td valign="top">

End-of-purpose check for business partner

</td>
</tr>
<tr>
<td valign="top">

CO\_ABABUSINESS\_PARTNER\_EOPCOMP

</td>
<td valign="top">

ABABusinessPartnerEOPComplout

</td>
<td valign="top">

`http://sap.com/xi/ABA` 

</td>
<td valign="top">

Block business partner

</td>
</tr>
</table>



<a name="loio4c705c45b63946708a1d9dc26cfa9695__configuration-steps"/>

## Configuration Steps

-   Open transaction **SOAManager**.
-   On the **Service Administration** tab, choose **Web Service Configuration**.
-   On the **Design Time Object Search** tab, select **Object Type** as **Consumer Proxy** from the dropdown and give the **Object Name** as **ABABusinessPartnerEOPRemoteOut**.
-   In the **Define Logical Ports** screen, select **Manual Configuration** from the **Create** dropdown.
-   Give a logical port name and description.
-   In **Consumer Security**, select **Authentication Settings** as **User ID / Password** and give the SAP Master Data Integration ClientID as username and Client Secret as the password of your tenant.
-   Provide the URL in this format: `<mdi_url>/businesspartner/v0/soap/BusinessPartnerResponseEOPRemoteIn?tenantId={subdomain_name}`.

For the other interface, use the following table to configure the URL in the required format. It can be fetched from “uri” present in the service keys of the service instance.


<table>
<tr>
<th valign="top">

Name

</th>
<th valign="top">

URL

</th>
</tr>
<tr>
<td valign="top">

ABABusinessPartnerEOPComplout

</td>
<td valign="top">

`<mdi_url>/businesspartner/v0/soap/BusinessPartnerEOPComplIn?tenantId={subdomain_name}` 

</td>
</tr>
</table>

-   In the SOAP Protocol tab, select the following values:
    -   Message ID Protocol: SAP Message ID
    -   Data Transfer Scope: Basic Data Transfer
    -   Transfer Protocol: Transfer via SOAP Header

-   Choose **Finish**.

> ### Note:  
> Check the correctness of the configuration by using “ping Web service”. A 403 response indicates the correct configuration.



<a name="loio4c705c45b63946708a1d9dc26cfa9695__section_xml_h3l_zfc"/>

## Configuration for SAP S/4HANA Cloud Public Edition

Refer to the following information:

-   [ILM Data Destruction](https://help.sap.com/docs/SAP_S4HANA_CLOUD/f544846954f24b9183eddadcc41bdc3b/644c185374f5499096ef09a8791226da.html?locale=en-US&version=1905.500)
-   [Set Up Business Partner, Customer and Supplier Blocking Integration \(SAP\_COM\_0091\)](https://help.sap.com/docs/s4hana-best-practices/setting-up-invoice-processing-with-sap-central-invoice-management-4n6/set-up-business-partner-customer-and-supplier-blocking-integration-sap-com-0091?locale=en-US&state=DRAFT&version=2508)

