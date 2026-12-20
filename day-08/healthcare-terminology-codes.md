# Day 08 - Healthcare Terminology Codes

## Assignment Objective

To understand SNOMED CT, RxNorm and LOINC coding systems and their applications in healthcare interoperability and FHIR.

## 1. SNOMED CT

### Definition

SNOMED CT stands for Systematized Nomenclature of Medicine Clinical Terms.

It is a standardized clinical terminology used to represent diseases, symptoms, clinical findings, procedures and other healthcare concepts.

### Purpose

- Standardizes clinical information.
- Reduces confusion between medical terms.
- Supports healthcare data exchange.
- Helps healthcare providers maintain consistent patient records.

### Code Examples

| Code | Description |
|---|---|
| 44054006 | Type 2 diabetes mellitus |
| 38341003 | Hypertension |
| 195967001 | Asthma |
| 386661006 | Fever |
| 49727002 | Cough |

### Concrete Example

Maya visits her doctor and is diagnosed with type 2 diabetes. The doctor records SNOMED CT code 44054006 in her electronic health record.

### Usage in FHIR

SNOMED CT can be used in resources such as:

- Condition
- Procedure
- Observation
- AllergyIntolerance

FHIR Code System: http://snomed.info/sct

### Reference

https://browser.ihtsdotools.org/

https://www.snomed.org/

## 2. RxNorm

### Definition

RxNorm is a standardized terminology for clinical medications developed by the United States National Library of Medicine.

Each medication concept has a unique identifier called an RxCUI.

### Purpose

- Standardizes medication names.
- Identifies medication ingredients, strengths and dosage forms.
- Supports electronic prescriptions.
- Helps different healthcare systems exchange medication information.

### Code Examples

| RxCUI | Description |
|---|---|
| 6809 | Metformin |
| 161 | Acetaminophen |
| 5640 | Ibuprofen |
| 29046 | Lisinopril |
| 861007 | Metformin hydrochloride 500 mg oral tablet |

### Concrete Example

Maya's doctor prescribes metformin hydrochloride 500 mg oral tablets to manage her diabetes. The prescription contains RxNorm code 861007.

### Usage in FHIR

RxNorm can be used in resources such as:

- Medication
- MedicationRequest
- MedicationStatement
- MedicationDispense
- MedicationAdministration

FHIR Code System: http://www.nlm.nih.gov/research/umls/rxnorm

### Reference

https://rxnav.nlm.nih.gov/

https://www.nlm.nih.gov/research/umls/rxnorm/

## 3. LOINC

### Definition

LOINC stands for Logical Observation Identifiers Names and Codes.

It is a standardized coding system used to identify laboratory tests, clinical measurements, observations and certain clinical documents.

### Purpose

- Standardizes laboratory test names.
- Supports exchange of diagnostic information.
- Helps compare test results across hospitals.
- Improves consistency in clinical observations.

### Code Examples

| Code | Description |
|---|---|
| 4548-4 | Hemoglobin A1c |
| 8480-6 | Systolic blood pressure |
| 8462-4 | Diastolic blood pressure |
| 8867-4 | Heart rate |
| 8310-5 | Body temperature |
| 29463-7 | Body weight |

### Concrete Example

Maya undergoes an HbA1c test to monitor her diabetes. The laboratory identifies the test using LOINC code 4548-4 and records a result of 7.2%.

### Usage in FHIR

LOINC can be used in resources such as:

- Observation
- DiagnosticReport
- ServiceRequest
- DocumentReference

FHIR Code System: http://loinc.org

### Reference

https://loinc.org/

https://loinc.org/search/

https://loinc.org/videos/

## 4. Comparison of Coding Systems

| Feature | SNOMED CT | RxNorm | LOINC |
|---|---|---|---|
| Primary purpose | Clinical terminology | Medication terminology | Tests and observations |
| Example | Type 2 diabetes | Metformin 500 mg tablet | HbA1c test |
| Example code | 44054006 | 861007 | 4548-4 |
| Example FHIR resource | Condition | MedicationRequest | Observation |

## 5. Combined Healthcare Scenario

Maya visits a hospital for a diabetes checkup.

1. The doctor records type 2 diabetes using SNOMED CT code 44054006.
2. The laboratory performs an HbA1c test using LOINC code 4548-4.
3. The laboratory records an HbA1c result of 7.2%.
4. The doctor prescribes metformin hydrochloride 500 mg oral tablets using RxNorm code 861007.
5. The information is represented using FHIR Condition, Observation and MedicationRequest resources.
6. These resources reference the same Patient resource.

## 6. Video Learning Resources

SNOMED CT:
https://www.youtube.com/results?search_query=SNOMED+CT+introduction

RxNorm:
https://www.youtube.com/results?search_query=RxNorm+terminology+tutorial

LOINC:
https://www.youtube.com/results?search_query=LOINC+codes+explained

## Conclusion

SNOMED CT, RxNorm and LOINC support healthcare interoperability by providing standardized codes for clinical information, medications and laboratory observations.

FHIR provides a standardized structure for exchanging healthcare information, while these terminology systems help ensure that the exchanged information has a consistent meaning.
