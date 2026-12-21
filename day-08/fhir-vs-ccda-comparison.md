# Day 08 - FHIR vs C-CDA Comparison

## Objective

To understand the differences between FHIR JSON and C-CDA XML by analyzing the same synthetic patient generated using Synthea.

## Patient Information

- Patient Name: Verlie371 Pat3 Kutch271
- Age: 79 years
- Gender: Female
- Date of Birth: April 22, 1947
- Location: Barnstable, Massachusetts
- Patient UUID: 9570b332-41a2-9c83-847d-4a257efbbfd9
- Data Source: Synthea
- Data Type: Synthetic patient data

## 1. Resource and Section Comparison

| Clinical Information | FHIR JSON | C-CDA XML |
|---|---:|---:|
| Patient | 1 | 1 |
| Allergies | 2 | 2 |
| Conditions / Problems | 47 | 47 |
| Medication Requests / Entries | 20 | 20 |
| Encounters | 51 | 51 |
| Procedures / Surgeries Section | 200 | 200 |
| Immunizations | 13 | 13 |
| Diagnostic Reports / Results Entries | 198 | 147 |

FHIR also contains 1,005 Observation resources.
C-CDA organizes observations within clinical sections.

## 2. Structural Differences

| Feature | FHIR | C-CDA |
|---|---|---|
| Full Form | Fast Healthcare Interoperability Resources | Consolidated Clinical Document Architecture |
| File Format Used | JSON | XML |
| Architecture | Resource-based | Document-based |
| Root Element | Bundle | ClinicalDocument |
| Patient Information | Patient resource | recordTarget |
| Medical Conditions | Condition resource | Problems section |
| Allergies | AllergyIntolerance resource | Allergies section |
| Medications | MedicationRequest resource | Medications section |
| Laboratory Results | Observation and DiagnosticReport | Diagnostic Results section |
| Data Exchange | Supports REST APIs and other methods | Clinical document exchange |
| Data Retrieval | Individual resources or bundles | Clinical documents |

## 3. Allergy Comparison

Both files contain the following allergy-related records:

- Allergic disposition
- Penicillin V allergy

Terminology codes:

- SNOMED CT: 609328004 - Allergic disposition
- RxNorm: 7984 - Penicillin V

The C-CDA file also records mild skin reactions,
including wheals and skin eruptions.

FHIR represents allergies using AllergyIntolerance
resources, while C-CDA stores them within the
Allergies and Adverse Reactions section.

## 4. Medical Conditions

Examples of conditions recorded in the patient's
medical history include:

- Obesity
- Prediabetes
- Anemia
- Sleep disorder
- Sleep apnea

FHIR represents these using Condition resources.
C-CDA represents them within the Problems section.

## 5. Medication Comparison

Examples of medications recorded in both files:

- Hydrocortisone topical cream
- Meperidine
- Naproxen
- Clopidogrel
- Simvastatin
- Metoprolol
- Nitroglycerin

FHIR uses MedicationRequest resources to represent
medication orders.

C-CDA uses medication activity entries within the
Medications section.

## 6. Healthcare Terminology

Both standards use standardized healthcare codes.

- SNOMED CT: Clinical conditions and procedures
- RxNorm: Medications
- LOINC: Laboratory tests and clinical observations

FHIR commonly identifies coding systems using URIs.

C-CDA commonly identifies coding systems using OIDs.

Example:

SNOMED CT in FHIR:
http://snomed.info/sct

SNOMED CT in C-CDA:
2.16.840.1.113883.6.96

## 7. Additional Observations

FHIR contains additional resource types, including:

- Claim
- ExplanationOfBenefit
- ImagingStudy
- Device
- CarePlan
- CareTeam
- DocumentReference
- Provenance

The C-CDA document focuses on organizing clinical
information into a patient summary.

The diagnostic report counts differ because the two
exports organize and represent information differently.
The counts do not establish a one-to-one mapping.

## 8. Practical Healthcare Applications

FHIR:

- Mobile healthcare applications
- Patient portals
- REST API integrations
- Individual patient data retrieval
- Electronic health record integrations

C-CDA:

- Clinical summaries
- Continuity of care documents
- Patient referrals
- Medical history exchange
- Clinical document sharing between hospitals

## Conclusion

Both FHIR and C-CDA support healthcare interoperability.

FHIR provides a modular, resource-based approach
that supports flexible data exchange through APIs.

C-CDA provides a structured, document-based approach
for exchanging clinical information.

By analyzing the same synthetic patient in both
formats, I understood how healthcare information
can be represented using different interoperability
standards.

## References

- https://hl7.org/fhir/R4/
- https://hl7.org/fhir/R4/http.html
- https://github.com/synthetichealth/synthea

## Source Files

- Synthea-generated FHIR JSON patient record
- Synthea-generated C-CDA R2.1 XML patient record

Note: All patient information used in this assignment
is synthetic and generated for educational purposes.
