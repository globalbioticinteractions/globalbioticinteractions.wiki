At time of writing (2024-05-23), GloBI uses neo4j to help index species interaction data to enable the interactive search through the html search pages (https://globalbioticinteractions.org) and GloBI's Web API. 

This page provides some Cypher query examples specific to the way that GloBI populates their neo4j graph/schema. In order to run these examples, you'd have to download a publicly available neo4j data archive at (https://globalbioticinteractions.org/data) and load it into a support neo4j version (3.5.x - yes, ancient!). 
If you have any suggestions on running Cypher queries or have ideas on how to write better queries, or improve the GloBI graph/schema design? Please open [an issue](https://github.com/globalbioticinteractions/globalbioticinteractions/issues/new) and share your thoughts. 

## Cypher / REST query examples

### Find mammals eaten by _Homo sapiens_ in coastal areas.
Copy / paste cypher query below in your Cypher Data Explorer. 

```
CYPHER 1.9 START predatorTaxon = node:taxons(name='Homo sapiens'), preyTaxon = node:taxonPaths('path:Mammalia'),envo = node:environments('*:*') MATCH predatorTaxon<-[:CLASSIFIED_AS]-predator-[:ATE]->prey-[:CLASSIFIED_AS]->preyTaxon<-[:CLASSIFIED_AS]-pred2-[:ATE]->prey2-[:CLASSIFIED_AS]->preyOfPreyTaxon, predator-[:COLLECTED_AT]->location-[:HAS_ENVIRONMENT]->envo
WHERE envo.name = 'coast' RETURN envo.externalId, envo.name, preyTaxon.commonNames?, preyTaxon.path?, predatorTaxon.name as predatorName, preyTaxon.name as preyName, count(distinct preyOfPreyTaxon.name) as preyOfPreyCount
```

### List first 10 prey taxa for predator _Syacium papillosum_

Look up first 10 distinct prey taxons for predator specimens that were classified as _Syacium papillosum_ and matched against external taxonomy.

**Execute query using cURL**

```bash
curl\
 -X POST\
 -H Accept:application/json\
 -H Content-Type:application/json\
 -d '{"query": "CYPHER 1.9 START taxon = node:taxons(name=\"Syacium papillosum\") MATCH taxon<-[x:CLASSIFIED_AS]-predatorSpecimen-[:ATE]->preySpecimen-[:CLASSIFIED_AS]->preyTaxon where has(preyTaxon.externalId) and has(taxon.externalId) RETURN distinct preyTaxon.externalId as preyTaxonId, taxon.externalId as predatorTaxonId LIMIT 10"}'\
 -v https://[your neo4j instance]/db/data/cypher
```

**Example JSON response**

```json
{
  "data": [
    [
      "NCBITaxon:292503",
      "NCBITaxon:195649"
    ],
    [
      "NCBITaxon:6805",
      "NCBITaxon:195649"
    ],
    [
      "NCBITaxon:150701",
      "NCBITaxon:195649"
    ],
    [
      "urn:lsid:marinespecies.org:taxname:101467",
      "NCBITaxon:195649"
    ],
    [
      "NCBITaxon:111522",
      "NCBITaxon:195649"
    ],
    [
      "NCBITaxon:338195",
      "NCBITaxon:195649"
    ],
    [
      "urn:lsid:marinespecies.org:taxname:158021",
      "NCBITaxon:195649"
    ],
    [
      "urn:lsid:marinespecies.org:taxname:118287",
      "NCBITaxon:195649"
    ],
    [
      "urn:lsid:marinespecies.org:taxname:158368",
      "NCBITaxon:195649"
    ],
    [
      "NCBITaxon:6810",
      "NCBITaxon:195649"
    ]
  ],
  "columns": [
    "preyTaxonId",
    "predatorTaxonId"
  ]
}
```
### List instigator taxon, interaction type, and target taxon for _Adalia bipunctata_

**Example Cypher query**

```cypher
CYPHER 1.9 START study = node:studies('*:*') MATCH study-[:COLLECTED]->source-[:CLASSIFIED_AS]->sourceTaxon, source-[rel:ATE|PREYS_UPON|PARASITE_OF|HAS_HOST|INTERACTS_WITH]->target-[:CLASSIFIED_AS]->targetTaxon WHERE sourceTaxon.name = "Adalia bipunctata" RETURN  id(source) as sourceOccurrenceId, sourceTaxon.externalId, sourceTaxon.name, id(rel) as occurrenceInteractionId, type(rel) as occurrenceInteractionType, id(target) as targetOccurrenceId, targetTaxon.externalId, targetTaxon.name
```

**Example result**

```
    ==> | sourceOccurrenceId | sourceTaxon.externalId | sourceTaxon.name    | occurrenceInteractionId | occurrenceInteractionType | targetOccurrenceId | targetTaxon.externalId                | targetTaxon.name               |
    ==> +-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
    ==> | 881982             | "EOL:1174823"          | "Adalia bipunctata" | 220187                  | "PARASITE_OF"             | 881983             | "urn:lsid:bioinfo.org.uk:taxa:157663" | "Podapolipus"                  |
    ==> | 881980             | "EOL:1174823"          | "Adalia bipunctata" | 220182                  | "PARASITE_OF"             | 881981             | "urn:lsid:bioinfo.org.uk:taxa:157663" | "Podapolipus"                  |
    ==> | 881973             | "EOL:1174823"          | "Adalia bipunctata" | 220167                  | "INTERACTS_WITH"          | 881974             | "urn:lsid:bioinfo.org.uk:taxa:157662" | "Tetrastichus coccinellae"     |
    ==> | 881910             | "EOL:1174823"          | "Adalia bipunctata" | 220022                  | "INTERACTS_WITH"          | 881911             | "urn:lsid:bioinfo.org.uk:taxa:91775"  | "Phalacrotophora fasciata"     |
    ==> | 881892             | "EOL:1174823"          | "Adalia bipunctata" | 219977                  | "INTERACTS_WITH"          | 881893             | "urn:lsid:bioinfo.org.uk:taxa:102934" | "Phalacrotophora berolinensis" |
    ==> | 881877             | "EOL:1174823"          | "Adalia bipunctata" | 219942                  | "INTERACTS_WITH"          | 881879             | "urn:lsid:bioinfo.org.uk:taxa:102934" | "Phalacrotophora berolinensis" |
    ==> | 881859             | "EOL:1174823"          | "Adalia bipunctata" | 219902                  | "INTERACTS_WITH"          | 881860             | "urn:lsid:bioinfo.org.uk:taxa:91775"  | "Phalacrotophora fasciata"     |
    ==> +-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

### Even more examples 

**Total number of specimens collected across all studies**

```bash
curl\
 -X POST\
 -H Accept:application/json\
 -H Content-Type:application/json\
 -d '{"query": "CYPHER 1.9 START study = node:studies(\"*:*\") MATCH study-[:COLLECTED]->specimen RETURN count(specimen)"}'\
 -v https://[your neo4j instance]/db/data/cypher
```

**Total number of classifications made across all studies**

```bash
curl\
 -X POST\
 -H Accept:application/json\
 -H Content-Type:application/json\
 -d '{"query": "CYPHER 1.9 START study = node:studies(\"*:*\") MATCH study-[:COLLECTED]->specimen-[predatorClassifications:CLASSIFIED_AS]->taxon RETURN count(predatorClassifications)"}'\
 -v https://[your neo4j instance]/db/data/cypher
```

**Total number of predator specimens that were classified as taxon matched against external taxonomy**

```
curl\
 -X POST\
 -H Accept:application/json\
 -H Content-Type:application/json\
 -d '{"query": "CYPHER 1.9 START study = node:studies(\"*:*\") MATCH study-[:COLLECTED]->specimen-[:CLASSIFIED_AS]->taxon WHERE has(taxon.externalId) RETURN count(specimen)"}'\
 -v https://[your neo4j instance]/db/data/cypher
```

**List of predator taxon names that did not match against an external taxonomy (with source-study reference)**

```bash
curl\
 -X POST\
 -H Accept:application/json\
 -H Content-Type:application/json\
 -d '{"query": "CYPHER 1.9 START study = node:studies(\"*:*\") MATCH study-[:COLLECTED]->specimen-[:CLASSIFIED_AS]->taxon WHERE taxon.externalId = \"no:match\" RETURN distinct taxon.name, study.title"}'\
 -v https://[your neo4j instance]/db/data/cypher
```

**List of distinct predator names from a specific list of studies**

```cypher
CYPHER 1.9 START study = node:studies('*:*')
MATCH study-[:COLLECTED]->predator-[:CLASSIFIED_AS]->predatorTaxon
WHERE study.title in ['BAREMORE_ANGEL_SHARK','BARNES','simons/mississippiAlabamaFishDiet.csv.gz','akinMadIsland','Blewett2000CharlotteHarborFL','wrast/lavacaBayTrophicData.csv.gz']
RETURN distinct(predatorTaxon.name)
```

Produces a result such as:
```
"Caranx hippos"
"Syacium gunteri"
"Gadus morhua"
"Zalieutes mcgintyi"
"Clupea harengus"
...
```
