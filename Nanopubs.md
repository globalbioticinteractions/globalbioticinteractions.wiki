This page provides examples on how to represent species interactions as trusty [nanopublications](http://nanopub.org) (see [Kuhn et al. 2016](https://doi.org/10.7717/peerj-cs.78)). 

Your feedback and improvement suggestions are welcome via the [Elton issue tracker](https://github.com/globalbioticinteractions/elton/issues).

You can generate nanopubs describing species interactions using [Elton](https://github.com/globalbioticinteractions/elton), a GloBI command-line tool. 

For instance, to generate nanopubs related to [Soleto-Casas RC and Simões N (2020). Parasitic and commensal invertebrates of echinoderms from American Tropical And Subtropical Atlantic manually extracted from literature. http://doi.org/10.5281/zenodo.3742346](https://doi.org/10.5281/zenodo.3742346), you can run:

```shell
# get a copy of Sotelo-Casas et al. 2020
$ elton update BDMYRepository/Echino-Interactions 
updating [BDMYRepository/Echino-Interactions]... done.

# generate nanopubs, one nanopub per line.
$ elton nanopubs BDMYRepository/Echino-Interactions > nanopubs.trig 
listing nanopubs [BDMYRepository/Echino-Interactions]... done.

# print first two nanopubs
$ cat nanopubs.trig | head -n2 
@prefix this: <http://purl.org/np/RAJyH_9jeVCjeq17aMLfYqQD8gzgduoxf-0IxFcFSWcAY> . @prefix sub: <http://purl.org/np/RAJyH_9jeVCjeq17aMLfYqQD8gzgduoxf-0IxFcFSWcAY#> . @prefix np: <http://www.nanopub.org/nschema#> . @prefix dcterms: <http://purl.org/dc/terms/> . @prefix prov: <http://www.w3.org/ns/prov#> . @prefix pav: <http://swan.mindinformatics.org/ontologies/1.2/pav/> . @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> . @prefix obo: <http://purl.obolibrary.org/obo/> . @prefix geo: <http://www.w3.org/2003/01/geo/wgs84_pos#> .  sub:Head { 	this: np:hasAssertion sub:Assertion ; 		np:hasProvenance sub:Provenance ; 		np:hasPublicationInfo sub:Pubinfo ; 		a np:Nanopublication . }  sub:Assertion { 	sub:Interaction obo:BFO_0000066 <http://www.geonames.org/3572807> ; 		obo:RO_0000057 sub:Organism_1 , sub:Organism_2 ; 		a obo:GO_0044419 ; 		geo:latitude 25.70444 ; 		geo:longitude -79.28889 . 	 	sub:Organism_1 obo:RO_0002634 sub:Organism_2 ; 		a <http://www.marinespecies.org/aphia.php?p=taxdetails&id=158995> ; 		rdfs:label "Carapus bermudensis" . 	 	sub:Organism_2 a <http://www.marinespecies.org/aphia.php?p=taxdetails&id=241768> ; 		rdfs:label "Actinopyga agassizii" . }  sub:Provenance { 	sub:Assertion prov:wasDerivedFrom <https://doi.org/10.1007/BF00391522> . 	 	<https://doi.org/10.1007/BF00391522> dcterms:bibliographicCitation "Van Meter VB, Ache BW (1974). Host location by the pearlfish Carapus bermudensis. Marine Biology, 26(4): 379&#8211;383. " . }  sub:Pubinfo { 	this: dcterms:license <https://creativecommons.org/licenses/by/4.0/> ; 		pav:createdBy <https://doi.org/10.5281/zenodo.998263> ; 		prov:wasDerivedFrom <https://doi.org/10.5281/zenodo.3742346> . 	 	<https://doi.org/10.5281/zenodo.3742346> dcterms:bibliographicCitation "Soleto-Casas RC and Sim&#245;es N (2020). Parasitic and commensal invertebrates of echinoderms from American Tropical And Subtropical Atlantic manually extracted from literature." . } 
@prefix this: <http://purl.org/np/RAfetARHm6JVTEYpaHkyZmfTHQTXyJTcdVlzg5F58s6IA> . @prefix sub: <http://purl.org/np/RAfetARHm6JVTEYpaHkyZmfTHQTXyJTcdVlzg5F58s6IA#> . @prefix np: <http://www.nanopub.org/nschema#> . @prefix dcterms: <http://purl.org/dc/terms/> . @prefix prov: <http://www.w3.org/ns/prov#> . @prefix pav: <http://swan.mindinformatics.org/ontologies/1.2/pav/> . @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> . @prefix obo: <http://purl.obolibrary.org/obo/> . @prefix geo: <http://www.w3.org/2003/01/geo/wgs84_pos#> .  sub:Head { 	this: np:hasAssertion sub:Assertion ; 		np:hasProvenance sub:Provenance ; 		np:hasPublicationInfo sub:Pubinfo ; 		a np:Nanopublication . }  sub:Assertion { 	sub:Interaction obo:BFO_0000066 <http://www.geonames.org/11257569> ; 		obo:RO_0000057 sub:Organism_1 , sub:Organism_2 ; 		a obo:GO_0044419 ; 		geo:latitude 25.15121 ; 		geo:longitude -81.05506 . 	 	sub:Organism_1 obo:RO_0002634 sub:Organism_2 ; 		a <http://www.marinespecies.org/aphia.php?p=taxdetails&id=158995> ; 		rdfs:label "Carapus bermudensis" . 	 	sub:Organism_2 a <http://www.marinespecies.org/aphia.php?p=taxdetails&id=241768> ; 		rdfs:label "Actinopyga agassizii" . }  sub:Provenance { 	sub:Assertion prov:wasDerivedFrom <https://doi.org/10.1007/BF00391522> . 	 	<https://doi.org/10.1007/BF00391522> dcterms:bibliographicCitation "Van Meter VB, Ache BW (1974). Host location by the pearlfish Carapus bermudensis. Marine Biology, 26(4): 379&#8211;383. " . }  sub:Pubinfo { 	this: dcterms:license <https://creativecommons.org/licenses/by/4.0/> ; 		pav:createdBy <https://doi.org/10.5281/zenodo.998263> ; 		prov:wasDerivedFrom <https://doi.org/10.5281/zenodo.3742346> . 	 	<https://doi.org/10.5281/zenodo.3742346> dcterms:bibliographicCitation "Soleto-Casas RC and Sim&#245;es N (2020). Parasitic and commensal invertebrates of echinoderms from American Tropical And Subtropical Atlantic manually extracted from literature." . } 
```


Adapted from http://nanopub.org/wordpress/?page_id=57 , the additional example below attempts to describe the species interaction reported by [Chris Rohrer](https://www.inaturalist.org/people/76726) at [iNaturalist observation 4493862](https://www.inaturalist.org/observations/4493862). Also available through [GloBI](http://globalbioticinteractions.org/?accordingTo=https://www.inaturalist.org/observations/4493862). 

From [seaOtterEatingMussel.trig](https://github.com/globalbioticinteractions/globalbioticinteractions/wiki/seaOtterEatingMussel.trig):
```rdf/trig
@prefix nanopub: <http://www.nanopub.org/nschema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix opm: <http://purl.org/net/opmv/ns#> .
@prefix pav: <http://swan.mindinformatics.org/ontologies/1.2/pav/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix NCBITaxon: <http://purl.obolibrary.org/obo/NCBITaxon_> .
@prefix : <http://np.globalbioticinteractions.org/> .

:NanoPub_1_Head {
  : a nanopub:Nanopublication ;
    nanopub:hasAssertion :NanoPub_1_Assertion ;
    nanopub:hasProvenance :NanoPub_1_Provenance ;
    nanopub:hasPublicationInfo :NanoPub_1_Pubinfo .
}
 
:NanoPub_1_Assertion {
  :Interaction_1 a obo:GO_0044419 ;
    obo:RO_0000057 :Organism_1 ;
    obo:RO_0000057 :Organism_2 ;
    rdfs:comment "Enhydra lutris nereis eating Mytilus californianus"@en .
 
  :Organism_1 a NCBITaxon:1049777 ;
    obo:RO_0002470 :Organism_2 .

  :Organism_2 a NCBITaxon:6549 .
}
 
:NanoPub_1_Provenance {
  :NanoPub_1_Assertion opm:wasDerivedFrom <https://www.inaturalist.org/observations/4493862> ;
    opm:wasGeneratedBy <http://doi.org/10.5281/zenodo.321714> .
}
 
:NanoPub_1_Pubinfo {
  : pav:authoredBy <https://www.inaturalist.org/people/76726> ,
        <https://www.inaturalist.org/people/262301> .
  : pav:createdBy <https://www.inaturalist.org/people/76726> ;
    dcterms:created "2017-04-10T06:40:46-10:00"^^xsd:dateTime .
}
```

Using Tobias Kuhn's https://github.com/Nanopublication/nanopub-java this produces the following trusty nanopub (also at [trusty.seaOtterEatingMussel.trig](https://github.com/globalbioticinteractions/globalbioticinteractions/wiki/trusty.seaOtterEatingMussel.trig)):

```
@prefix this: <http://np.globalbioticinteractions.org/RAR_5aLRSYLEmFFGUSXZTlaCgqOXWeldk2CIGOM-bRTqo> .
@prefix sub: <http://np.globalbioticinteractions.org/RAR_5aLRSYLEmFFGUSXZTlaCgqOXWeldk2CIGOM-bRTqo#> .
@prefix nanopub: <http://www.nanopub.org/nschema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix opm: <http://purl.org/net/opmv/ns#> .
@prefix pav: <http://swan.mindinformatics.org/ontologies/1.2/pav/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix NCBITaxon: <http://purl.obolibrary.org/obo/NCBITaxon_> .

sub:NanoPub_1_Head {
	this: nanopub:hasAssertion sub:NanoPub_1_Assertion ;
		nanopub:hasProvenance sub:NanoPub_1_Provenance ;
		nanopub:hasPublicationInfo sub:NanoPub_1_Pubinfo ;
		a nanopub:Nanopublication .
}

sub:NanoPub_1_Assertion {
	sub:Interaction_1 obo:RO_0000057 sub:Organism_1 , sub:Organism_2 ;
		a obo:GO_0044419 ;
		rdfs:comment "Enhydra lutris nereis eating Mytilus californianus"@en .
	
	sub:Organism_1 obo:RO_0002470 sub:Organism_2 ;
		a NCBITaxon:1049777 .
	
	sub:Organism_2 a NCBITaxon:6549 .
}

sub:NanoPub_1_Provenance {
	sub:NanoPub_1_Assertion opm:wasDerivedFrom <https://www.inaturalist.org/observations/4493862> ;
		opm:wasGeneratedBy <http://doi.org/10.5281/zenodo.321714> .
}

sub:NanoPub_1_Pubinfo {
	this: dcterms:created "2017-04-10T06:40:46-10:00"^^xsd:dateTime ;
		pav:authoredBy <https://www.inaturalist.org/people/262301> , <https://www.inaturalist.org/people/76726> ;
		pav:createdBy <https://www.inaturalist.org/people/76726> .
}
``` 
