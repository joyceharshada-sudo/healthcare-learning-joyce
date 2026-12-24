\# Day 2 Assignment — Joyce Harshada Muthyala



\## Environment and Synthea Evidence



\- Operating system: Windows

\- Java version: OpenJDK 17.0.21.1

\- Java compiler: javac 17.0.21.1

\- Git revision: Could not retrieve using Git because the Git command was not recognized.

\- Synthea version identifier: 0857400, obtained from the generated FHIR Patient resource.

\- Population seed: 20261222

\- Requested population: 8



\### Synthea Command



java -jar synthea-with-dependencies.jar -s 20261222 -p 8 --exporter.fhir.export=true --exporter.ccda.export=true --exporter.baseDirectory=output-day10



\### Selected Patient Files



FHIR filename:

George991\_Lakin515\_932b67e5-3f09-46ba-0c25-cc1e15d3908d.json



C-CDA filename:

George991\_Lakin515\_932b67e5-3f09-46ba-0c25-cc1e15d3908d.xml



\### Matching Patient Evidence



\- Patient name: George991 Lakin515

\- Patient ID: 932b67e5-3f09-46ba-0c25-cc1e15d3908d

\- Gender: Female

\- Date of birth: 1944-11-20

\- FHIR Bundle type: transaction



The patient ID, name, gender and date of birth match in both the FHIR JSON and C-CDA XML files.



FHIR evidence: Bundle.entry\[0].resource.id



C-CDA evidence: ClinicalDocument/recordTarget/patientRole/id/@extension



All patient information used in this assignment is synthetic.



\## Java Evidence Inspector



The RecordInspector.java program was compiled and executed successfully.



Compilation command:



javac RecordInspector.java



Execution command:



java RecordInspector "output-day10\\fhir\\George991\_Lakin515\_932b67e5-3f09-46ba-0c25-cc1e15d3908d.json" "output-day10\\ccda\\George991\_Lakin515\_932b67e5-3f09-46ba-0c25-cc1e15d3908d.xml"



\### FHIR Resource Type Counts



| Resource Type | Count |

|---|---:|

| Bundle | 1 |

| CarePlan | 1 |

| CareTeam | 1 |

| Claim | 29 |

| Condition | 30 |

| Coverage | 29 |

| Device | 3 |

| DiagnosticReport | 70 |

| DocumentReference | 28 |

| Encounter | 28 |

| ExplanationOfBenefit | 29 |

| ImagingStudy | 1 |

| Immunization | 13 |

| Medication | 1 |

| MedicationAdministration | 1 |

| MedicationRequest | 1 |

| Observation | 249 |

| Patient | 1 |

| Procedure | 133 |

| Provenance | 1 |

| ServiceRequest | 29 |

| SupplyDelivery | 30 |

| Total resource type occurrences | 709 |



\### C-CDA Section Titles



Total sections: 11



1\. Allergies

2\. Medications

3\. Diagnostic Results

4\. Problems

5\. Surgeries

6\. Encounters

7\. Vital Signs

8\. Immunizations

9\. Plan of Care

10\. Social History

11\. Functional Status



\### Inspector Limitation



The Java inspector performs text-based resource counting, which includes contained resources, and does not perform complete FHIR conformance validation.



\## MCQ Answers



| Q | Choice | One-sentence reason | Evidence |

|---|---|---|---|

| 1 | B | Medical record numbers, member IDs and subscriber IDs serve different identification purposes and should not be treated as interchangeable. | Conceptual |

| 2 | B | ServiceRequest represents an order, while Procedure, Observation and DiagnosticReport can represent performed care and results. | Conceptual |

| 3 | A | Organization represents an organization, Location represents a physical site, Practitioner represents a clinician and PractitionerRole describes the clinician's role. | Conceptual |

| 4 | B | Document location, patient matching and authorized access must be verified before retrieving clinical information. | Conceptual |

| 5 | C | Clearinghouse acceptance confirms technical processing but does not guarantee payer adjudication or payment. | Conceptual |

| 6 | D | The adjudication category must be checked before determining what a financial amount represents. | Conceptual |

| 7 | B | Insurance eligibility does not automatically guarantee authorization or payment for a service. | Conceptual |

| 8 | C | FHIR and C-CDA support clinical information exchange, while X12 837 is used for healthcare claims. | Conceptual |

| 9 | C | Ambiguous patient matching should be stopped and reconciled before associating clinical records. | Conceptual |

| 10 | B | MedicationRequest represents a medication order and does not independently prove that medication was administered. | Conceptual |

| 11 | B | A FHIR reference may resolve outside the Bundle, so the expected reference and bundling requirements must be checked. | Conceptual |

| 12 | A | C-CDA presents clinical information in document form, while FHIR Observation represents structured clinical measurements. | Conceptual |

| 13 | C | HTTP 200 indicates technical success but does not guarantee correct patient matching or successful clinical interoperability. | Conceptual |

| 14 | B | Legal requirements depend on applicable government regulations, adopted standards and their scope. | Conceptual |

| 15 | B | The selected FHIR record contains a Patient, Encounters and several other clinical resource types. | Patient=1, Encounter=28, Observation=249, Condition=30; Bundle.entry\[0].resource.resourceType and Bundle.entry\[1].resource.resourceType. |

| 16 | A | The selected Encounter contains a patient reference and start and end timestamps. | Bundle.entry\[1].resource.id, subject.reference and period; details below. |

| 17 | A | The record contains ServiceRequest and performed-care or result resources, but their presence alone does not prove that a particular order was fulfilled. | ServiceRequest=29, Procedure=133, Observation=249, DiagnosticReport=70, ImagingStudy=1. |

| 18 | A | The C-CDA document contains clinical headings and structured entries, but headings alone do not guarantee complete clinical information. | Medications and Diagnostic Results sections contain entry elements. |

| 19 | B | MedicationAdministration can document an administration event, while MedicationRequest alone represents an order rather than consumption. | MedicationRequest=1, MedicationAdministration=1, MedicationStatement=0. |

| 20 | C | Claims, coverage and EOB records are synthetic administrative representations and do not establish real payer decisions. | Claim=29, ExplanationOfBenefit=29, Coverage=29; Claim.status=active and Claim.total.value=136.80 USD. |



\## Additional Evidence for Q15–Q20



\### Q15 — Clinical Resource Inventory



The FHIR Bundle contains one Patient resource, 28 Encounter resources, 249 Observation resources and other clinical resources.



JSON paths:



\- Bundle.entry\[0].resource.resourceType = Patient

\- Bundle.entry\[1].resource.resourceType = Encounter



\### Q16 — Encounter Evidence



Encounter ID:

932b67e5-3f09-46ba-b0ac-35aafda5c052



Patient reference:

urn:uuid:932b67e5-3f09-46ba-0c25-cc1e15d3908d



Encounter status: finished



Period start:

1963-01-14T05:25:51-05:00



Period end:

1963-01-14T06:12:55-05:00



The Encounter subject reference matches the selected Patient resource.



\### Q17 — Orders and Performed Care



\- ServiceRequest: 29

\- Procedure: 133

\- Observation: 249

\- DiagnosticReport: 70

\- ImagingStudy: 1



The ServiceRequest occurrences are contained resources inside ExplanationOfBenefit resources.



The presence of request and result resources does not establish that a specific request was fulfilled without tracing the relevant references.



\### Q18 — C-CDA Structured Entries



The Medications section contains an entry with a substanceAdministration element.



Medication: sodium fluoride 0.0272 MG/MG Oral Gel



RxNorm code: 1535362



The Diagnostic Results section contains entry, organizer and observation elements.



Example: Basic metabolic panel - Blood



LOINC code: 51990-0



The Allergies section has a heading and narrative text but no structured entry, demonstrating that section presence alone does not guarantee structured clinical data.



\### Q19 — Medication Evidence



\- MedicationRequest: 1

\- MedicationAdministration: 1

\- MedicationStatement: 0

\- Medication: 1



A medication order does not independently prove that a patient consumed the medication.



\### Q20 — Claim and Payer Evidence



\- Claim: 29

\- ExplanationOfBenefit: 29

\- Coverage: 29



The Coverage resources are contained within ExplanationOfBenefit resources.



Example from the first Claim and its associated ExplanationOfBenefit:



\- Claim status: active

\- Claim type: professional

\- Insurance: Medicaid

\- Claim total: 136.80 USD

\- EOB outcome: complete

\- Submitted charge: 136.80 USD

\- Allowed charge: 136.80 USD

\- Provider payment amount: approximately 109.44 USD

\- Beneficiary coinsurance amount: approximately 27.36 USD



These values represent simulated financial information and do not establish that a real insurance payment occurred.



\## One Real-World Issue Discovered



An integration engineer could incorrectly assume that the total amount in an ExplanationOfBenefit resource represents the patient's out-of-pocket expense. The adjudication categories must be inspected to distinguish submitted charges, allowed charges, provider payments and patient coinsurance.



\## Conclusion



This assignment helped me understand the differences between FHIR and C-CDA, patient matching, clinical resources, medication orders, performed services and insurance claims. I successfully generated synthetic patient records and used a Java program to inspect both healthcare data formats.

