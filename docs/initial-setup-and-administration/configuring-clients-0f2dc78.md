<!-- loio0f2dc7862e994d788fffeaa5f570ac2f -->

# Configuring Clients

It is recommended to provide the following client configuration for every client which you connect to SAP Master Data Integration.



<a name="loio0f2dc7862e994d788fffeaa5f570ac2f__businesssystemid"/>

## `businessSystemId` 

The `businessSystemId` attribute identifies a client. Hence, it is recommended to set the `businessSystemId`. This identifier is maintained in the form of the `businessSystemId` service instance parameter. If it is not provided, the client is identified by a technical identifier, for example, when configuring permissions in SAP Business Data Orchestration.

For more details, see [Configuring `businessSystemId`](configuring-businesssystemids-for-client-applications-b99332f.md).



<a name="loio0f2dc7862e994d788fffeaa5f570ac2f__configuring-permissions"/>

## Configuring Permissions

Master Data Integration allows you to configure which data a client is allowed to read and/or modify. These permissions are maintained in the form of distribution models in SAP Business Data Orchestration.

For more details, see [Configuring Permissions](configuring-permissions-8fe4492.md).



<a name="loio0f2dc7862e994d788fffeaa5f570ac2f__situational-client-configuration"/>

## Situational Client Configuration

The following configuration options allow you to specify additional identifiers for the client. Unless specified otherwise in scenario documentation, these identifiers are not required.



<a name="loio0f2dc7862e994d788fffeaa5f570ac2f__globaltenantid"/>

## `globalTenantId` 

Sets the `globalTenantId` attribute for clients. This attribute defines the Globally Unique Tenant ID \(GTID\) returned by the Master Data Integration Events API when identifying the client as the last significant writer of master data. Configure this only if the client documentation requires it.

For more details, see [Configuring `globalTenantId`](configuring-globaltenantid-e23428e.md).



<a name="loio0f2dc7862e994d788fffeaa5f570ac2f__logsys"/>

## `logSys` 

Sets the `logSys` attribute of the client. This attribute defines the logical system identifier returned by the SAP Master Data Integration Events API when identifying the client as the last significant writer of master data. Configure this only if the client documentation requires it.

For more details, see [Configuring `logSys`](configuring-logsys-a59464b.md).

