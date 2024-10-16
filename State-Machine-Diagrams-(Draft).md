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
