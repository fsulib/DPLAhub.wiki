### Metadata 2017-04-07 Agenda

#### Metadata Tech update
![Tech Stream](https://github.com/fsulib/DPLAhub/wiki/FL-DPLA_tech.png)
* FSU, UM, & FIU transformations done
  - Samples [here](https://github.com/fsulib/DPLAhub/wiki/Metadata#florida)
  - Some remaining exceptions getting passed & loggged
    - mostly due to empty XML elements i.e. `<dc:subject/>`
* Next: top-level script to tie individual scripts together
* Future:
  - More consistent error-handling & logging
  - DC & QDC analysis-scripts

#### Current Questions
* [FIU sets](http://dpanther.fiu.edu/sobek/SobekCM_oai.aspx?verb=ListSets) & DPLA collecting policy
* SobekCM thumbnail service
  - _needed for aggregation.preview_
* FIU duped `dc:publisher` elems
  ```xml
  <dc:subject>Alligators--Florida--Everglades.</dc:subject>
  <dc:publisher>Miami, Florida: J.N. Chamberlain</dc:publisher>
  <dc:publisher>Miami, Florida: J.N. Chamberlain</dc:publisher>
  <dc:rights>Please contact the owning institution for licensing and permissions. It is the users responsibility to ensure use does not violate any third party rights.</dc:rights>
  <dc:identifier>http://dpanther.fiu.edu/dpService/dpPurlService/purl/FI07050832/00001</dc:identifier>
  ```
  ```xml
  <dc:coverage>Homestead (Fla.)</dc:coverage>
  <dc:publisher>Chicago: CT Co.</dc:publisher>
  <dc:publisher>Chicago: CT Co.</dc:publisher>
  <dc:rights>Please contact the owning institution for licensing and permissions. It is the users responsibility to ensure use does not violate any third party rights.</dc:rights>
  <dc:identifier>http://dpanther.fiu.edu/dpService/dpPurlService/purl/FI07050842/00001</dc:identifier>
  ```
* Formalizing set names in repox

#### MD Roadmap
* Available [here](https://docs.google.com/spreadsheets/d/1pYo0AaBjnxFA3_ayXfGYpctId2g8sER6Q9t1jDuYg60/edit?usp=sharing)
* Upcoming:
  - FL-DPLA Metadata Requirements
  - Metadata remediation service


***

3 - Metadata remediation support pilot

We would use $18,500 to fund a pilot project to aid in metadata remediation of potential partners. We recognize that the state of an organization's metadata may be the biggest obstacle for participation in the Florida DPLA Service Hub. While we did not include metadata remediation as a service for partners in our proposal, we would like to use a portion of the Knight funding to explore potential models for assisting partners that are near ready status (i.e. have digitized collections and technical capacity to share the metadata) to get their metadata to a ready state. This would include:
  - Exploring use of students for the remediation work
  - Providing hands on training in use of tools like OpenRefine in order to better understand metadata trouble spots (for example, Paige Morgan the Digital Humanities Librarian at UMiami regularly teaches workshops on Open Refine)
  - Providing a day long consultation sessions with members of the metadata team 

A key part of the pilot would be exploring the cost of providing the service and potential business models for continuing to offer it in the future.

Our initial call for pilot sites will be in Tallahassee and Miami, with expansion to a broader set depending on uptake. 

The Metadata team, led by Matthew Miguez (Florida State University), will lead this work.

The deliverables would include:
  - At least three institutions with remediated metadata OR in a position to conduct remediation themselves;
  - An assessment of whether this service should continue; and
  - If the assessment is possible, a preliminary business plan for how that work would be supported.




