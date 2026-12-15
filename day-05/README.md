# Day 05 - Synthea, FHIR, C-CDA and UUID

## Assignment Introduction

The objective of this assignment is to generate synthetic patient data using Synthea and understand healthcare data exchange using FHIR and C-CDA standards.

## 1. Java Installation

- Installed Eclipse Temurin Java 17.
- Configured JAVA_HOME.
- Verified the installation using the following commands:

    java -version
    javac -version
    echo %JAVA_HOME%

## 2. Synthea Setup

Synthea is an open-source synthetic patient generator that creates realistic but fictional healthcare records.

Downloaded Synthea from:
https://github.com/synthetichealth/synthea/releases

## 3. Patient Data Generation

Executed the following command:

    java -jar synthea-with-dependencies.jar -p 1 --exporter.fhir.export=true --exporter.ccda.export=true

Successfully generated one synthetic patient in FHIR JSON and C-CDA XML formats.

## 4. Generated Patient Details

- Name: Isaias604 Anderson154
- Age: 28 years
- Gender: Male
- Date of Birth: 1998-05-12
- Location: Beverly, Massachusetts

## 5. FHIR vs C-CDA

FHIR represents healthcare information using individual resources and supports JSON and XML formats.

C-CDA represents healthcare information using structured clinical documents in XML format.

## 6. UUID

UUID stands for Universally Unique Identifier.
It is a 128-bit identifier designed to uniquely identify records across different systems.

Generated Patient ID:
1b4d3d16-2a18-0502-fe87-f2f1529e6dd4

The same identifier was observed in both generated FHIR and C-CDA files.

## 7. US Core Patient Profile - STU9

The US Core Patient Profile defines requirements for exchanging patient demographic information in the United States.

Key concepts to study:
- Patient identifiers
- Name
- Gender
- Birth date
- Address
- Contact information
- Cardinality
- Mandatory elements
- Must Support elements
- Extensions

Reference:
http://hl7.org/fhir/us/core/STU9/StructureDefinition-us-core-patient.html

## 8. Learning Outcomes

- Installed and configured Java 17.
- Generated synthetic patient records using Synthea.
- Examined FHIR JSON and C-CDA XML structures.
- Understood UUID and patient identification.
- Identified the US Core Patient Profile in generated FHIR data.

All generated patient data is synthetic and does not represent real patients.
