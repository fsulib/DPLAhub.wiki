### Metadata 2017-04 Agenda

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



