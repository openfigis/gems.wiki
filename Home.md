Welcome to the GEMS wiki!

[GEMS](https://github.com/openfigis/gems/wiki) - **G**IS **E**nforcing **M**etadata & **S**emantics, is a piece of Java software currently developed by the [FAO Fishery & Aquaculture Department](http://www.fa2o.org/fishery) to perform the batch **creation** and **web-publication** of GIS layers and their associated metadata.

**Table of Contents**

[**1. Context & Objectives**](#gems_objectives)<br/>
[**2. Overview**](#gems_overview)<br/>
[**3. Success stories**](#gems_stories)<br/>
[3.1 GIS Data collections disseminated with GEMS](#gems_story_collections)<br/>
[3.2 Introducing a methodology for enabling a Geo Linked Open Data](#gems_story_geolod)<br/>
[**4. Promoting & Implementing standards**](#gems_standards)<br/>
[4.1 Today](#gems_standards_today)<br/>
[4.2 Tomorrow](#gems_standards_tomorrow)<br/>
[**5. Understanding GEMS**](#gems_use)<br/>
[5.1 Concepts](#gems_concepts)<br/>
[5.2 How to use it](#gems_howto)<br/>
[5.2 Business logic](#gems_logic)<br/>
[**6. Developing GEMS**](#gems_dev)<br/>
[6.1 Software architecture](#gems_architecture)<br/>
[6.2 Third-party Technologies](#gems_technologies)<br/>
[6.3 Limitations / Perspectives](#gems_perspectives)<br/>
[6.4 Source code](#gems_sourcecode)<br/>
[6.5 Issue reporting](#gems_issues)<br/>
[6.6 Fundings](#gems_fundings)<br/>

<a name="gems_objectives"/>
### 1. Context & Objectives
***

The need to disseminate and describe properly GIS data across the web is growing, and becomes part of institutional objectives. Best practices are reinforced by the implementation of internationnally-recognized standards such as ISO and OGC, and regulations such as the EC INSPIRE directive. To reach these objectives and guarantee that standards are implemented and best practices followed, simple tools are needed to facilitate the geographic information management, with the data managers as main target audience.

GEMS is one of these simple tools. It intends to facilitate the co-management of GIS **web data** (layers) and their **metadata description**, following an ***operational***, ***iterative*** & ***cost-efficient*** implementation approach. GEMS is born from an initial brainstorming in the [FIGIS](http://www.fao.org/fishery/figis) team that highlighted the **need to improve the public dissemination of GIS products** and **guarantee its data provenance**. Its implementation started with support of the [i-Marine Data e-Infrastructure Initiative for Fisheries Management and Conservation of Marine Living Resources](http://www.i-marine.eu/Pages/Home.aspx).

The GEMS initiative is directly inspired by the objective to **promote** and **implement international standards** (OGC, ISO) and follow other approaches like INSPIRE. In this sense, GEMS has benefited from the fruitful interactions within the [i-Marine geospatial working group](http://wiki.i-marine.eu/index.php/Geospatial_cluster), especially with the [French IRD Institute](http://www.ecoscopebc.ird.fr) with which [guidelines](http://wiki.i-marine.eu/index.php/OGC/ISO_Publishing_guidelines_for_Data_and_Services_Providers) were jointly prepared.

GEMS also builds its strengh by **interacting with**:
* **Fishery & Marine institutions**: [French IRD Institute](http://www.ecoscopebc.ird.fr), [VLIZ Flanders Marine Institute](http://www.vliz.be/)
* **GIS developement communities**: through its contribution (user feedback & software development) to well-established open-source projects such as [Apache SIS](http://sis.apache.org/), [GeoToolKit](http://www.geotoolkit.org/) and [geoserver-manager](https://github.com/geosolutions-it/geoserver-manager/wiki)
* **Other technology-oriented communities**: connecting the GIS ''world'' with others such as Linked Open Data, e.g. the [Grade](https://github.com/gradesystem) initiative 

Initially developed for publishing GIS metadata for the FAO FI GIS data collections (e.g. _aquatic species distributions_, _RFB competence areas_, etc), its use goes now beyond FAO as external partners use or plan to use it.

The objective is to make its development as collaborative as possible. Hence, this tool tends to be generic, to make it usable by other institutions that have established partnership with the [FAO Fishery & Aquaculture Department](http://www.fao.org/fishery). Among the institutions that might benefit of this tool and possibly contribute to its development, we can cite the [VLIZ Flanders Marine Institute](http://www.vliz.be/), where the tool is currently applied to the GIS collection of _Exclusive Economic Zones_ (EEZ).<br>


<a name="gems_overview"/>
### 2. Overview
***

GEMS is a tool that **makes easy the GIS data dissemination in a standard way**. It provides:
* a framework to proceed to a **strong association between** a GIS **data** (in a _geographic server_) and its **metadata** description (in a _metadata catalogue_), where both resources are not managed in a scattered way but unified through the notion of _layer/metadata pair_.
* a **simple command line tool** to proceed to the batch publication of GIS layer/metadata pairs. This simplicity higlights the operativeness & cost-efficiency of the GEMS initiative.
* a **single configuration file** where to specify publication settings, data/collection characteristics & metadata content template

GEMS extends its power providing a **bridge to related web information systems** with:
* the **capacity to annotate GIS resources with external resource identifiers**, such as Linked Open Data (LOD) URIs, for establishing bridges with external information systems and hence facilitate new paths for discovering geographic data.
* the **capacity to provide multiple bridges to external web-resources**, for each GIS published product, to existing information systems and applications including: geographic server (for map visualization & data download), factsheet resources, thematic FIGIS map viewers, and Linked Open Data.
* the **guaranty to comply with standards** such as OGC, ISO and the INSPIRE directive


<a name="gems_stories"/>
### 3. Success stories
***

<a name="gems_story_collections"/>
#### 3.1 GIS Data collections disseminated with GEMS

This section gives an inventory of GIS data collections managed with GEMS, with a strong association established between geographic server and metadata catalogue web-resources:

Collection | Organization | Status | Nb of Records
-----------|--------------|--------|--------------
FAO Aquatic species distributions|[FAO Fishery & Aquaculture Department](http://www.fao.org/fishery)|publicly available|**924**
RFB geographic competence areas|[FAO Fishery & Aquaculture Department](http://www.fao.org/fishery)|publicly available| **49**
Exclusive Economic Zones|[VLIZ Flanders Marine Institute](http://www.vliz.be/)|not publicly available until further notice|249
Vulnerable Marine Ecosystems|[FAO Fishery & Aquaculture Department](http://www.fao.org/fishery)|publicly available| **248**
FAO major fishing areas for statistical purpose|[FAO Fishery & Aquaculture Department](http://www.fao.org/fishery)| publicly available | **412**

<a name="gems_story_geolod"/>
#### 3.2 Introducing a methodology for enabling a Geo Linked Open Data

So far, Linked Open Data _systems_ such as the FAO **F**ishery **L**inked **O**pen **D**ata (FLOD) has been handling and disseminating domain data graphs. The geographic nature of some data (e.g. FAO areas, countries, EEZs), the need to associate specific geographic distributions to domain information (e.g. distributions of species) and the important and growing role of OGC standards in disseminating geographic information together with the need to interconnect existing information systems (with their respective roles), require to think on _how Linked Open Data systems may be interconnected with OGC-based information systems_.

Geographic information is today disseminated in the web through well-known internationally recognized standards such as OGC and ISO. This involves mainly instances of _geographic server_ and _metadata catalogue_. _GIS metadata_ are commonly used as the _product_ discovered and browsed by the user, and acts as the _data provider_ in the sense the GIS _data_ is accessed through the _metadata_ which provides all the information required to interrogate the _geographic server_.

In order to insert within this well-known and commonly used GIS product dissemination strategy, a **methodology** has been drafted **to connect Linked Open Data**, and **provide a new path to discover geographic data**.

This methodology relies on the fact a GIS _resource_ can be identified with a _Unique Resource Identifier_, and introduces a 2-step communication process between GIS information systems (through GEMS) and a Linked Open Data system:
* GEMS publish each GIS product, based on some domain information (e.g. a species), and asks to the LOD system for its identifier. This is done by interacting with web-service(s). With the LOD identifiers given, GEMS annotates its GIS products.
* FLOD asks to the GIS information systems for a list of GIS products for a particular collection (e.g. list of species distributions). Such list results in a _mapping data_ giving binding _GIS metadata_ and _LOD_ identifiers. Hence, FLOD can easily associate geographic references to existing domain graphs.

Having **LOD domain graphs associated with geographic references**, through OGC standards, applications based on Linked Open Data can **easily inherit geographic information**, **display maps**, **query data**, without any information _a priori_ on which data to query and where to find it!

Such methodology has been successfully introduced and applied in the [SmartFish Chimaera data portal](http://smartfish.d4science.org), enabling discovery and display of geographic distributions of species, based on the indexing of documents describing species information.

<a name="gems_standards"/>
### 4. Promoting & Implementing standards
***

<a name="gems_standards_today"/>
#### 4.1  Today

* **OGC standards**: GEMS intends to align with internationally recognized standards, including OGC and ISO
* **INSPIRE**: The development is also aimed to be compliant with the INSPIRE directive in term of metadata validation
* **Codelists**: No standard is currently used for handling entity codelists, also given the heterogeneity of datasources, protocols & formats.
* **Linked Open Data annotation**: The capacity to annotate GIS resources with LOD identifiers still relies on scattered collection-specific services. No standard is currently implemented in GEMS for the exploitation of LOD information, but the annotation itself is compliant with OGC standards.

<a name="gems_standards_tomorrow"/>
#### 4.2  Tomorrow

* It is expected to give to GEMS the capacity to handle **standard codelists**. It is also expected to unify this and enable a unique collection-independent GEMS _middleware_ to inherit LOD information and annotate GEMS products. In both cases, the exploitation of [Virtual-Repository](https://github.com/virtual-repository) format abstraction libraries and [Grade](https://github.com/gradesystem) outcomes could be an asset: The [Virtual-Repository](https://github.com/virtual-repository), through its plugins, provides a way to make easier the consumption of codelists, and [Grade](https://github.com/gradesystem) may provide a single and standard (SPARQL) service-based functionality to provide LOD identifiers for annotating GIS resources.

* It is expected to implement standard revisions for geographic information, e.g. ISO 19115:2014

<a name="gems_use"/>
### 5. Understanding GEMS
***

<a name="gems_concepts"/>
#### 5.1  Concepts

The key concept of the GEMS is called a **GeographicEntity**. An entity is an object for which one geographic reference can be associated. A single GIS layer/metadata _pair_ will be created targeting one more geographic entities. For example, for FAO aquatic distributions, one single GIS layer and associated metadata are created and published for each species: the entity considered here is the _species_. Until now, the tool was mainly applied for a collection of a single GeographicEntity. Enabling the publication of a GIS layer & associated metadata for a combination of entities (e.g. 1 species / 1 vessel type / 1 flag state) is under consideration (a typical example is an _intersection_ ).

The tool strongly associates the **data publication** to the **metadata publication**. For this, it relies on two different information systems, the **geographic server** for _data_, and the **metadata catalogue** for _metadata_. Both information systems must implement the OGC web-service standards: mainly WMS (Web Map Service) and WFS (Web Feature Service) for _data_, and CSW (Catalogue Service for the Web) for _metadata_. The metadata description is handled in ISO 19115/19139 metadata standard (OGC approved).

The tool has been developed in close linkage with the FAO Fishery Linked Open Data (FLOD) which tends to set-up a semantic repository (or warehouse). Hence, the [FIGIS](http://www.fao.org/fishery/figis) team has been establishing a _mapping_ between the _GeographicEntity_ concept described above, and the concept of _semantic coded entity_. GEMS also includes a process for annotating the GIS metadata documents (through ISO 19115-19139 XML metadata) and the GIS layer (through OGC WxS GetCapabilities Layer properties) with FLOD _semantic coded entities_, as one instance of external identifiers. The result of such annotation process is a _mapping_ between _semantic coded entity_ and _GIS metadata URL_ (that is a unique identifier of the GIS resource). Such mapping can then to be used by _semantic repositories_ such as FLOD, and go towards the **dissemination of geographic information through OGC metadata** and the **discovery of geographic references through a geospatial-enabled Linked Open Data**.


<a name="gems_howto"/>
#### 5.2 How to use it

##### Pre-requisites

At now, GEMS requires: 
* a GeoServer instance (>= 2.1.x)
* a GeoNetwork instance (>= 2.6.x, <= 2.10.x)
* a spatial database geographic server datastore as the layer publication is based on virtual SQL view layers (Geoserver). The layer publication intends to be extended to shapefile publication. 
* a reference code list of the entity collection. At now, the tool uses specific parsing for each codelist as reference lists are different and do not follow standards. Hence, according to the data collection, the Java library will be enriched with a specific _codelist parser_.

##### Command Line tool

GEMS includes a simple Java application that can be run as **'''command line** for managing data collections:
Such application accepts a **single input** ie a _XML configuration file_ which handles different sets of settings required to configure the GEMS publication.

**Settings**

Set of settings required to configure the GEMS publication. The settings are splitted into 3 parts: 

_Geographic Server settings_
* _Connection_: Url, user, password
* _Source info_: workspace, layer, attribute(s)
* _Target info_: workspace, datastore, layer prefix, publication type
* _Base layers_ (for metadata thumbnail): list of workspace/layer pairs

_Metadata Catalogue settings_
* _Connection_: URL, user, password

_Publication settings_
* _Actions_: publish/unpublish, force (data, metadata)
* _Codelist_: URL, parser (class name)

_Validation settings_
* _inspire_: if INSPIRE metadata validation has to be performed
* _strict_: if the publication has to be aborted in case metadata is not valid

**Metadata content (template)**

Set of textual information to be used for all metadata being generated 
* collection name & URL
* Base title, abstract, purpose, methodology, supplementary info
* Thesaurus, topic categories
* License, disclaimer
* Organization & individual contacts

See the [configuration example](https://github.com/openfigis/gems/blob/master/model/src/main/resources/config/metadataConfig.xml) for details on how to configure GEMS.

<a name="gems_logic"/>
#### 5.3 Business logic

The configuration file is read by the application, and used to configure the batch GEMS publication process.

The reference entity codelist (list of ``GeographicEntity``) specified in the configuration file is parsed. An iteration is made on this reference codelist using the codelist parser.

For each entity code:
* the source GIS data collection layer is filtered on the attribute(s) specified in the configuration file.
* geo-properties are computed using a dedicated Feature Client. Properties include: CRS (Coordinate Reference System), Feature count, Envelope (actual data & preview), time extent. These properties are used both as layer properties (in Geoserver) and as metadata elements (in Geonetwork)
* the metadata is built using the metadata content template retrieved from the configuration file, and published in the metadata catalogue. At this runtime, OGC WxS resources specified in the metadata are 'offline'
* the filtered GIS layer is published in Geoserver. It makes online the OGC resources specified in the metadata

Validation:
* In case the validation ``inspire`` property is enabled, GEMS will test the INSPIRE metadata compliance (by contacting the official INSPIRE metadata validator), and report the completeness indicator (% of compliance) and eventual INSPIRE issues.
* In case the validation ``strict`` property is enabled, an invalid INSPIRE metadata will abort the GEMS publication process for the entity considered. It is recommended to set this property to ``false``.

<a name="gems_dev"/>
### 6. Developing GEMS
***

<a name="gems_architecture"/>
#### 6.1  Software Architecture


GEMS is a Java software. Its architecture is based on Maven, containing 7 modules:

module name | description
------------|------------
gems-main|Defines the type of objects that will be used by the application. Relies mainly on the concepts of **GeographicEntity** and **GeographicMetaObject**
gems-model|Defines the GEMS configuration model (including the **settings** and **metadata template**), together with an XML simple representation of this model
gems-feature|Provides the functionalities to retrieve data and compute geoproperties including: feature count, envelope (actual & preview), time extent, crs. This module relies a feature client framework and currently provides a powerful GeoAPI-compliant WFS client enabling gzip compression to retrieve data from the web.
gems-lod|Provides the functionalities to retrieve Linked-Open-Data (LOD) information such as coded entity uris.
gems-publisher|Provides the functionalities to publish the data (in GeoServer) and metadata (in GeoNetwork)
gems-validation|Provides functionalities to validate the metadata according to INSPIRE metadata specifications (by interacting with the official online [INSPIRE metadata validator](http://inspire-geoportal.ec.europa.eu/validator2))
gems-collection|Handles the collection-specific code to prepare (currently made of a **codelist parser** and some business code to retrieve LOD information - for annotation purpose -)
gems-application|Main application (Shaded JAR) for using GEMS as command line tool 

<a name="gems_technologies"/>
#### 6.2 Third-party Technologies

GEMS is currently tailored for publishing data in GeoServer and metadata GeoNetwork

Geospatial features of Gems are based on [Apache SIS](http://sis.apache.org/) and [GeoToolKit](http://www.geotoolkit.org/) (for those features that have not been yet integrated in [Apache SIS](http://sis.apache.org/))

The GEMS WFS Feature client relies on the [Java API for RESTful Services (JAX-RS)](https://jax-rs-spec.java.net/) and [Jersey](https://jersey.java.net/), and [GeoToolKit](http://www.geotoolkit.org/) for implementing the GeoAPI 

Publication client libraries used are:
* [geoserver-manager](https://github.com/geosolutions-it/geoserver-manager/wiki) (with active participation to its development)
* [geonetwork-manager](https://github.com/geosolutions-it/geonetwork-manager/wiki)

The XML Configuration model is based on [XStream](http://xstream.codehaus.org/)

<a name="gems_perspectives"/>
#### 6.3 Known limitations / Perspectives


**Modelling**

For each new entity collection for which the metadata have to be created/published, a subclass implementing the CodelistParser interface has to be implemented. This is due to the heterogeneity of the codelist datasource, protocols and format. An additional class is often implemented together to retrieve information from FLOD. Future workshould lead to simplify these implementation requirements, by mapping completely the entity concept to a well-known semantic entity concept, modelled in a semantic ontology. Exploiting the iMarine Top Level Ontology might be considered.

**Data / Metadata publication**

The tool requires to publish the GIS layers in a spatial database datastore (successfully tested on Oracle and PostGIS datastores). Future work could support shapefile as target datastore (sucessfully tested locally, but requiring collaborating with the geoserver-manager to make the enhancements publicly available)

At now, the tool only supports data publication into GeoServer, and metadata publication in GeoNetwork, by relying on the Java libraries geoserver-manager and geonetwork manager. Future work could include other OGC-compliant softwares but that have different publication requirements. A possible use case would be to support Constellation geographic server & MDWeb metadata catalogue

<a name="gems_sourcecode"/>
#### 6.4 Source code

The GEMS source code is hosted and managed in the Openfigis github repository: [https://github.com/openfigis/gems](https://github.com/openfigis/gems).

<a name="gems_issues"/>
#### 6.5 Issue reporting

Issues can be reported at [https://github.com/openfigis/gems/issues](https://github.com/openfigis/gems/issues).

<a name="gems_fundings"/>
#### 6.6. Fundings

GEMS has been funded by:

* the UN FAO FI Department, as part of the [Fisheries Global Information System](http://www.fao.org/fishery/topic/18042/en) (FIGIS)

[![FIGIS](http://www.fao.org/figis/servlet/IRS?iid=17437)](http://www.fao.org/fishery/topic/18042/e)

* the EC FP7 [i-Marine](http://www.i-marine.eu/Pages/Home.aspx) project

[![i-Marine](http://www.i-marine.eu/img/iMarine_Logo.png)](http://www.i-marine.eu/Pages/Home.aspx)
