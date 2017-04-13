This page provides examples on how to represent species interactions as trusty [nanopublications](http://nanopub.org) (see [Kuhn et al. 2016](https://doi.org/10.7717/peerj-cs.78)). 

Adapted from http://nanopub.org/wordpress/?page_id=57 , the example below attempts to describe the species interaction reported by [Chris Rohrer](https://www.inaturalist.org/people/76726) at [iNaturalist observation 4493862](https://www.inaturalist.org/observations/4493862). Also available through [GloBI](http://globalbioticinteractions.org/?accordingTo=https://www.inaturalist.org/observations/4493862). 

From [seaOtterEatingMussel.trig](https://github.com/jhpoelen/eol-globi-data/wiki/seaOtterEatingMussel.trig):
```rdf/trig
@prefix nanopub: <http://www.nanopub.org/nschema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix opm: <http://purl.org/net/opmv/ns#> .
@prefix pav: <http://swan.mindinformatics.org/ontologies/1.2/pav/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix sio: <http://semanticscience.org/resource/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix ncbiTaxon: <https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=> .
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
 
  :Organism_1 a obo:CARO_0010004 ;
    obo:RO_0002350 ncbiTaxon:1049777 ;
    obo:RO_0002470 :Organism_2 .

  :Organism_2 a obo:CARO_0010004 ;
    obo:RO_0002350 ncbiTaxon:6549 ;
    obo:RO_0002471 :Organism_1 .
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

Using Tobias Khun's https://github.com/Nanopublication/nanopub-java this produces the following nanopub (also at [trusty.seaOtterEatingMussel.trig](https://github.com/jhpoelen/eol-globi-data/wiki/trusty.seaOtterEatingMussel.trig)):

```
@prefix this: <http://np.globalbioticinteractions.org/RAIyiPsnaa-yQ-cFb6bGTS_n-hDQfVxfmCdYxidRsXTSk> .
@prefix sub: <http://np.globalbioticinteractions.org/RAIyiPsnaa-yQ-cFb6bGTS_n-hDQfVxfmCdYxidRsXTSk#> .
@prefix nanopub: <http://www.nanopub.org/nschema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix opm: <http://purl.org/net/opmv/ns#> .
@prefix pav: <http://swan.mindinformatics.org/ontologies/1.2/pav/> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix obo: <http://purl.obolibrary.org/obo/> .
@prefix ncbiTaxon: <https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=> .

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
        
        sub:Organism_1 obo:RO_0002350 ncbiTaxon:1049777 ;
                obo:RO_0002470 sub:Organism_2 ;
                a obo:CARO_0010004 .
        
        sub:Organism_2 obo:RO_0002350 ncbiTaxon:6549 ;
                obo:RO_0002471 sub:Organism_1 ;
                a obo:CARO_0010004 .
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
