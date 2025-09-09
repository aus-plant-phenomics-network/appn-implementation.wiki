### Concept

The APPN RO-Crate library will be a Python package to support the creation and use of compliant RO-Crate datasets. It should include methods that support all aspects of programmatic creation and validation of an RO-Crate.

The [rocrate](https://pypi.org/project/rocrate/) library available in PyPi offers some basic function and is a good model on which we can build. The UQ LDACA team also has tools it has developed.

The library should construct the ro-crate-metadata.json file and manage the necessary folder structure, including organisation around APPN's data tiers. 

### Requirements

#### Basic
1. Creating a new RO-Crate should include initialising a folder and adding a starter ro-crate-metadata.json file.
2. Basic methods for adding an object to the RO-Crate graph as a dictionary of properties. Common properties such as classnames can be offered as separate parameters, but it should be possible just to create a complete node using a single dictionary.
3. As with the PyPi library, it should be possible to provide the path for a source file and the destination path (relative to the root RO-Crate folder) for any object that represents a file or dataset (i.e. folder of files) asset. Files should be placed inside the RO-Crate folder at the specified location. Nodes should be discouraged from adding or moving files except using this method.
4. There should also be a method to handle the possible (although less common) case of adding files that are not referenced from the graph.
5. Constructed RO-Crates should be valid and include references to all schemas used.
6. All methods should aim to simplify all edits by allowing use of recognised class names (e.g. Platform rather than https://schema.plantphenomics.org.au/Platform or even appn:Platform). Sensible APPN defaults should help our users.
7. Where possible, on the assumption that object labels are kept unique and known or predictable, clients of the library should be able to use these labels in place of URIs. Context will assist this. If an RO-Crate is for UQ and a reference is made to a Sensor GOBI-1, it can be assumed that this is the same as e.g. https://id.plantphenomics.org.au/Sensor/UQ/GOBI-1 if that is the URI convention.

#### APPN core
8. Helper methods should be developed that simplify the addition of objects belonging to classes in the APPN schema. These can assist with validation and can simplify patterns that need to be followed. For example if an APPN vocabulary for a node includes instances of an appn:Deployment which include properties referencing an appn:Platform and one or more appn:Sensors, a crate.addDeployment() method can import the records for the platform and sensors as well as the deployment.
9. RO-Crates should use URIs as ids for all nodes that may be referenced in multiple datasets, in particular for any objects published in vocabularies. Entities referenced only in a single dataset may have appropriate local ids, but (assuming this is possible) it would still be best to put these ids in a namespace based on the URI for the dataset itself (normally a DOI in its URI form). See notes from UQ on their identifier scheme for this purpose.
10. Each APPN schema class should be associated with a Python validation routine that can be enhanced over time, e.g. to flag unknown properties or unsupported values. It should be possible to run validation for a complete RO-Crate and get a human-readable report on any issues.

#### APPN extensions
11. Further methods may be developed to encapsulate more complex interactions, for example processing the tabular data from a PSI instrument and converting it into a set of RO-Crate objects.
12. Other methods will be required to support easy extraction of data in different formats, including metadata representations for landing pages, etc.