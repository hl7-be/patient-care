# IG Home Page - HL7 Belgium Patient Care v1.2.0

## IG Home Page

This is the HL7 Belgium FHIR Implementation Guide for Patient Care, prepared by the Patient Care Work Group.

### Scope

The resources in this Implementation Guide are contextualizations of the FHIR resources and are agnostic of any specific use case.
 Therefore they provide guidance and minimal constraints, to provide a generic basis for interoperability while allowing the resources to be profiled with additional details in different topics. 
 Notably, resources like [BeCarePlan](StructureDefinition-be-care-plan.md), [BeTask](StructureDefinition-be-task.md), and to some extent CareTeam, are multi-purpose, and are expected to have different profiles for different types of use cases.

### Usage

These resources are expected to be further profiled by different use cases, in the different working groups. By providing a minimal contextualization, these resources can be used **as is**, if a more specific national profile is not used. Implementers are invite to always use the most specific profile that matches their scope. When there is none, the community is invited to discuss and promote a standard profile. Implementers may use these generc profiles in situations where no profile exists.

### Dependencies

This IG Contains the following dependencies on other IGs.




### Cross Version Analysis

This is an R4 IG. None of the features it uses are changed in R4B, so it can be used as is with R4B systems. Packages for both [R4 (hl7.fhir.be.patient-care.r4)](../package.r4.tgz) and [R4B (hl7.fhir.be.patient-care.r4b)](../package.r4b.tgz) are available. 

### Intellectual Property

This publication includes IP covered under the following statements.

* This material contains content from [LOINC](http://loinc.org). LOINC is copyright © 1995-2020, Regenstrief Institute, Inc. and the Logical Observation Identifiers Names and Codes (LOINC) Committee and is available at no cost under the [license](http://loinc.org/license). LOINC® is a registered United States trademark of Regenstrief Institute, Inc.

* LOINC: [BeCareTeam](StructureDefinition-be-careteam.md) and [BeModelCareTeam](StructureDefinition-BeModelCareTeam.md)


* This material contains content that is copyright of SNOMED International. Implementers of these specifications must have the appropriate SNOMED CT Affiliate license - for more information contact [https://www.snomed.org/get-snomed](https://www.snomed.org/get-snomed) or [info@snomed.org](mailto:info@snomed.org).

* [SNOMED Clinical Terms&reg; (SNOMED CT&reg;)](http://hl7.org/fhir/R4/codesystem-snomedct.html): [BeModelCarePlan](StructureDefinition-BeModelCarePlan.md)


