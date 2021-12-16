## Description

Web services deal with interfaces in place for sharing, discovering, transforming, viewing and downloading spatial data and/or benefitting from spatial data and associated e-commerce services. 

![](https://github.com/LisLacKUL/mesimages/blob/main/Services01.png)

 Main categories of services :
* **Discovery services (CSW, Catalogue)**: Allow users to search and find data sets and services based on metadata information;  

![](https://github.com/LisLacKUL/mesimages/blob/main/CSW.png)

* **View services (WMS)**: Allow to view (i.e. display, navigate, zoom in/out, pan, or overlay ) data sets and display associated metadata;

![](https://github.com/LisLacKUL/mesimages/blob/main/WebMapServices.png)

* **Download services (features WFS, coverages WCS)**: Allow the creation of an accessible copy of the  spatial data sets (or parts of it);

![](https://github.com/LisLacKUL/mesimages/blob/main/CSW.png)

* **Transformation services (WPS, processing)**: Allow spatial data sets to be transformed (e.g.: for interoperability). 



## Learning outcomes
* Identify and describe the concepts and main characteristics of web service
* Identify the web services needed for a particular use case
* Perform the connection to existing web services to use the resources exposed by the service
* Select the web services best fit to expose your own resources
* Understand how different web services complement each other
* Identify and describe the performance and capacity guidelines  and some test tools/suites

## Teaching material

* **Articles** : 
1. Clabby, J. (2003). Web services explained: Solutions and applications for the real world. Prentice Hall ProfessionalKralidis, 
2. A. T. (2007). Geospatial web services: The evolution of geospatial data infrastructure. In The Geospatial Web (pp. 223-228). Springer, London.
3. Van den Brink, L., Barnaghi, P., Tandy, J., Atemezing, G., Atkinson, R., Cochrane, B., ... & Janowicz, K. (2019). Best practices for publishing, retrieving, and using spatial data on the web. Semantic Web, 10(1), 95-114.

* **Presentation on the basics of services network**: this presentation consists of a series of slides on 1) what services network is (definitions and description of each type of services), 2) Service-oriented architecture (incl. standards) 3) Software to set up network services and 4) services quality (capacity guidelines and tools). 

* **Documentations**: As an example the EU Inspire Directive (EUR-Lex - 32007L0002 - EN - EUR-Lex (europa.eu) and Network Services guidelines published by the European Commission ( https://inspire.ec.europa.eu/document-tags/network-services)  

* **Illustrations** on different types of services and software. An example of these are the different portals implemented by European countries as a consequence of the INSPIRE directive (Example from Romania): http://geoportal.ancpi.ro/geoportal/ ). Another example are different software associated with services types (e.g. for discovery services GDI-DE Testsuite: http://testsuite.gdi-de.org) 



## Teaching activities

### Learning unit 1 - What are web services?
* **Activity 1.1 - Use case - Services in Action** : The students are asked to access, on a given portal, the page containing the data set (i.e. "owner", "maps visualisation", "metadata") of a given map and then to download this same data set. The students are then asked to answer the following questions: who has the data? Is the data duplicated for each geo-portal? Who maintains the data and how is this data updated on all 3 geo-portals ? See: https://eo4geocourses.github.io/KULeuven_Technical-Introduction-to-SDI/index_06_Lecture_Web_services.html#/4

* **Activity 1.2 - Lecture - Types of web services** : In this teaching activity, the teacher will introduce and explain the different categories of web services: view services (WMS), download services (features WFS, coverages WCS), transformation services (WPS, processing), discovery services (CSW, Catalogue). For each category, a short description and explanation will be given.  Examples will be provided. See: https://eo4geocourses.github.io/KULeuven_Technical-Introduction-to-SDI/index_01_Lecture_General_Introduction_SDI.html#/40

* **Activity 1.3 - Case study Project - Types of web services** : In groups, students are asked to formulate a problem statement that can be addressed by geospatial web services

### Learning unit 2 - View services
* **Activity 2.1 - View services-Case Study**: Students evaluate different WMS/WFS setups and discuss how they use the introduced standards.

* **Activity 2.2 - View services - Hands-on exercise**: Students try to publish standardized map services, e.g. WMS, using open-source software like GeoServer. Then Students develop a web map client that communicates with a Web map server using WMS. 

### Learning unit 3 - Download services
* **Activity 3.1 - Download services-Discovery activities**: Students are asked to download data from WFS in national SDI and analyse references to standards

* **Activity 3.2 - Download services- Group discussion**: Group discussion on the use of standards in downloaded data

### Learning unit 4 - Catalogue services
* **Activity 4.1 - Download services -Discovery activities**: Students are asked to download metadata from a catalogue (e.g. http://earthexplorer.usgs.gov/) and inspect the data quality information
