## Classes
APPN will define all classes other than foundational schema.org and RO-Crate classes (i.e. File, Dataset, Organization and Person) within an APPN namespace, https://schema.plantphenomics.org.au/ (abbreviated as appn:), even though most of those will then be documented as subclasses of PPEO or SOSA classes.

The minimal subset of classes and properties for early implementation is as follows (italicised names are less securely defined than others).

Unless otherwise specified, all classes and properties will have URIs under https://schema.plantphenomics.org.au/ (e.g. https://schema.plantphenomics.org.au/Study and https://schema.plantphenomics.org.au/hasPart), but the class and property names can be used without qualification in contexts where there is no ambiguity (e.g. spreadsheets of class instances for vocabulary generation, helper functions for RO-Crate generation). The schema prefix identified terms from the schema.org namespace, sosa from the SOSA namespace and rdfs from the RDFS namespace.

Unless specified, @id is any URI. All classes inherit from schema:Thing and allow for name, description, alternateName and url properties.

* schema:Dataset - instances may be local parts of the RO-Crate or external resources referenced by DOI
   * @id: DOI | URI
   * schema:hasPart: Dataset | File
   * other standard [schema:Dataset](https://schema.org/Dataset) properties
* File (schema:MediaObject) - File is an RO-Crate alias for schemaMediaObject
   * @id: DOI | URI
   * other standard [schema:MediaObject](https://schema.org/MediaObject) properties
   * containsInstances: rdfs:Class - intended as an easy way to specify that each record in a tabular file contains properties for a single instance of a given class
* schema:Organization
   * @id ROR | URI
   * other standard [schema:Organization](https://schema.org/Organization) properties
* schema:Person
   * @id: ORCID | URI
   * other standard [schema:Person](https://schema.org/Person) properties
* Investigation - APPN specialisation of ISA/MIAPPE/PPEO Investigation
   * @id: RAiD | URI
* Study - APPN specialisation of ISA/MIAPPE/PPEO Study 
   * @id: RAiD | URI
   * partOf : Investigation - link from Study side because Investigation may pre-exist a Study and be defined externally
   * hasPart: Observation | Control | Sample | Transformation - range is any APPN Assay class
* ObservationUnit - APPN specialisation of MIAPPE/PPEO ObservationUnit and sosa:FeatureOfInterest
   * _?hasMaterial?_: appn:BiologicalMaterial
   * _?inContextOf?_: appn:ObservationUnit
* ObservedVariable - APPN specialisation of MIAPPE/PPEO ObservedVariable and sosa:Property (see https://w3c.github.io/sdw-sosa-ssn/ssn/#ModelPropertyDefinition)
   * _?representsTrait?_: appn:Trait
   * _?usesScale?_: appn:Scale
* Observation - APPN specialisation of sosa:Observation and ISA Assay
   * startTime: datetime
   * endTime: datetime
   * observes: ObservedVariable
   * isForObservationUnit: ObservationUnit
   * madeByObserver: Person | Sensor (the primary sensing Observer - we may want a separate property for the person carrying out the Assay where this is not the Observer)
   * usesMethod: Method - APPN specialisation of sosa:usedMethod and PPEO hasMethod
* Trait - APPN specialisation of MIAPPE Trait
   * narrower: ontology term URI (need to put some work into this relationship - SKOS, RDFS?)
* Scale - APPN specialisation of MIAPPE Scale
   * narrower: ontology term URI (need to put some work into this relationship - SKOS, RDFS?)
* Method - APPN specialisation of MIAPPE Method and sosa:Procedure (and perhaps schema:HowTo, which provides a model for step-by-step documentation)
   * _?documentedIn?_: URL for resource documenting method
* Sensor - APPN specialisation of sosa:Sensor and schema.org IndividualProduct
   * schema:model: string
   * schema:serialNumber: string
* Platform - APPN specialisation of sosa:Platform
   * schema:model: string
   * schema:serialNumber: string
* GrowthFacility - APPN specialisation of MIAPPE GrowthFacility and schema.org IndividualProduct (to support model and serialNumber values for cabinets, etc.)
   * growthFacilityType: GrowthFacilityType - APPN class - see below
   * wktString: string - flexible representation of shape, bounding box or coordinates (need a way to express spatial location and shape at least for field sites)
* GrowthFacilityType - APPN class for vocabulary of growth facility types (enumeration with labels and descriptions, plus mappings to Crop Research Ontology [to support MIAPPE expectations](https://github.com/aus-plant-phenomics-network/appn-implementation/issues/74))

The following classes will also be needed and some may be required sooner:

* appn:BiologicalMaterial
* appn:Deployment
* appn:SoftwareApplication
* appn:Result
* appn:Control
* appn:ControlledVariable
* appn:Sampling
* appn:Sample
* appn:Transformation
* appn:Investigation


# Legacy content
The remainder of this page requires revision and integration with the sections above.

See the pages for each class for definitions, interrelationships and APPN publication strategies for associated instance data.

## schema.org base classes

- [MediaObject](File) as [[File]]
- [[Dataset]]
- [[Organization]]
- [[Person]]
- [[SoftwareApplication]]

## RO-Crate alias

- [[File]]

## MIAPPE classes
MIAPPE classes are preferred where these are present and well-defined.

- [DataFile](File) as [[File]]
- [[GrowthFacility]]
- [Institution]() as [[Organization]]
- [[Investigation]]
- [[Method]]
- [[ObservationUnit]]
- [[ObservedVariable]]
- [[Person]]
- [[Sample]]
- [[Scale]]
- [[Study]]
- [[Trait]]

## SOSA classes
MIAPPE does not include any representation for Sensors and sensor Platforms. APPN is adopting these and other relevant classes from SSN/SOSA:

- [[Deployment]] (SSN class - http://www.w3.org/ns/ssn/Deployment)
- [FeatureOfInterest](ObservationUnit) (SOSA class - http://www.w3.org/ns/sosa/FeatureOfInterest) as [[ObservationUnit]]
- [[Observation]] (SOSA class - http://www.w3.org/ns/sosa/Observation)
- [ObservableProperty](ObservedVariable) (SOSA class - http://www.w3.org/ns/sosa/ObservableProperty) as [[ObservedVariable]]
- [[Platform]] (SOSA class - http://www.w3.org/ns/sosa/Platform)
- [Procedure](Method) (SOSA class - http://www.w3.org/ns/sosa/Procedure) as [[Method]]
- [[Result]] (SOSA class - http://www.w3.org/ns/sosa/Result)
- [[Sample]] (SOSA class - http://www.w3.org/ns/sosa/Sample)
- [[Sampling]] (SOSA class - http://www.w3.org/ns/sosa/Sampling)
- [[Sensor]] (SOSA class - http://www.w3.org/ns/sosa/Sensor)

## PROV-O classes
PROV-O is well-defined and provides generalised concepts important to modelling data values.

- [[Activity]]
- [[Agent]]
- [Entity](Result) as [[Result]]

## Software Ontology classes
If additional detail is required for software components, the Software Ontology will be used.

- [Software](SoftwareApplication) as [[Software]]

## Units Ontology
The Units Ontology may help to formalise the values recorded in data.

- [Quality](ObservedVariable) as [[ObservedVariable]]
- [Unit](Scale) as [[Scale]]