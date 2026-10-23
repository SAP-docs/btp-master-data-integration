<!-- loio0fd158fb368e4bd49928a72d7d1836a4 -->

# Data Protection and Privacy

Data protection is associated with numerous legal requirements and privacy concerns. In addition to compliance with general data protection and privacy acts, it is necessary to consider compliance with industry-specific legislation in different or regions. SAP provides specific features and functions to support compliance with regard to relevant legal requirements, including data protection. SAP does not give any advice on whether these features and functions are the best method to support company-specific, industry-specific, region-specific, or country-specific requirements.

Furthermore, this information should not be taken as advice or a recommendation regarding additional features that would be required in specific IT environments. Decisions related to data protection must be made on a case-by-case basis, considering the given landscape and the applicable legal requirements.

**Disclaimer**: SAP does not provide legal advice in any form. SAP software supports data protection compliance by providing security features and specific data protection-relevant functions, such as blocking and deletion of personal data. In many cases, compliance with applicable data protection and privacy laws will not be covered by a product feature. Definitions and other terms used in this document are not taken from a particular legal source.



<a name="loio0fd158fb368e4bd49928a72d7d1836a4__features-and-responsibilities-related-to-data-protection-and-privacy"/>

## Features and Responsibilities related to Data Protection and Privacy

Collecting consent and/or legal ground to process data subject's personal data is the responsibility of the clients of SAP Master Data Integration.

Personal data contained in records of SAP Master Data Integration will be deleted at request from a client. The deleted data is kept for the time necessary for the replication of the changes to other SAP Master Data Integration clients. For more information, see [Deletion of Master Data](deletion-of-master-data-4c705c4.md).

SAP Master Data Integration logs read access to fields that are marked as "potentially sensitive personal data" either in ODM models or in extensions.

Filters in Distribution Models can be used to reduce the amount of data accessible to a certain SAP Master Data Integration clients. This is a way that customers can use to minimize access to personal data present in the master data.

SAP Master Data Integration does not use nor provide any "automated decision processing" mechanism.

SAP Master Data Integration does not use nor provide any data anonymization mechanism.

