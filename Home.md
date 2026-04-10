# APPN Data Handbook

## Introduction

The [Australian Plant Phenomics Network](https://plantphenotyping.org.au) (APPN) is transitioning to become a [FAIR](https://ardc.edu.au/resource/fair-data/) digital research infrastructure with modern data engineering practices applied to all data collection and management activity. The goal is to ensure that all APPN images and measurements are fully described through rich structured metadata and that all data can be reliably interpreted both by human users and software applications. 

This wiki brings together documentation on the following topics: 

1. [[Data principles]]
1. [[Data architecture]]
1. [[Domain model]]
1. [[Data classes]]
1. [[Data and metadata standards]]
1. [[Data collection and packaging pipelines]]
1. [[Vocabularies]]
1. [[Software ecosystem]]
1. [[Data samples]]

Content is partial and evolving. These materials will be updated as standards are established, solutions are defined, and software is developed.

### New structure

1. Sensing -> Spreadsheet ==> Sensing -> FAIR -> Spreadsheet (Introduce data engineering model)
1. Classes - Why class-centric?
1. Instances - Identified example of class with useful properties
1. Serialisation - very flexible
1. Types of instance: external, vocabulary, in-dataset
1. Delivering vocabulary instances
1. JSON-LD for in-dataset instances
1. Fully compatible with other representations (relational, triple, ...)
1. Hide complexity from users - spreadsheets and metadata in ==> internal model ==> landing page and spreadsheets out
1. Support integration, meta-analysis, cross-domain linkage, etc.
1. Overview of classes

### History
- 2022-06-03 - Migrated initial contents from Word document