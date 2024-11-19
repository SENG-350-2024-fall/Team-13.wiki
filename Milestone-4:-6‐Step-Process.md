# Architecture Review Document

## Purpose of Review
This review aims to validate that our site, "Mister ED," is satisfactory, supports virtual triage, patient information, and doctor appointments, and is usable by Doctors, Patients, Nurses, Receptionists, and Pharmacists.

### Questions:
* Does the architecture adequately address accessibility for patients of varying technical literacy?
* Are security measures in place to protect private health data?
* Does the architecture support its stack holders (Doctors, Patients, Nurses, Receptionists, and Pharmacists)?
## Subject of Review
We are going to concentrate our review mainly on the following artifacts:
* Use cases are all created and logical
* Triage is supported
* Patients can access their data
* Doctors approve appointments
* Receptionists book appointments
* All actors can view the data necessary to their job and only the data necessary to their job


## Question Set
We will use the following questions to asses our design:
* Have all relevant stakeholders (patients, doctors, nurses, pharmacists, receptionist) been identified?
* Does the documentation explicitly address their key concerns (e.g., usability for patients)?
* Does the deployment view illustrate scalability under load spikes?
* Are all critical workflows, such as patient registration, triage results, and data upload, fully documented?
* Are failure recovery and redundancy mechanisms specified?
* Are encryption and authentication mechanisms compliant with legal and ethical standards?
* Is data storage and transmission in line with HIPAA or GDPR?
* Are architectural tactics used appropriately?
* Does the design include the correct use of design patterns?


## Review Plan

## Review Results

## Analysis of Results