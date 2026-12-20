# Day 08 - Detailed FHIR Resources

## Assignment Objective

To understand five FHIR R4 resources in detail, including their purpose, structure, cardinality, data types, references and practical healthcare applications.

## 1. AllergyIntolerance

### Definition
Records the risk of an allergic or intolerance reaction to a substance.

### Concrete Example
Maya develops a skin rash after taking penicillin. Her doctor records the allergy to prevent future exposure.

### Important Fields
- clinicalStatus: Current status of the allergy.
- verificationStatus: Confirmation status.
- category: Food, medication, environment or biologic.
- criticality: Potential risk of future harm.
- code: Substance or allergy concept.
- patient: Reference to the patient.
- reaction: Details of previous allergic reactions.

### Reference
https://hl7.org/fhir/R4/allergyintolerance.html

## 2. DiagnosticReport

### Definition
Represents the findings and interpretation of diagnostic tests.

### Concrete Example
A laboratory provides a blood test report containing hemoglobin, glucose and platelet results.

### Important Fields
- status: Status of the report.
- code: Type of diagnostic report.
- subject: Patient reference.
- encounter: Associated hospital visit.
- effectiveDateTime: Clinically relevant date.
- result: References to individual observations.
- conclusion: Interpretation of the findings.

### Reference
https://hl7.org/fhir/R4/diagnosticreport.html

## 3. Procedure

### Definition
Records a medical procedure performed on a patient.

### Concrete Example
A surgeon performs knee replacement surgery and records the procedure in the patient's medical history.

### Important Fields
- status: Status of the procedure.
- code: Type of procedure.
- subject: Patient reference.
- performedDateTime: Date of the procedure.
- performer: Healthcare professional involved.
- outcome: Result of the procedure.

### Reference
https://hl7.org/fhir/R4/procedure.html

## 4. Immunization

### Definition
Records vaccination events.

### Concrete Example
Maya receives an influenza vaccine during her annual health checkup.

### Important Fields
- status: Vaccination status.
- vaccineCode: Type of vaccine.
- patient: Patient reference.
- occurrenceDateTime: Vaccination date.
- lotNumber: Vaccine batch number.
- doseQuantity: Amount administered.
- performer: Person administering the vaccine.

### Reference
https://hl7.org/fhir/R4/immunization.html

## 5. CarePlan

### Definition
Describes planned healthcare activities for a patient.

### Concrete Example
A doctor creates a diabetes management plan that includes dietary changes, exercise, medication and regular blood glucose monitoring.

### Important Fields
- status: Current status of the care plan.
- intent: Purpose of the plan.
- subject: Patient reference.
- period: Duration of the plan.
- goal: References to healthcare goals.
- activity: Planned healthcare activities.
- addresses: Conditions addressed by the plan.

### Reference
https://hl7.org/fhir/R4/careplan.html
