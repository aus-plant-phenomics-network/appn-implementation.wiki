## Principles

APPN aims to ensure that data collected in any phenotyping study at any of its nodes can be correctly interpreted and reused by any human user or software application. 

In practice, data collected by each node may reflect the structures and standards used by different equipment providers or the outputs from different software pipelines that may need to remain unchanged. This results in data heterogeneity that APPN must accommodate in its data packaging and publication processes. 

APPN will achieve this by assisting all nodes in mapping their data into a consistent yet highly flexible format. This format requires standardisation in two areas: concepts (i.e. semantics) and representation (i.e. syntax). 

For the first, APPN will adopt a conceptual framework for plant phenotyping data that will enable all nodes and all users of APPN data to describe and communicate information about any study using a common language and shared understanding of the elements we need to describe and discuss. This conceptual framework is a domain model, a generalised conceptualisation of the structure of a plant phenotyping study. This section outlines APPN’s planned domain model and how it is expected to evolve as technologies and needs change. The APPN Central Data Team will develop and support tools that enable each node to describe their data in terms of this domain mode. 

For the second, APPN will adopt international best practices for gathering domain-compliant data and digital assets from each study, representing each part with human- and machine-readable metadata, and delivering the results as a FAIR data package. Benefits from this will include the ability for any APPN node or user to open any APPN data package    and understand and correctly handle all the data that were collected as part of a study, and a significantly increased possibility that international users and users from other research domains will also be able to understand these data for their own use. See: [Data and Metadata Standards](bookmark://_Data_and_metadata). 

See [[Data classes]] for a list of data classes used by APPN.

## MIAPPE 

The [Minimum Information About a Plant Phenotyping Experiment](https://www.miappe.org/) (MIAPPE) model is the product of collaborative standards development from multiple groups around the world working with plant phenotyping data. It is described as follows: 

“MIAPPE is a [Minimum Information (MI)](http://www.nature.com/nbt/journal/v26/n8/full/nbt.1411.html) standard for plant phenotyping. It defines a list of attributes that might be necessary to fully describe a phenotyping experiment, following [the model originally established for microarray data](http://fged.org/projects/miame/). Not all of the elements listed in an MI must be reported in each case. An MI document should rather be considered as a checklist and consulted by a person describing or depositing the data to ensure the inclusion of all important data characteristics, i.e. what is meaningful for the interpretation and potential replication of the research.” 

![Subset of the Plant Phenotyping Experiment Ontology representing the MIAPPE data model.](https://www.researchgate.net/publication/339937041/figure/fig1/AS:11431281250203694@1717777750218/Subset-of-the-Plant-Phenotyping-Experiment-Ontology-representing-the-MIAPPE-data-model.png)

Figure 1: Partial overview of MIAPPE classes and relationships 

As with other Minimum Information models, MIAPPE does not provide a complete and authoritative structure for handling all data relevant to its domain. Rather, it maps out the main concepts that need to be agreed by practitioners to ensure that the most significant aspects of any plant phenotyping experiment can be communicated in a way that other practitioners will be able to understand. 

The heart of MIAPPE is a set of classes (represented by blue circles in Fig. 1 in Papoutsoglou et al. 2020, [Enabling reusability of plant phenomic datasets with MIAPPE 1.1](https://doi.org/10.1111/nph.16544)). Each class represents a set of identifiable objects or concepts that share a common definition. Practitioners should readily recognise examples of many of these classes in the data they collect. They should also be able to recognise when two or more examples should be considered to be references to the “same” thing. Each distinct instance of each of these classes is something which we can describe and to which we can attach an identifier as a label so we can refer to it and retrieve the appropriate description.  Instances of these classes can be linked using standard relationships represented by MIAPPE properties. Indeed, relationship properties are an important part of the metadata that describes each instance. For example, the Observation Units for a Study are normally plants each of which has a genotype identified as its Biological Material. 

The APPN team developed [a set of implementation questions](MIAPPE_Hierarchy_v.0.3.docx) around use of MIAPPE to represent FAIR and reusable data assets. Most of these are now addressed through use of SOSA and PROV-O as more formal foundations. In particular, APPN plans to address issues in MIAPPE as follows:

1. Each `Study` will comprise a set of `Assay`s - each `Assay` will be an instance of one of the four following subclasses:
    1. `Observation` (subclass of `sosa:Observation`) - an event that delivers values (image(s) or measurement(s)) for an `ObservedVariable` derived directly from an `ObservationUnit` by a `Sensor` or a `Person` acting as the `Observer` (subclass of `sosa:Sensor`).
    2. `Transformation (subclass of `sosa:Observation) - an event that delivers values for an `ObservedVariable` derived from earlier `ObservedVariable` values by a `Software` or a `Person` acting as the `Transformer` (subclass of `sosa:Sensor`).
    3. `Sampling` (subclass of `sosa:Sampling) - an event that derives a new `ObservationUnit` as a `Sample` from an existing `ObservationUnit` by a `Sampler` or a `Person` acting as a `Sampler`.
    4. `Control` (subclass of `sosa:Actuation) - an event that changes the value of a `ControlledVariable` for an `ObservationUnit` by means of an `Actuator`, a `Person` or a `Software` acting as a `Controller` (subclass of `sosa:Actuator`).
2. Images will be modeled as complex values for an associated `ObservedVariable`.
3. `GrowthFacility` is a subclass of `ObservationUnit`, meaning that environmental measurements will normally be associated with a `GrowthFacility` as the relevant `ObservationUnit`. Growth facilities will include any level of environmental context at which observations are gathered. This may include pots, trays, rhizoboxes, plots, etc. as well as glasshouses, cabinets, fields, etc.
4. The MIAPPE ObservationUnitHierarchy will be made concrete by indicating a hierarchy of contexts for each `ObservationUnit`. Any `ObservationUnit` (including a `GrowthFacility` and a `Sample`) may be associated via an `inContextOf` property with a more encompassing biological or environmental `ObservationUnit` from which it inherits associated `ObservedVariable` values. For example, a leaf-clip `Sample` could be in the context of a leaf `ObservationUnit` that is itself in the context of a plant `ObservationUnit` that is in the context of a pot `GrowthFacility` in the context of a growth-chamber `GrowthFacility`.
5. Most MIAPPE Factors Values, Environmental Parameters and Events should be modeled as `Control`s that set `ControlledVariables` for an `ObservationUnit` for the subsequent phase of the `Study`. This applies to anything quantifiable. A `ControlledVariable` will be associated with a `Method` (via the `Control` object), a `Trait` and a `Scale` just as each `ObservedVariable` has these associations. This will simplify integration of observed and controlled values in each `Study`.
6. Since each `Assay` (of any of the four subclasses) can be associated with `startTime` and `endTime` values, it is possible to sequence all associated `ObservedVariable` and `ControlledVariable` values for analysis and to list the `Assay`s as a full account of the `Study` methods.

## Other ontologies

MIAPPE (and PPEO) lack several classes that are necessary for documenting a plant phenotyping study. The following ontologies will be used to provide these classes in forms that are expected to be widely reusable. In many cases, multiple ontologies offer different classes for the same or closely similar concepts. In such cases, APPN will seek to model metadata to assert multiple class relationships via derived classes.

* [schema.org](https://schema.org/docs/full.html) 
* [PROV-O](https://www.w3.org/TR/prov-o/)
* [SOSA](https://www.w3.org/TR/vocab-ssn/)
* [Units Ontology](https://doi.org/10.1093/database/bas033)
* [Software Ontology](10.1186/2041-1480-5-25)

## RO-Crate

RO-Crate is a general packaging model for data assets. It relies on JSON-LD metadata to document and describe these assets, with schema.org classes as the core of its class model. 

APPN is adopted RO-Crate as its metadata serialisation format and will build on the schema.org class hierarchy to represent the data classes required to represent MIAPPE and other elements not properly addressed in MIAPPE.

## Documents

The following specification documents are relevant and will guide implementation.

- [Linked Data Patterns](https://patterns.dataincubator.org/book/) - design patterns for linked data
- [MIAPPE Checklist Data Model](https://github.com/MIAPPE/MIAPPE/blob/master/MIAPPE_Checklist_Data_Model.xlsx) - Excel overview of MIAPPE classes and properties
- [Plant Phenotyping Experiment Ontology (PPEO)](https://agroportal.lirmm.fr/ontologies/PPEO) - OWL representation
- [PROV-O: The PROV Ontology - W3C Recommendation](https://www.w3.org/TR/prov-o/)
- [Semantic Sensor Network Ontology - W3C Editor's Draft](https://w3c.github.io/sdw-sosa-ssn/ssn/) - includes draft SOSA-PROV alignments
