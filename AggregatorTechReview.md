## Metadata Aggregation Technology Review
2016-04-19

### Steps
* Ingest
* Cleanup
* Push to DPLA

### Tools

#### RepoX
* [homepage](http://repox.sysresearch.org/)
* [github](https://github.com/europeana/REPOX)
* [user manual](http://www.europeanaconnect.eu/documents/01a_Europeana_OAI_PMH_APPENDIX_User%20Manual.pdf)

Written in Java. Any machine with a Java Virtual Machine >= 6 (JRE or JDK) can run it. Available as a single install package. Administration occurs through a virtual (Jetty) web server.

Ingests & exports can be scheduled. Email alerts avaible for some event triggers. Visual schema mapper to build XSL transformations.

Supported metadata types for ingest:
* ESE
* ISO2709
* MarcXchange
* TEL-AP
* OAI_DC
* other _(??)_
        
Retreival methods:
* FTP
* HTTP
* OAI-PMH
* Z39.50

#### Heiðrun
* [wiki](https://digitalpubliclibraryofamerica.atlassian.net/wiki/display/TECH/Heidrun)
* [github](https://github.com/dpla/heidrun)

> The project technology is being developed with the goal of extending it into a generalized “aggregation system in a box” for DPLA Service Hubs.

Ruby on Rails application utilizing Krikri. Interacts with the Apache Marmotta triplestore usinging rdf-marmotta. Apache Solr for indexing, Blacklight for display, Apache Jetty for server virtualization.

Seems really tied to Hydra implementations (i.e. borrowing Hydra-fedora & hydra heads for storage & display).

##### KriKri
* [github](https://github.com/dpla/KriKri)

> [A] Ruby gem for metadata harvesting, mapping, and enrichment.

#### NCDHC
* [github](https://github.com/ncdhc)

Two stand alone web-interfaces for pre & post-harvest quality checking by contributers to service hubs.

##### DPLA Precheck

Tool built on slightly extended PHP 5. Allows hub submitters to "preview their content after the Hub has normalized it for submission to the DPLA." Slight configuration required for use.

##### Aggregation Tools
* [wiki](https://github.com/ncdhc/dpla-aggregation-tools/wiki)

Suite of tools built on slightly extended PHP 5.

    These tools help staff evaluate incoming Dublin Core feeds in three ways:
    * Displaying data that is mapped to each of the simple Dublin Core fields [DC MAPPING CHECKER]
    * Displaying the frequency of terms in each simple Dublin Core fields [DC FACET VIEWER]
    * Displaying records that are missing DPLA "required" fields [REQUIRED DATA CHECKER]

#### MOAI
* [homepage](http://moai.infrae.com/)
* [github](https://github.com/infrae/moai)

> MOAI has some interesting features not found in most OAI servers. Besides serving OAI, it can also harvest OAI. This makes it possible for MOAI to work as a pipe, where the OAI data can be reconfigured, cached, and enriched while it passes through the MOAI processing.

OAI server & harvester written in Python. Currently interaction is through a pretty low-level (command line vs. GUI).

#### Public Knowledge Project - Open Harvester Systems
* [homepage](https://pkp.sfu.ca/ohs/)

    _Server Requirements_
	* PHP >= 4.2.x (including PHP 5.x); Microsoft IIS requires PHP 5.x
	* MySQL >= 3.23.23 (including MySQL 4.x/5.x) or PostgreSQL >= 7.1
	  (including PostgreSQL 8.x)
	* Apache >= 1.3.2x or >= 2.0.4x or Microsoft IIS 6 (untested)
	* Operating system: Any OS that supports the above software, including
	  Linux, BSD, Solaris, Mac OS X, Windows

#### MINT
* [The MINT ingestion platform (autodownload)](http://www.athenaplus.eu/getFile.php?id=271)

#### Aggregators
* OAICat (OCLC)
* Celestial (Perl)
* OAIBiblio (PHP)
* pyoai (Python)
* Pioner (DLF)

#### LIDO
* [homepage](http://network.icom.museum/cidoc/working-groups/lido/what-is-lido/)

OAI-like schema for Museums

> LIDO is an XML harvesting schema. The schema is intended for delivering metadata, for use in a variety of online services, from an organization’s online collections database to portals of aggregated resources, as well as exposing, sharing and connecting data on the web. It is not intended to be used as a basis for a collection management system or to support loan and acquisition activities.