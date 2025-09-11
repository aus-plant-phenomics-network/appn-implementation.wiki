## Classes
APPN will define all classes other than foundational schema.org and RO-Crate classes (i.e. File, Dataset, Organization and Person) within an APPN namespace, https://schema.plantphenomics.org.au/ (abbreviated as appn:), even though most of those will then be documented as subclasses of PPEO or SOSA classes.

The minimal subset of classes and properties for early implementation is as follows (italicised names are less securely defined than others):

* Dataset (id may be DOI - standard schema.org properties, instances may be local parts of the RO-Crate or external resources referenced by DOI)
   * hasPart: File
* File (standard schema.org properties)
   * containsInstances: rdfs:Class (intended as an easy way to specify that each record in a tabular file contains properties for a single instance of a given class - standard schema.org properties)
* Organization (id as ROR)
* Person (id as ORCID - standard schema.org properties)
* appn:Study
   * hasPart: appn:Observation, appn:Control, appn:Sample, appn:Transformation (Assay classes)
* appn:ObservationUnit
   * _?hasMaterial?_: appn:BiologicalMaterial
   * _?inContextOf?_: appn:ObservationUnit
* appn:ObservedVariable
   * _?representsTrait?_: appn:Trait
   * _?usesScale?_: appn:Scale
* appn:Observation (most properties will be common to all Assay classes)
   * startTime: datetime
   * endTime: datetime
   * observes: appn:ObservedVariable
   * isForObservationUnit: appn:ObservationUnit
   * madeByObserver: Person, appn:Sensor (the primary sensing Observer - we may want a separate property for the person carrying out the Assay where this is not the Observer)
   * usesMethod: appn:Method
* appn:Trait
   * narrower: ontology term URI (need to put some work into this relationship - SKOS, RDFS?)
* appn:Scale
   * narrower: ontology term URI (need to put some work into this relationship - SKOS, RDFS?)
* appn:Method
   * _?documentedIn?_: URL for resource documenting method
* appn:Sensor (subclass of sosa:Sensor)
* appn:Platform (subclass of sosa:Platform)
* appn:GrowthFacility (subclass of appn:ObservationUnit)
   * _?facilityType?_: ontology term URI (need to put some work into this - should we have subclasses or types)
   * _?wkt?_: string (need a way to express spatial location and shape at least for field sites)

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