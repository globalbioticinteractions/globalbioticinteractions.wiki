Welcome to the trophic-graph wiki!
==================================

[![Build Status](https://travis-ci.org/jhpoelen/eol-globi-data.png?branch=master)](https://travis-ci.org/jhpoelen/eol-globi-data)

#Mission
The mission of this project is to find efficient ways to normalize and integrate species-interaction data. By making this data readily available, GloBI will enable researchers and enthusiasts to answer questions about localized, one-to-one species interactions and big-picture changes in species interactions over time. For example, GloBI can answer which species an Angel Shark ( _Squatina_ _squatina_) eats in the Gulf of Mexico, or return the results of a query for the number of Angel Sharks feeding in the Gulf of Mexico between 2005 and 2010.

#Support and Community
This project is funded by EOL's [Rubenstein Fellowship Program 2013](http://eol.org/info/485) and would not be possible without the hard work and dedication of academic, government, and citizen scientists around the world that have gathered species interaction data and shared their datasets. For more news about our efforts please visit [our blog](http://globalbioticinteractions.wordpress.com).

#Introduction
This project contains code to normalize and integrate existing species interaction datasets and export the resulting integrated interaction dataset.  One example of such an exported dataset can be found a related project http://github.com/jhpoelen/eol-globi-service/wiki . This projects contains a graph database (http://neo4j.com) preloaded with the species integration dataset. 

#Taxonomy Matching
As part of the species interaction normalization process, we provide a mechanisms for (robust) taxonomy matching. Please see [[Taxonomy Matching]] for more information.

#Generate Normalized Datasets
`mvn clean install` runs the tests, builds the eol-globi-data-tool, and uses this to normalize all the datasets and export this to neo4j graph db and an archive of csv exports files.  This might take awhile, depending on your network and computer configuration.  At time of writing, Feb 2013, it takes about 10-20 minutes to complete the import/normalize/export cycle on a run of the mill laptop with a crappy consumer grade network connection.

As part of this maven build, the eol globi data tool is executed in module ```eol-globi-datasets``` and imports, normalizes, integrates and exports the biotic interaction datasets. Exported formats of the normalized and integrated datasets include a neo4j graph database, and various flat (e.g. .csv) files.  

#Normalized Datasets
 name | description | link
 --- | --- | ---
 normalized dataset neo4j | dump of http://neo4j.org with normalized datasets |  [neo4j graph db tar ball](https://s3.amazonaws.com/globi/snapshot/target/eol-globi-datasets-1.0-SNAPSHOT-neo4j-graph-db.tar.gz)
 normalized datasets csv | dump of various experimental csv format of interaction datasets | [csv datasets tar ball](https://s3.amazonaws.com/globi/snapshot/target/eol-globi-datasets-1.0-SNAPSHOT-csv-all.tar.gz)


# Normalization Process
[![Data Flow](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=Y3JlYXRpbmcgZ2xvYmkgZGF0YXNldHMKCmNtZGxpbmUvY3Jvbi0-Z2l0aHViLmNvbTogY2xvbmUgZW9sLQAvBS1kYXRhACAPbWF2ZW46IG12biBjbGVhbiBkZXBsb3kKABMFABYJcnVuIGFsbCBhdXRvbWF0ZWQgdGVzdHMAFw8AgR0FAGAQLXRvb2wuamFyAEsIczMgUmVwb3NpdG9yeTogdXBsb2FkAIEWD3Rvb2wARxZub3JtYWxpemVkAIF6CCB1c2luZwCCCwUAKwwAURYALRJzIAo&s=modern-blue)](http://www.websequencediagrams.com/?lz=Y3JlYXRpbmcgZ2xvYmkgZGF0YXNldHMKCmNtZGxpbmUvY3Jvbi0-Z2l0aHViLmNvbTogY2xvbmUgZW9sLQAvBS1kYXRhACAPbWF2ZW46IG12biBjbGVhbiBkZXBsb3kKABMFABYJcnVuIGFsbCBhdXRvbWF0ZWQgdGVzdHMAFw8AgR0FAGAQLXRvb2wuamFyAEsIczMgUmVwb3NpdG9yeTogdXBsb2FkAIEWD3Rvb2wARxZub3JtYWxpemVkAIF6CCB1c2luZwCCCwUAKwwAURYALRJzIAo&s=modern-blue)

