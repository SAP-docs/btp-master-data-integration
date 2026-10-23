<!-- loioa9ef55b0339f4a88bc461edd5b78d75e -->

# Integrating with SAP Master Data Governance \(MDG\)

SAP Master Data Integration service core functionality is to provide replication capabilities for applications that connect to the central master data database. However, SAP Master Data Integration is also supporting advanced master data processes with SAP Master Data Governance \(MDG\) on top.

Master Data Management capabilities with SAP Master Data Governance are for example:

-   **Consolidation** Consolidating master data into a single view for accurate analytics and operational insight \(continuously or on request, such as for initial load or mergers and acquisitions\).

-   **Central Governance** Creating master data in line with business processes \(such as integrated product development or supplier management\).

-   **Data Quality Management** Managing master data quality by defining, enforcing, monitoring, and improving quality.


> ### Note:  
> The support for SAP Master Data Governance use cases with integration to SAP Master Data Integration is currently limited to a pure replication scenario from SAP Master Data Governance to SAP Master Data Integration Service \(which means, creating records centrally in SAP Master Data Governance and only replicate the records via SAP Master Data Integration\).
> 
> Current replication scenarios in SAP Master Data Integration support [multi-writer scenarios](../features/support-for-multiwriter-scenarios-9121c31.md) in which changes to master data records are immediately replicated in the landscape. Additional governance processes, where customers can configure ownership for an SAP Master Data Governance system that instructs SAP Master Data Integration what data to replicate, are not yet supported. See [SAP Roadmap Explorer](https://roadmaps.sap.com/board?PRODUCT=73555000100800002242&range=CURRENT-LAST#;INNO=139B28CB2E8C1EDEA7CB8EB40108E288) for upcoming changes on master data governance.

Refer to [SAP Master Data Governance \(MDG\)](https://www.sap.com/products/technology-platform/master-data-governance.html) for more information.

