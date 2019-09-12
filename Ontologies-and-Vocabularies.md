GloBI makes a best effort to link terms like taxa, body parts, physiological state and life history stage to existing ontologies and/or vocabularies.

Ideally the datasets would provide machine readable term IRIs for terms used. However, many available species interaction datasets do not provide a link to ontologies and use labels only (e.g. human readable text), GloBI provides a pretty basic mapping to ontologies to help make the terms machine readable.

GloBI is using various taxonomies for taxonomic matching (see [[Taxonomy Matching]]), [Uberon](http://uberon.org) for body parts, life history stage and physiological state, [EnvO](http://environmentalontology.org) for all things habitat/environment and [Relations Ontology](http://www.ebi.ac.uk/ols/beta/ontologies/ro/). 

Please [submit an issue](../issues/new) if you have ideas on how to improve the links from terms used in existing datasets into curated ontologies/ vocabularies.

Some examples of term mapping resources:

 term types | mapping file | examples
 --- | --- | ---
 body parts | [body-part-mapping.csv](https://github.com/globalbioticinteractions/globalbioticinteractions/blob/master/eol-globi-taxon-resolver/src/main/resources/org/eol/globi/taxon/body-part-mapping.csv) | http://tinyurl.com/globiBodyParts 
 life history stage | [life-stage-mapping.csv](https://github.com/globalbioticinteractions/globalbioticinteractions/blob/master/eol-globi-taxon-resolver/src/main/resources/org/eol/globi/taxon/life-stage-mapping.csv) | http://tinyurl.com/globiLifeStage
 taxa | [taxon-name-mapping.csv](https://github.com/globalbioticinteractions/globalbioticinteractions/blob/master/eol-globi-data-tool/src/main/resources/org/eol/globi/service/taxon-name-mapping.csv) | see [[Taxonomy Matching]]
 interaction types | [InteractType.java](https://github.com/globalbioticinteractions/globalbioticinteractions/blob/master/eol-globi-lib/src/main/java/org/eol/globi/domain/InteractType.java) | 
 basis of record | :warning: needs an ontology