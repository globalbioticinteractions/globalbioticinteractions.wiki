This wiki gives information on a REST service interface to [EOL's GloBI data](http://github.com/jhpoelen/eol-globi-data/wiki).

# Examples

Find all distinct predators of rat _(Rattus rattus)_: http://46.4.36.142:8080/prey/Rattus%20rattus/listPredators

Find all distinct prey of humans _(Homo sapiens)_: http://46.4.36.142:8080/predator/Homo%20sapiens/listPrey

Find available taxa with known interactions starting with Ario: http://46.4.36.142:8080/findTaxon/Ario

Find taxa that closely or loosely match _(Homo SALIents)_: http://46.4.36.142:8080/findCloseMatchesForTaxon/Homo%20SALIents

Find all predator observations that ate blue crab _(Callinectes sapidus)_: http://46.4.36.142:8080/prey/Callinectes%20sapidus/listPredatorObservations

Find prey for observations of predator hardhead catfish _(Ariopsis felis)_: http://46.4.36.142:8080/predator/Ariopsis%20felis/listPreyObservations

Find an url that points to an overview page of brown shrimp _(Farfantepenaeus aztecus)_: 
http://46.4.36.142:8080//findExternalUrlForTaxon/Farfantepenaeus%20aztecus