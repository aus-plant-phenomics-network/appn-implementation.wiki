## Architecture

1. APPN maintains an RO-crate- and schema.org-compliant schema with classes and properties for all significant elements expected in APPN data or metadata.
1. The data and metadata for an APPN dataset together form a graph of instances of the classes in this schema.
1. The union of all APPN datasets forms a super-graph that can be interrogated through the APPN data portal.
1. APPN maintains additional schema files that represent alignment modules between the APPN schema and associated ontologies (PPEO, SOSA, etc.).
1. The alignment modules are optional for most APPN users but provide semantic structure for wider data integration and reuse.
1. People identified by an ORCID can be referenced as externally defined instances of the APPN Person class.
1. Organisations identified by a ROR id can be referenced as externally defined instances of the APPN Organization class.
1. Files and Datasets identified by a DOI can be referenced as externally defined instances of the File and Dataset classes.
1. Research activities identified by a RAiD can be referenced as externally defined instances of the APPN Investigation class or any of the APPN assay classes (Observation, Transformation, Control, Sample). The dataset itself represents an ISA Study.
1. Instances of the APPN Person, Organization and Investigation classes should use ORCID, ROR or RAiD identifiers wherever these have been defined.
1. APPN nodes are encouraged to document their instances of the APPN GrowthFacility, Platform, Sensor and Trait classes (and any node-specific instances of the APPN GrowthFacilityType, Scale and BiologicalMaterial classes) in standard spreadsheets that APPN then publishes as vocabularies of instances of the associated APPN class, each with an HTTPS URI as the instance identifier.
1. Instances (terms) in these APPN node vocabularies and instances associated with ORCID, ROR, DOI or RAiD identifiers support cross-linkages between references to these instances in multiple APPN datasets and add value to the APPN super-graph.
1. All other instances of APPN classes normally appear in a single APPN dataset and are identified with an identifier scoped to the dataset and exposed as a URI in a namespace tied to the dataset.
1. Instances inside a dataset are represented either as JSON-LD objects inside RO-Crate metadata or as rows in a tabular file described by a File instance associated with a schema that documents which APPN class is represented by the rows in the File.
1. As a result, all metadata and tabular data inside an APPN dataset can be joined and viewed as a graph of APPN class instances.
1. APPN operates a proxy service that maps references to the URI id for a dataset-specific class instance to a linked-data view of the instance, ensuring that these are explorable nodes of the super-graph.