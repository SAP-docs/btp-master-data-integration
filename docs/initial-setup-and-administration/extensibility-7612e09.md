<!-- loio7612e09f5908445a92f08db5ca33c18f -->

# Extensibility

SAP Master Data Integration service provides the possibility to add custom fields and nodes to the integration models. The default way of defining these fields is via the [Manage Business Object Type](https://help.sap.com/docs/SAP_MASTER_DATA_INTEGRATION/8ce78b673ef04cc1bcfeb01c93ef7885/8bc6da69e24f4720884e3d2665d17bd4.html?q=exten) configuration UI. This UI allows adding custom fields and nodes to all integration model entities of the SAP One Domain Model that are annotated with `@odm.extensible`.

All extension fields and nodes are valid for the One Domain Model version in which they are defined and for all following versions that are compatible. For more information, see [Integration Models](../about-this-service/integration-models-8882bf9.md).

Extension fields are not applied to previous versions, even if they are compatible. By default, extensions can be used in filters in REST-based extensions.

**Example:** Extending the `WorkforcePerson` object with the field `pilotLicense` in SAP One Domain Model version 2.0.0 will make the same extension field `pilotLicense` also available in the *compatible* `WorkforcePerson` of SAP One Domain Model version 3.0.0.

If the field was added to `WorkforcePerson` on version 3.0.0, it would not be available in `WorkforcePerson` on version 2.0.0.It is possible to define the same extension field additionally in version 2.0.0, although the fields are exactly matching.

