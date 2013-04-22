This wiki gives information on a REST service interface to [EOL's GloBI data](http://github.com/jhpoelen/eol-globi-data/wiki).

# Examples

## Interactions
Find all available interaction at a specific latitude 18.24829 and longitude -66.49989:
http://trophicgraph.com:8080/interaction?lat=18.24829&lng=-66.49989

Find all distinct predators of rat _(Rattus rattus)_: http://46.4.36.142:8080/taxon/Rattus%20rattus/preyedUponBy

Find all distinct prey of human _(Homo sapiens)_ at exactly at latitude 39.76 and longitude -98.5: http://trophicgraph.com:8080/taxon/Homo%20sapiens/preysOn?lat=39.76&lng=-98.5

Find all distinct prey of humans _(Homo sapiens)_: http://46.4.36.142:8080/taxon/Homo%20sapiens/preysOn

Find available taxa with known interactions starting with Ario: http://46.4.36.142:8080/findTaxon/Ario

Find taxa that closely or loosely match _(Homo SALIents)_: http://46.4.36.142:8080/findCloseMatchesForTaxon/Homo%20SALIents

Find all predator observations that ate blue crab _(Callinectes sapidus)_: http://46.4.36.142:8080/taxon/Callinectes%20sapidus/preyedUponBy?includeObservations=true

Find prey for observations of predator hardhead catfish _(Ariopsis felis)_: http://46.4.36.142:8080/taxon/Ariopsis%20felis/preysOn?includeObservations=true

## Taxon Information like images or overview pages
Find urls that point to images on eol for taxon with external id **EOL:276287**: 
http://trophicgraph.com:8080/images/EOL:276287

Find an url that points to an overview page of brown shrimp _(Farfantepenaeus aztecus)_: 
http://46.4.36.142:8080/findExternalUrlForTaxon/Farfantepenaeus%20aztecus

Find an url that points to an overview page of taxon with external id **EOL:344212**: 
http://46.4.36.142:8080/findExternalUrlForTaxon/Farfantepenaeus%20aztecus