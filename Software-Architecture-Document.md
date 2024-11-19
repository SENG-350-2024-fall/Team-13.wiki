# ICU 360 Software Architecture Document

## Documentation Roadmap and Overview

### Purpose and Scope of SAD

### How SAD is Organized

### How a View is Documented

## Architecture Background

### Problem Overview

#### System Overview

#### Context

#### Driving Requirements

### Solution Overview

#### Architectural Approaches

#### Analysis Results

#### Mapping Requirements to Architecture

## Views

### Logical View

#### Primary Presentation

Below is the logical view of the Mister ED system. This diagram illustrates the functional modules and their interactions:

![image](https://github.com/user-attachments/assets/5f3b43a9-9d85-4e92-8509-d0a847b1948c)


#### Element Catalogue
| **Element**                | **Description**                                                |
|----------------------------|---------------------------------------------------------------|
| Authentication Module      | Handles login and role verification                           |
| Role Management Module     | Access control and changes to GUI based on user               |
| Prescription Management Module | Ensures secure assignment of prescriptions                |
| Communication Module       | Allows specified roles to communicate with each other         |


#### Variability Guide

User interface:
- Patients can only see medical information pertaining to them
- Receptionists are only able to see triage results and queue data
- Doctors can see medical information pertaining to each of their patients
- Nurses can only see triage information and immediately relevant information pertaining to patients undergoing triage
- Pharmacists can see doctor recommendations and information about patients requiring prescriptions

Access control:
- Patients are only able to send and receive information to and from the medical staff. They are unable to make any changes to existing stored data.
- Receptionists are able to schedule appointments based and add patients to a queue
- Doctors are able to change all patient data and prescription data and submit recommendations for other staff
- Nurses are able to change triage status
- Pharmacists are able to provide prescriptions and confirm prescription orders, fills, and refills

### Process View

#### Primary Presentation

Below is the process view of the Mister ED system. This sequence diagram illustrates the functional modules and their interactions:

![systemsequence](https://github.com/user-attachments/assets/28544693-d117-4abd-8cc4-b6c49f866ea9)

#### Element Catalogue

| **Module**                  | **Description**                                                                                   |
|-----------------------------|---------------------------------------------------------------------------------------------------|
| User                     | The individual interacting with the system, such as a Patient, Receptionist, Doctor, Nurse, or Pharmacist. |
| System                   | The main system that handles user authentication, data access control, and responds to user actions. |
| Patient Dashboard        | Displays medical information, but with view-only access. Patients can send messages to medical staff. |
| Receptionist Dashboard  | Allows the receptionist to schedule appointments and add patients to the queue.                    |
| Doctor Dashboard         | Displays patient medical data and allows the doctor to modify patient records and prescriptions, and submit recommendations. |
| Nurse Dashboard          | Displays triage-related information and allows the nurse to update triage status.                  |
| Pharmacist Dashboard     | Displays prescriptions and allows the pharmacist to add new prescriptions and confirm fills or refills. |
| Medical Staff Communication | Facilitates communication between patients and medical staff by sending messages.             |
| Appointment Scheduling   | Manages the scheduling of appointments by receptionists, storing them in the system.               |
| Patient Queue Management | Allows receptionists to manage the queue and add patients to it.                                  |
| Prescription Management  | Handles the management of prescriptions, including modifications and confirmations by doctors and pharmacists. |
| Triage Management        | Handles triage status updates by nurses for patients undergoing triage.                           |
| Logout Process           | The system handles user logout and returns the user to the login page.                           |


#### Variability Guide

### Related Views

Logical View is the parent view of Process View

#### Primary Presentation

#### Element Catalogue

#### Variability Guide

## Mapping Between Views

## Referenced Materials

## Glossary and Acronyms