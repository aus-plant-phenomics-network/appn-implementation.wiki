## Components
APPN aims to link data from all node activities as an interconnected FAIR data graph that as far as possible associates stable concepts and entities with stable IRIs and other persistent identifiers. The following components contribute to this graph:

1. APPN class definitions: schema including references for use of other domain ontologies
2. Domain ontologies: particularly MIAPPE/PPEO, PROV-O, SOSA, QUDT, Plant Trait Ontology, Plant Ontology, other crop ontologies
3. Resolvable PIDs: primarily DOIs, ORCIDs, RORs and RAiDs
4. Vocabularies of class instances: published to RVA with stable IRIs
5. RO-Crate JSON-LD metadata for datasets and their context

The first two components define the class model supported for APPN data. The next two (along with instances from the Plant Trait Ontology) define the sets of known reusable instances for each class in this model. The last uses this populated framework to contextualise, document and represent all the data and metadata associated with each study.

### ARCP identifiers

LDACA is using ARCP identifiers for objects inside a given RO-Crate. This provides mechanisms for lookup both within and between packages. See: https://arxiv.org/pdf/1809.06935 (paper), https://datatracker.ietf.org/doc/html/draft-soilandreyes-arcp-03 (draft specification) and https://pypi.org/project/arcp/ (Python package).