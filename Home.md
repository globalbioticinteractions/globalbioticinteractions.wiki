Welcome to the trophic-graph wiki!
==================================

[![Build Status](https://travis-ci.org/jhpoelen/eol-globi-data.png?branch=master)](https://travis-ci.org/jhpoelen/eol-globi-data)

This mission of this project is to find efficient ways to normalize and integrate species interaction data to enable researchers and enthusiasts to answer questions like: which species does an Angel Shark ('''Squatina squatina''') eat in the Gulf of Mexico? 

This project contains code to normalize and integrate existing species interaction datasets and export the resulting integrated interaction dataset.  One example of such an exported dataset can be found a related project http://github.com/jhpoelen/eol-globi-service/wiki . This projects contains a graph database (http://neo4j.com) preloaded with the species integration dataset. 

`mvn clean install` runs the tests and builds a standalone jar called eol-globi-data-...-all.jar

`java -jar trophic-graph-...-all.jar` imports, normalizes, integrates and exports the biotic interaction datasets. Exported formats of the normalized and integrated datasets include a neo4j graph database, and various flat (e.g. .csv) files.  At time of writing, Feb 2013, it takes about 10-20 minutes to complete the import/normalize/export cycle on a run of the mill laptop.




