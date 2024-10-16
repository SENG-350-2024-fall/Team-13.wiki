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
  
  Dashboard --> PrescriptionManagement : Access Prescriptions
  Dashboard --> PatientNotification : Initiate Notification
  
  state PrescriptionManagement {
    [*] --> WaitingForPrescription
    WaitingForPrescription --> ViewingPrescription : New Prescription Notification
    ViewingPrescription --> PreparingMedication : Verify Prescription
    PreparingMedication --> MedicationReady : Medication Prepared
  }

  state PatientNotification {
    [*] --> ComposingNotification
    ComposingNotification --> SendingNotification : Notification Composed
    SendingNotification --> NotificationSent : Send Notification
  }
  
  MedicationReady --> PatientNotification : Initiate Notification
  NotificationSent --> Dashboard : Return to Dashboard
}

LoggedIn --> NotLoggedIn : Logout

@enduml
```

![Pharmacist](https://github.com/user-attachments/assets/6bc86d26-b440-4fdd-8fb5-69c8ffb3d0b0)
