# Day 08 - Synthea Patient Analysis

## 1. Assignment Objective

Generate 15 fictional patients using Synthea in FHIR R4 JSON and C-CDA XML formats, select one patient, and investigate their medical history and resource relationships.

## 2. Patient Selection

- Patient Name: Verlie371 Pat3 Kutch271
- Age: 79 years
- Gender: Female
- Date of Birth: 1947-04-22
- Location: Barnstable, Massachusetts
- Marital Status: Married
- Data Source: Synthea
- Bundle Type: Transaction

Patient ID:
9570b332-41a2-9c83-847d-4a257efbbfd9

I selected this patient because her record contains multiple encounters, diagnoses, laboratory observations, procedures and medication requests.

## 3. FHIR Bundle Analysis

The Bundle contains 1,898 top-level resource entries across 20 resource types.

| Resource Type | Count |
|---|---:|
| Patient | 1 |
| Encounter | 51 |
| Condition | 47 |
| Observation | 1005 |
| Procedure | 200 |
| DiagnosticReport | 198 |
| MedicationRequest | 20 |
| Medication | 11 |
| MedicationAdministration | 11 |
| AllergyIntolerance | 2 |
| Immunization | 13 |
| Claim | 71 |
| ExplanationOfBenefit | 71 |
| DocumentReference | 51 |
| ImagingStudy | 16 |
| Device | 13 |
| SupplyDelivery | 104 |
| CareTeam | 6 |
| CarePlan | 6 |
| Provenance | 1 |
| Total | 1898 |

Nested contained resources are excluded from these counts.

## 4. FHIR Resource Relationships

### Patient

Stores demographic information such as name, gender, date of birth and identifiers.

### Encounter

Represents interactions between the patient and healthcare providers.

The Encounter.subject.reference field connects an encounter to the Patient resource.

### Condition

Stores diagnoses, clinical problems and other health-related findings.

The Condition.subject.reference connects to the patient.

The Condition.encounter.reference connects to the associated encounter.

### Observation

Stores clinical measurements, laboratory results and other findings.

Observation.subject.reference identifies the patient.

Observation.encounter.reference identifies the associated encounter.

### MedicationRequest

Stores medication orders and prescriptions.

MedicationRequest.subject.reference identifies the patient.

MedicationRequest.encounter.reference identifies the associated encounter.

## 5. Reference Tracing with JSON Evidence

Patient fullUrl:
urn:uuid:9570b332-41a2-9c83-847d-4a257efbbfd9

Example Encounter ID:
9570b332-41a2-9c83-768d-6b8c37f38b83

Example Condition ID:
9570b332-41a2-9c83-1586-375e1b3800b2

The Condition references both the Patient and the Encounter listed above.

This demonstrates how separate FHIR resources are connected using UUID references.

## 6. Chronological Medical History

| Date | Medical Event |
|---|---|
| 1947-04-22 | Patient birth |
| 1960-05-17 | Well-child visit |
| 1965-06-15 | General medical examination |
| 1971-01-26 | Hydrocortisone medication order |
| 1981-07-07 | Obesity |
| 1989-05-02 | Prediabetes and anemia |
| 1995-04-10 | Sleep disorder |
| 1995-05-03 | Sleep apnea |
| 2017-03-06 | Ankle fracture |
| 2018-07-15 | Concussion without loss of consciousness |
| 2020-09-01 | Gingivitis |
| 2020-09-15 | Dental caries |
| 2020-12-29 | Viral sinusitis |
| 2023-02-07 | Ankle fracture |
| 2023-09-19 | Ischemic heart disease |
| 2023-09-30 | Abnormal cardiac imaging findings |
| 2023-10-10 | History of coronary artery bypass grafting recorded |
| 2025-09-30 | Gingivitis |
| 2025-10-14 | Dental caries |
| 2026-10-20 | Lost dental filling |

The timeline contains selected events extracted from Patient.birthDate, Encounter.period.start, Condition.onsetDateTime and MedicationRequest.authoredOn.

Historical findings do not necessarily represent currently active conditions.

## 7. Healthcare Terminology Codes

### SNOMED CT

Used to represent clinical conditions, findings and procedures.

Example:
- Code: 160968000
- Description: Risk activity involvement
- Resource: Condition
- Recorded date: 1960-05-17

### LOINC

Used to identify laboratory tests and clinical observations.

Example:
- Code: 38265-5
- Description: DXA Radius and Ulna [T-score] Bone density
- Resource: Observation
- Date: 2017-03-06
- Recorded value: -0.21864 T-score

### RxNorm

Used to identify medications.

Example:
- Code: 106258
- Description: Hydrocortisone 10 MG/ML Topical Cream
- Resource: MedicationRequest
- Order date: 1971-01-26

## 8. FHIR and C-CDA Comparison

Pending examination of the corresponding C-CDA XML file.

## 9. Learning Outcomes

- Understanding the structure of a FHIR transaction Bundle.
- Counting different FHIR resource types.
- Understanding relationships between healthcare resources.
- Tracing patient and encounter references.
- Reconstructing a patient's chronological medical history.
- Identifying SNOMED CT, LOINC and RxNorm codes in clinical data.

## 10. Conclusion

Synthea generates realistic fictional healthcare records for learning and testing purposes.

FHIR represents healthcare information using structured resources that can be connected through references and exchanged between healthcare systems.

All patient information used in this assignment is synthetic.
