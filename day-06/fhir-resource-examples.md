# Day 06 - FHIR Resources and Concrete Examples

## Assignment Objective

To understand the first 50 FHIR R4 resources and their practical applications in healthcare through simple real-world scenarios.

## Reference

https://hl7.org/fhir/R4/resourcelist.html

## FHIR Resources and Examples

### 1. Account
A hospital creates a billing account for Maya's three-day hospital stay to track her medical expenses.

### 2. ActivityDefinition
A hospital defines a reusable instruction for nurses to measure a patient's blood pressure.

### 3. AdverseEvent
A patient develops a skin rash after receiving a vaccine, and the nurse records the adverse event.

### 4. AllergyIntolerance
Maya informs her doctor that she is allergic to penicillin, and the doctor records the allergy.

### 5. Appointment
Maya books an appointment with a cardiologist on Tuesday at 10 AM.

### 6. AppointmentResponse
The cardiologist accepts Maya's appointment request.

### 7. AuditEvent
The hospital system records that a nurse accessed Maya's medical record at 10 AM.

### 8. Basic
A hospital stores a custom patient-support record that does not fit an existing FHIR resource type.

### 9. Binary
A hospital stores Maya's discharge summary as a PDF file.

### 10. BiologicallyDerivedProduct
A blood bank records a donated unit of red blood cells available for transfusion.

### 11. BodyStructure
A dermatologist records the location of a skin lesion on Maya's left forearm.

### 12. Bundle
A FHIR server returns three blood pressure records together in a single search response.

### 13. CapabilityStatement
A hospital's FHIR server declares that applications can read and search patient records.

### 14. CarePlan
A doctor creates a diabetes management plan that includes glucose monitoring and regular follow-up visits.

### 15. CareTeam
A doctor, nurse, dietitian and endocrinologist work together to manage Maya's diabetes.

### 16. CatalogEntry
A hospital adds a blood glucose test to its laboratory service catalog.

### 17. ChargeItem
A hospital records a billable charge for a CT scan performed on Maya.

### 18. ChargeItemDefinition
A hospital defines reusable pricing rules for MRI scans.

### 19. Claim
A hospital submits a $500 medical claim to Maya's insurance company for an outpatient procedure.

### 20. ClaimResponse
The insurance company processes the claim and determines that $400 is payable.

### 21. ClinicalImpression
After examining a patient with fever and cough, a doctor records an initial assessment of suspected pneumonia.

### 22. CodeSystem
A hospital defines internal codes for routine checkups, emergency visits and follow-up consultations.

### 23. Communication
A nurse sends Maya a secure message informing her that her laboratory results are available.

### 24. CommunicationRequest
A clinic requests its messaging system to send Maya an appointment reminder.

### 25. CompartmentDefinition
A FHIR server defines how observations, encounters and other records are associated with a particular patient's compartment.

### 26. Composition
A doctor prepares a discharge document organized into diagnosis, treatment, medications and follow-up sections.

### 27. ConceptMap
A hospital maps its internal blood glucose test code to the corresponding LOINC code.

### 28. Condition
A doctor diagnoses Maya with type 2 diabetes and records it in her medical history.

### 29. Consent
Maya gives permission for her hospital to share her medical records with another healthcare provider.

### 30. Contract
A hospital and an insurance company sign an agreement defining healthcare data-sharing terms.

### 31. Coverage
Maya's medical record contains her active health insurance policy and membership number.

### 32. CoverageEligibilityRequest
A hospital asks Maya's insurance company whether her policy covers an MRI scan.

### 33. CoverageEligibilityResponse
The insurance company confirms that MRI scans are a covered benefit under Maya's active policy.

### 34. DetectedIssue
A hospital system detects a potential interaction between two medications prescribed to Maya.

### 35. Device
A hospital records the serial number of an insulin pump assigned to Maya.

### 36. DeviceDefinition
A manufacturer provides the model number and technical specifications of an ECG monitor.

### 37. DeviceMetric
A hospital records a pulse oximeter's oxygen saturation measurement capability and its measurement unit.

### 38. DeviceRequest
A doctor orders a home oxygen concentrator for a patient with breathing difficulties.

### 39. DeviceUseStatement
Maya reports that she uses a blood glucose monitoring device at home every morning.

### 40. DiagnosticReport
A laboratory issues a complete blood count report containing hemoglobin, white blood cell and platelet results.

### 41. DocumentManifest
A hospital creates a list of clinical documents being transferred to another hospital, including laboratory reports and discharge summaries.

### 42. DocumentReference
A hospital records the location and metadata of Maya's C-CDA discharge summary so another provider can retrieve it.

### 43. EffectEvidenceSynthesis
Researchers summarize findings from multiple studies estimating how much a diabetes treatment reduces blood glucose levels.

### 44. Encounter
Maya visits her doctor for a diabetes follow-up, and the hospital records the actual consultation.

### 45. Endpoint
A hospital publishes its FHIR API address so authorized healthcare applications can connect to its system.

### 46. EnrollmentRequest
Maya submits a request to enroll in a new health insurance plan.

### 47. EnrollmentResponse
The insurance company confirms that Maya's enrollment request has been accepted.

### 48. EpisodeOfCare
A hospital tracks a patient's pregnancy care from her first prenatal visit through delivery and follow-up.

### 49. EventDefinition
A hospital defines the arrival of a new laboratory result as an event that can trigger a clinical review workflow.

### 50. Evidence
A research team records evidence comparing the effects of two diabetes treatments on blood glucose control.

## Conclusion

FHIR resources represent different types of healthcare information in a standardized format. These examples demonstrate how FHIR can support clinical care, patient management, insurance, billing, research and healthcare interoperability.

All patient scenarios in this assignment are fictional and intended for educational purposes.
