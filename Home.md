Welcome to the Global Biotic Interactions (GloBI) wiki!
==================================

[![Build Status](https://travis-ci.org/globalbioticinteractions/globalbioticinteractions.png?branch=master)](https://travis-ci.org/globalbioticinteractions/globalbioticinteractions)

### Mission
The mission of this project is to find efficient ways to normalize and integrate species-interaction data. By making this data readily available, GloBI will enable researchers and enthusiasts to answer questions about localized, one-to-one species interactions and big-picture changes in species interactions over time. For example, GloBI can answer which species an Angel Shark _(Squatina_ _squatina)_ eats in the Gulf of Mexico, or return the results of a query for the number of Angel Sharks feeding in the Gulf of Mexico between 2005 and 2010.

### FAQ
#### How do I . . . 

##### ... get to the interaction data?
There's many ways to access the GloBI interaction data.  Please see [[Home#accessing-species-interaction-data]] for your options.

##### ... correct taxonomic names (e.g. Homo saliens --> Homo sapiens) without changing the original data file? 
See [[Taxonomy-Matching#submitting-name-corrections]].

##### ... contribute a new dataset?
See [[How to Contribute Data to Global Biotic Interactions?]] for a list of options on how to contribute data.

##### ... suggest a correction to an existing dataset? 
Submit [an issue](http://github.com/globalbioticinteractions/globalbioticinteractions/wiki) and describe what it is you think should be changed (see [this issue](https://github.com/globalbioticinteractions/globalbioticinteractions/issues/60) for an example).

### Support and Community
This project is funded by EOL's [Rubenstein Fellowship Program 2013](http://eol.org/info/485) and would not be possible without the hard work and dedication of academic, government, and citizen scientists around the world that have gathered species interaction data and shared their datasets. For more news about our efforts, please visit [our blog](http://blog.globalbioticinteractions.org).

### Introduction
GloBI contains code to normalize and integrate existing species-interaction datasets and export the resulting integrated interaction dataset. 

### Taxonomy Matching
As part of the species-interaction normalization process, GloBI provides mechanisms for robust taxonomy matching. Please see [[Taxonomy Matching]] for more information.

### Ontologies and Vocabularies
GloBI attempts to re-use existing [[Ontologies and Vocabularies]] to link terms used in data sources to promote the machine readability of the data and integration with other linked datasets. 

### Dataset Management
Most original dataset are managed in this github repository.  For a step-by-step plan to update/ edit datasets, please visit [[Dataset Management]].

### Accessing Species Interaction Data
To access normalized species interaction data you can download data in bulk, use software libraries ([R](https://github.com/ropensci/rglobi) and [javascript](http://npmjs.org/package/globi-data)) or access the [[API]] directly. The table below gives an overview of ways to access the data.

 Name | Description | Link
 --- | --- | ---
 [data archives](https://globalbioticinteractions.org/data) | GloBI's [data page](https://globalbioticinteractions.org/data) links to data archives formats like [Darwin Core](https://en.wikipedia.org/wiki/Darwin_Core_Archive), tsv, csv, rdf/nquads and neo4j graphdb | [https://globalbioticinteractions.org/data](https://globalbioticinteractions.org/data)
 Web API | species interaction API to help integrate interaction data into your (web) app | see [[api]] wiki for some example
 javascript libraries | for embedding interaction data (and widgets) into your web app | [globi.js](https://www.npmjs.org/package/globi) for widgets and [globi-data.js](https://www.npmjs.org/package/globi-data) for data api
 R library | for accessing GloBI data in [R](http://r-project.org) | [rglobi](http://cran.r-project.org/web/packages/rglobi/) [(github)](https://github.com/ropensci/rglobi)
 [sparql](https://en.wikipedia.org/wiki/SPARQL) endpoint | exposing interaction data using [apache jena's fuseki](https://jena.apache.org/), an rdf store | [sparql console](http://lod.globalbioticinteractions.org), [example query that should return first ten triples in json format](http://lod.globalbioticinteractions.org/globi/sparql?query=SELECT+*+WHERE+{%3FX+%3FP+%3FY}+LIMIT+10&output=json&stylesheet=%2Fxml-to-html.xsl&force-accept=text%2Fplain)
 [neo4j rest api](http://docs.neo4j.org/chunked/snapshot/rest-api.html) | execute [Cypher](http://www.neo4j.org/learn/cypher) queries or use other [neo4j rest api](http://docs.neo4j.org/chunked/snapshot/rest-api.html) operations |  [Neo4j Data Browser](http://tinyurl.com/whatthingsdohumanseat), more [[examples|Cypher]]
 
### Generating Normalized Datasets
`mvn clean install` runs tests, builds the eol-globi-data tool, normalizes the imported datasets, and exports the normalized data to various data archives such as a neo4j graphdb, darwin core archive and rdf/turtle archive. This process might take awhile, depending on your network and computer configuration. 

As part of this Maven build, the eol-globi-data tool is executed in module ```eol-globi-datasets``` and imports, normalizes, integrates, and exports the biotic interaction datasets. 

### Running services

To explore the resulting normalized datasets, various methods are used. At time of writing (2018), this includes a REST-y api, a triple store and a neo4j graph database. To get some ideas on how to run these services, please have a look at https://github.com/jhpoelen/globi-server-scripts or [open an issue](https://github.com/globalbioticinteractions/globalbioticinteractions/issues/new) in case you get stuck.

The datasets below are (re-)created daily.  A list of interaction dataset contributors can be found [here](http://globalbioticinteractions.org/references.html).

### Normalization Process
[![Data Flow](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=Y3JlYXRpbmcgZ2xvYmkgZGF0YXNldHMKCmNtZGxpbmUvY3Jvbi0-Z2l0aHViLmNvbTogY2xvbmUgZW9sLQAvBS1kYXRhACAPbWF2ZW46IG12biBjbGVhbiBkZXBsb3kKABMFABYJcnVuIGFsbCBhdXRvbWF0ZWQgdGVzdHMAFw8AgR0FAGAQLXRvb2wuamFyAEsIczMgUmVwb3NpdG9yeTogdXBsb2FkAIEWD3Rvb2wARxZub3JtYWxpemVkAIF6CCB1c2luZwCCCwUAKwwAURYALRJzIAo&s=modern-blue)](http://www.websequencediagrams.com/?lz=Y3JlYXRpbmcgZ2xvYmkgZGF0YXNldHMKCmNtZGxpbmUvY3Jvbi0-Z2l0aHViLmNvbTogY2xvbmUgZW9sLQAvBS1kYXRhACAPbWF2ZW46IG12biBjbGVhbiBkZXBsb3kKABMFABYJcnVuIGFsbCBhdXRvbWF0ZWQgdGVzdHMAFw8AgR0FAGAQLXRvb2wuamFyAEsIczMgUmVwb3NpdG9yeTogdXBsb2FkAIEWD3Rvb2wARxZub3JtYWxpemVkAIF6CCB1c2luZwCCCwUAKwwAURYALRJzIAo&s=modern-blue)
