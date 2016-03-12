# Welcome to COMODI

COMODI is an ontology, because COmputational MOdels Differ. Have a look at the following figure to have a quick-start on COMODI. A detailed description is available at the [COMODI web page.](http://purl.uni-rostock.de/comodi/comodi)

[![COMODI overview](http://purl.uni-rostock.de/comodi/latest/whole.svg)](http://purl.uni-rostock.de/comodi/latest/whole.svg)
_(click to get a larger version)_

## Definitions

* The COMODI namespace is `http://purl.uni-rostock.de/comodi/comodi#` and we recommend using `comodi:` as a prefix. That means if you want to address the `KnowledgeGain` term you should go for `comodi:KnowledgeGain` to link to `http://purl.uni-rostock.de/comodi/comodi#KnowledgeGain`
* The central subtree in COMODI is rooted by [`comodi:Change`](http://purl.uni-rostock.de/comodi/comodi#Change).
* A [`comodi:Change`](http://purl.uni-rostock.de/comodi/comodi#Change) can be described in detail using four object properties and terms of the four other branches in COMODI. That means a [`comodi:Change`](http://purl.uni-rostock.de/comodi/comodi#Change) ...
 * [`comodi:appliesTo`](http://purl.uni-rostock.de/comodi/comodi#appliesTo) [`comodi:XmlEntity`](http://purl.uni-rostock.de/comodi/comodi#XmlEntity) — links a change to a [`comodi:XmlEntity`](http://purl.uni-rostock.de/comodi/comodi#XmlEntity), e.g., an XML attribute (see [`comodi:XmlAttribute`](http://purl.uni-rostock.de/comodi/comodi#XmlAttribute)).
 * [`comodi:hasIntention`](http://purl.uni-rostock.de/comodi/comodi#hasIntention) [`comodi:Intention`](http://purl.uni-rostock.de/comodi/comodi#Intention) — explains the intention of a change, e.g., an extension of the model (see [`comodi:Expansion`](http://purl.uni-rostock.de/comodi/comodi#Expansion)).
 * [`comodi:hasReason`](http://purl.uni-rostock.de/comodi/comodi#hasReason) [`comodi:Reason`](http://purl.uni-rostock.de/comodi/comodi#Reason) — provides a reason for a change, e.g., a mismatch with the corresponding publication (see [`comodi:MismatchWithPublication`](http://purl.uni-rostock.de/comodi/comodi#MismatchWithPublication)).
 * [`comodi:affects`](http://purl.uni-rostock.de/comodi/comodi#affects) [`comodi:Target`](http://purl.uni-rostock.de/comodi/comodi#Target) — indicates which part of the model has changed, e.g., a species definition (see [`comodi:SpeciesSetup`](http://purl.uni-rostock.de/comodi/comodi#SpeciesSetup)).


## Routing

* Explore [COMODI at the project's website](http://purl.uni-rostock.de/comodi/comodi)
* [Please help us improving the ontology](Please-Send-Comments)
* There is a JAVA library to use COMODI in your tools: [jCOMODI](https://github.com/binfalse/jCOMODI)
* COMODI is mirrored to BioPortal, see [COMODI on BioPortal.](http://bioportal.bioontology.org/ontologies/COMODI)