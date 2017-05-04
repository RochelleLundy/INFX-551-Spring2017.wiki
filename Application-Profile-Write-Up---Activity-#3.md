**Class Activity - Application Profiles  (Rochelle Lundy)**

**What elements are necessary to meet your stakeholders&#39; expectations?**

We looked to three sources in generating a list of metadata elements able to meet the expectations of our anticipated stakeholders:  1) results of our user stories activity, 2) metadata applied to similar data collections, 3) current list of potential datasets for inclusion in our repository.

Our user stories suggested the following required metadata elements for datasets in our repository:

- Geographic scope
- Author and/or publisher
- Data collection method
- Keywords indicating recyclable item and material types mentioned

Metadata applied to similar data collections suggested the following required metadata elements for datasets in our repository:

- Unique identifier
- Title
- Description
- Contact point/responsible party
- Temporal scope
- Date of publication
- Date of most recent update
- Frequency of updates
- Format(s) available
- URL for access and/or download
- Rights and/or license information

Reviewing our current list of potential datasets for inclusion in the repository suggested an additional required metadata element:

- Category/type of dataset
  - Because we have elected to keep the topical scope of our repository broad, including any recycling-related data relevant to our geographic scope (currently Washington state, with potential expansion to other states in the Pacific Northwest), many of our stakeholders will likely wish to differentiate datasets of different types
  - Proposed possible categories/types include recycling routes, recycling facilities, recycling rules/policies, recycling rates/measurements,

**Will an existing schema meet all of these requirements?**

We determined that DCAT would provide an appropriate metadata standard by which we can meet virtually all of our requirements. DCAT is widely used in the data sectors relevant to recycling data and numerous extensions and modifications of the standard exist for public sector data, suggesting that it can be adapted to new needs and ideas. In addition, numerous examples and guides for use of DCAT exist online – a list of potentially useful DCAT resources we discovered during this activity and may wish to consult in future is included herein as Appendix A for our reference.

We anticipate that our list of required metadata elements could be mapped to DCAT as follows:

| **Proposed Element List** | **Corresponding DCAT Property/ies** | **Preliminary Notes for Development of Full Application Profile** |
| --- | --- | --- |
| Unique identifier | dct:identifier | mandatory; define identifier scheme |
| Title | dct:title | mandatory |
| Description | dct:description | mandatory |
| Author and/or publisher | dct:creator; dct:publisher | mandatory; unbounded |
| Contact point/responsible party | dcat:contactPoint | optional; unbounded |
| Date of publication | dct:issued | mandatory; adopt standardized format for date |
| Date of most recent update | dct:modified | optional; adopt standardized format for date |
| Frequency of updates | dct:accrualPeriodicity | optional; adopt standardized format for time intervals |
| Geographic scope | dct:spatial | mandatory; unbounded; adopt standardized vocabulary for geographic names; aim to provide geographic metadata at multiple relevant levels - state, county, city, etc. |
| Temporal scope | dct:temporal | mandatory; adopt standardized format for time intervals |
| Format(s) available | dcat:distribution | mandatory; unbounded |
| URL for access and/or download | dcat:landingPage | mandatory |
| Rights and/or license information | dct:rights; dct:license | optional |
| Keywords | dcat:keyword | mandatory; unbounded; define controlled (but extensible) vocabulary of keywords for the repository to supply values, including  keywords for recyclable materials and recyclable items |
| Category/type | dcat:theme | mandatory; unbounded; define controlled vocabulary of dataset types/categories for the repository to supply values |

**If not what extensions or modifications are needed?**

The only required element on our proposed list for which there is not an obvious corresponding DCAT property is the element reflecting the methodology by which data were collected. That element could potentially be adopted from a social science-oriented metadata standard or the dcat:keyword property could be used to represent collection methodology, particularly if a controlled vocabulary of collection methodology keywords were defined at the repository level.

**How does this align with the repository software (CKAN) that you have chosen?**

DCAT and DCAT-based schemas are reported to incorporate well with CKAN, which to some extent bases its own metadata fields on DCAT, and many CKAN data collections utilize DCAT. A number of DCAT-CKAN mappings exist, and at least one extension assists with importing DCAT metadata into CKAN - [https://github.com/ckan/ckanext-dcat](https://github.com/ckan/ckanext-dcat).

**Appendix A – DCAT Examples/Guides**

W3C DCAT Standard - [https://www.w3.org/TR/vocab-dcat/](https://www.w3.org/TR/vocab-dcat/)

W3C Data on the Web Best Practices - [https://www.w3.org/TR/dwbp/#intro](https://www.w3.org/TR/dwbp/#intro) (guide includes numerous examples of DCAT use for data description)

Project Open Data Metadata Resources - [https://project-open-data.cio.gov/v1.1/metadata-resources/](https://project-open-data.cio.gov/v1.1/metadata-resources/) (table showing correspondence of fields/properties used in various standards and platforms, including DCAT and CKAN API)

DCAT-AP Implementation Guide - [https://lists.w3.org/Archives/Public/public-dwbp-wg/2015Jul/att-0010/DCAT-APimplementationguide.pdf](https://lists.w3.org/Archives/Public/public-dwbp-wg/2015Jul/att-0010/DCAT-APimplementationguide.pdf) (implementation guide for European Commission Application Profile using DCAT schema)

DCAT-AP implementation example in XML - [https://taskman.eionet.europa.eu/projects/linkeddata/wiki/DCAT-AP\_example](https://taskman.eionet.europa.eu/projects/linkeddata/wiki/DCAT-AP_example)