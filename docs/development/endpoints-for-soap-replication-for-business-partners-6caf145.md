<!-- loio6caf1450badb467f8b00fcd203c76925 -->

# Endpoints for SOAP Replication for Business Partners

Following are the endpoints for SOAP replication in SAP Master Data Integration - Business Partners. You can call these endpoints through HTTP POST requests:

**<base\_uri\>** value corresponds to **uri** value retrieved from **SAP BTP Cockpit \> Subaccount \> Spaces \> Service \> Service Instance \> Service Keys**.


<table>
<tr>
<th valign="top">

Endpoint

</th>
<th valign="top">

Sample Code

</th>
</tr>
<tr>
<td valign="top">

BusinessPartner Inbound

</td>
<td valign="top">

`<base_uri>/businesspartner/v0/soap/BusinessPartnerBulkReplicateRequestIn` 

</td>
</tr>
<tr>
<td valign="top">

BusinessPartner Confirmation Inbound

</td>
<td valign="top">

`<base_uri>/businesspartner/v0/soap/BusinessPartnerBulkReplicateRequestConfIn` 

</td>
</tr>
<tr>
<td valign="top">

BusinessPartner Relationship Inbound

</td>
<td valign="top">

`<base_uri>/businesspartner/v0/soap/BusinessPartnerRelationshipBulkReplicateRequestIn` 

</td>
</tr>
<tr>
<td valign="top">

BusinessPartner Relationship Confirmation Inbound

</td>
<td valign="top">

`<base_uri>/businesspartner/v0/soap/BusinessPartnerRelationshipBulkReplicateRequestConfirmIn` 

</td>
</tr>
<tr>
<td valign="top">

KeyMapping Inbound

</td>
<td valign="top">

`<base_uri>/businesspartner/v0/soap/KeyMappingBulkReplicateRequestIn` 

</td>
</tr>
<tr>
<td valign="top">

KeyMapping Confirmation Inbound

</td>
<td valign="top">

`<base_uri>/businesspartner/v0/soap/KeyMappingBulkReplicateRequestConfirmIn` 

</td>
</tr>
</table>

These endpoints support Basic Authentication and OAuth authentication.

-   In Basic Authentication: **username** is the **clientid** and **password** is the **clientsecret** from your service keys.
-   In OAuth Authentication: Token can be generated using **clientid**, **clientsecret** and **uaa.url** from your service keys.

> ### Note:  
> 1.  If you are using Basic Authentication, the URL query parameter **tenantId** is mandatory. The value of this parameter corresponds to **identityzone** from your service keys.
> 
>     For example:
> 
>     ```
>     https://one-mds.cfapps.<region>.hana.ondemand.com:443/businesspartner/v0/soap/BusinessPartnerBulkReplicateRequestIn?tenantId=<identityzone>
>     ```
> 
> 2.  SOAP endpoints of Master Data Integration also support HEAD requests. This enables clients to check connectivity with the SOAP APIs of Master Data Integration. For example:
>     -   When performing "Check Connection" on Communication Arrangement UI in SAP S/4HANA Cloud.
>     -   When performing "Ping Web Service" in SOAMANAGER in SAP S/4HANA.

