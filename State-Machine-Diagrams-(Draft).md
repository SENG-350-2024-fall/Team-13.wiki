# Doctor
```
@startuml
[*] --> NotLoggedIn

state NotLoggedIn {
  [*] --> LoginPrompt
  LoginPrompt --> AuthenticatingCredentials : Enter Credentials
  AuthenticatingCredentials --> LoginPrompt : Invalid Credentials
}

state LoggedIn {
  [*] --> Dashboard
  
  Dashboard --> ReviewTriageResults : Select Patient
  Dashboard --> PrescribeMedication : Select Patient
  Dashboard --> OrderLabTests : Select Patient
  Dashboard --> ProvideMedicalAdvice : Select Patient
  
  ReviewTriageResults --> ConfirmResults : Review Complete
  ConfirmResults --> Dashboard : Results Confirmed
  
  PrescribeMedication --> Dashboard : Prescription Completed
  
  OrderLabTests --> Dashboard : Tests Ordered
  
  ProvideMedicalAdvice --> Dashboard : Advice Provided
}

NotLoggedIn --> LoggedIn : Successful Login
LoggedIn --> NotLoggedIn : Logout

@enduml
```
![Doctor](https://github.com/user-attachments/assets/478457cb-2d00-4c41-badd-6eb5a5794857)

# Pharmacist
```
@startuml
[*] --> NotLoggedIn

state NotLoggedIn {
  [*] --> LoginPrompt
  LoginPrompt --> AuthenticatingCredentials : Enter Credentials
  AuthenticatingCredentials --> LoginPrompt : Invalid Credentials
}

NotLoggedIn --> LoggedIn : Successful Login

state LoggedIn {
  [*] --> Dashboard

  state PrescriptionManagement {
    [*] --> WaitingForPrescription
    WaitingForPrescription --> ReviewingPrescription : New Prescription/Recommendation
    ReviewingPrescription --> PreparingMedication : Approve Prescription
    ReviewingPrescription --> QueryingPrescriber : Need Clarification
    QueryingPrescriber --> ReviewingPrescription : Received Clarification
    PreparingMedication --> MedicationReady : Medication Prepared
  }

  state PatientInteraction {
    [*] --> ProvidingWaitTime
    ProvidingWaitTime --> PreparingMedication : Begin Preparation
    MedicationReady --> NotifyingPatient : Medication Ready
  }

  state Prescribing {
    [*] --> SelectingMedication
    SelectingMedication --> EnteringDosage : Medication Selected
    EnteringDosage --> UpdatingPatientRecords : Dosage Entered
  }

  Dashboard --> PrescriptionManagement : Access Prescriptions
  Dashboard --> PatientInteraction : Patient Inquiry
  Dashboard --> Prescribing : Prescribe OTC Medication
}

LoggedIn --> NotLoggedIn : Logout

@enduml
```

![Pharmacist](https://github.com/user-attachments/assets/e1daaca4-1cc2-49b3-b0f7-a4a06de65f86)

