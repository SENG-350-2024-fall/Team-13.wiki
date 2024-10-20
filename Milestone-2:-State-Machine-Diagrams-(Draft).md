# Doctor
This diagram shows all the different states the doctor goes through preforming different tasks such as log-in, triage management, treatment management, and appointment managment.
```
@startuml
[*] --> LoginPrompt

state LoginPrompt {
    [*] --> WaitingForCredentials
    WaitingForCredentials --> AuthenticatingCredentials : Enter Credentials
    AuthenticatingCredentials --> WaitingForCredentials : Invalid Credentials
}

state Dashboard {
    [*] --> ViewingPatientList
    ViewingPatientList --> PatientSelected : Select Patient
}

state TriageManagement {
    [*] --> ReviewingTriageResults
    ReviewingTriageResults --> EditingTriageResults : Need Changes
    EditingTriageResults --> ConfirmingTriageResults : Edits Complete
    ReviewingTriageResults --> ConfirmingTriageResults : No Changes Needed
    ConfirmingTriageResults --> TriageComplete : Results Confirmed
}

state TreatmentManagement {
    [*] --> AssessingPatient
    AssessingPatient --> OrderingLabTests : Tests Needed
    AssessingPatient --> ProvidingMedicalAdvice : Advice Needed
    AssessingPatient --> PrescribingMedication : Medication Needed
    
    OrderingLabTests --> ViewingLabResults : Test Results Ready
    ViewingLabResults --> AssessingPatient : Review Complete
    
    ProvidingMedicalAdvice --> AssessingPatient : Advice Given
    
    state PrescribingMedication {
        [*] --> WritingPrescription
        WritingPrescription --> SendingToPharmacist : Prescription Complete
        SendingToPharmacist --> PrescriptionComplete : Notification Sent
    }
}

state AppointmentManagement {
    [*] --> ViewingSchedule
    ViewingSchedule --> CheckingAvailability : New Appointment
    CheckingAvailability --> SchedulingAppointment : Slot Available
    SchedulingAppointment --> AppointmentComplete : Appointment Scheduled
}

LoginPrompt --> Dashboard : Successful Login

Dashboard --> TriageManagement : Review Triage
Dashboard --> TreatmentManagement : Treat Patient
Dashboard --> AppointmentManagement : Manage Appointments

TriageComplete --> Dashboard
PrescriptionComplete --> Dashboard
AppointmentComplete --> Dashboard

Dashboard --> LoginPrompt : Logout

@enduml
```
![Doctor](https://github.com/user-attachments/assets/6fd5852f-3618-43f0-9289-f99b54ec0e70)

# Pharmacist
This diagram shows the pharmacy system, which starts with **LoginPrompt**. After logging in successfully, the user sees the Dashboard where they can handle prescriptions, manage patients, or process medicine requests. In **PrescriptionManagement**, prescriptions are reviewed, clarified, prepared, and marked ready. **PatientInteraction** calculates wait times and notifies patients when their medication is ready. **OTCPrescribing** reviews patient history, selects medication, and prepares it. Once a task is complete, the user returns to the dashboard. User returns to **NotLoggedIn** after logging out.
```
@startuml
[*] --> LoginPrompt

state LoginPrompt {
    [*] --> WaitingForCredentials
    WaitingForCredentials --> AuthenticatingCredentials : Enter Credentials
    AuthenticatingCredentials --> WaitingForCredentials : Invalid Credentials
}

state Dashboard {
    [*] --> ViewingQueue
}

state PrescriptionManagement {
    [*] --> ReviewingPrescription
    ReviewingPrescription --> QueryingPrescriber : Need Clarification
    QueryingPrescriber --> ReviewingPrescription : Received Response
    ReviewingPrescription --> PreparingMedication : Approved
    PreparingMedication --> MedicationReady : Preparation Complete
}

state PatientInteraction {
    [*] --> CalculatingWaitTime
    CalculatingWaitTime --> NotifyingPatient : Medication Ready
    CalculatingWaitTime --> UpdateWaitTime : Status Changed
    UpdateWaitTime --> CalculatingWaitTime
}

state OTCPrescribing {
    [*] --> ReviewingPatientHistory
    ReviewingPatientHistory --> SelectingMedication
    SelectingMedication --> EnteringDosage
    EnteringDosage --> PreparingMedication
}

' Main Flow
LoginPrompt --> Dashboard : Successful Login
Dashboard --> LoginPrompt : Logout

' Dashboard Connections
Dashboard --> PrescriptionManagement : Handle Prescription
Dashboard --> PatientInteraction : Patient Request
Dashboard --> OTCPrescribing : OTC Medicine Request

' Return Flows
PrescriptionManagement --> Dashboard : Complete
PatientInteraction --> Dashboard : Complete
OTCPrescribing --> Dashboard : Complete

@enduml
```

![Pharmacist](https://github.com/user-attachments/assets/509025a5-c689-4d43-80d9-7a25905c1534)

# Nurse
This diagram shows the workflow for managing different emergency department tasks. Users will begin at the **LoginPrompt** page and will enter credentials. Once logged in, they will be in a **LoggedIn** state which will allow them to access the **Dashboard**. In **VirtualTriage**, users will interview patients, gather information such as symptoms, assess priority, and decide actions. **MonitoringED** reviews the waiting queue, coordinating with the receptionist to manage and adjust queues/priorities. **ManagingBeds** lets suers check bed availability, update bed status, and manage admissions. **PatientMonitoring** checks patients status, documenting observations, and consulting a doctor if needed. In **PreparingForConsultation**, users review patient records and update any information needed, such as updating missing records, and then user notifies the doctor when the patient is ready. User returns to **NotLoggedIn** after logging out.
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
  
  state VirtualTriage {
    [*] --> InterviewingPatient
    InterviewingPatient --> DocumentingSymptoms : Gather Information
    DocumentingSymptoms --> AssessingPriority : Complete Documentation
    AssessingPriority --> DecidingAction : Priority Assessed
  }
  
  state MonitoringED {
    [*] --> ReviewingWaitingQueue
    ReviewingWaitingQueue --> AdjustingPriorities : Queue Reviewed
    AdjustingPriorities --> CoordinatingWithReceptionist : Priorities Adjusted
  }
  
  state ManagingBeds {
    [*] --> CheckingBedAvailability
    CheckingBedAvailability --> UpdatingBedStatus : Bed Status Changed
    UpdatingBedStatus --> CoordinatingAdmissions : Status Updated
  }
  
  state PatientMonitoring {
    [*] --> CheckingPatientStatus
    CheckingPatientStatus --> DocumentingObservations : Patient Checked
    DocumentingObservations --> ConsultingDoctor : Complications Detected
    DocumentingObservations --> UpdatingRecords : No Complications
  }
  
  state PreparingForConsultation {
    [*] --> ReviewingPatientRecords
    ReviewingPatientRecords --> UpdatingMissingInfo : Information Missing
    UpdatingMissingInfo --> NotifyingDoctor : Patient Ready
    ReviewingPatientRecords --> NotifyingDoctor : Records Complete
  }
  
  Dashboard --> VirtualTriage : Start Triage
  Dashboard --> MonitoringED : Check ED Queue
  Dashboard --> ManagingBeds : Manage Beds
  Dashboard --> PatientMonitoring : Monitor Patient
  Dashboard --> PreparingForConsultation : Prepare for Doctor
}

NotLoggedIn --> LoggedIn : Successful Login
LoggedIn --> NotLoggedIn : Logout

@enduml
```

![Nurse](https://github.com/user-attachments/assets/f0d6f89b-ebeb-461e-a7f3-ec682e0122d8)

# Receptionist
This diagram shows the workflow for managing patients. It starts with the **NotLoggedIn** state and after logging in at **LoginPrompt**, users will have access to the dashboard. **PatientRegistration**, users collect and verify patient information before adding them to the waitlist. **AppointmentScheduling** checks the doctors availability, proposes slots, and confirms appointments. **PatientNotification** sends and confirms notifications. **WaitListManagement** allows users to view, update, or reorder the waitlist. User returns to **NotLoggedIn** after logging out.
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
  
  state PatientRegistration {
    [*] --> GatheringInformation
    GatheringInformation --> VerifyingInformation : Information Collected
    VerifyingInformation --> AddingToWaitlist : Information Verified
    VerifyingInformation --> RequestingMissingInfo : Information Incomplete
    RequestingMissingInfo --> VerifyingInformation : Additional Info Received
    AddingToWaitlist --> RegistrationComplete : Patient Added
  }
  
  state AppointmentScheduling {
    [*] --> CheckingDoctorSchedule
    CheckingDoctorSchedule --> ProposingAppointmentSlots : Available Slots Found
    ProposingAppointmentSlots --> ConfirmingAppointment : Slot Selected
    ConfirmingAppointment --> UpdatingSchedule : Appointment Confirmed
    ProposingAppointmentSlots --> CheckingDoctorSchedule : No Suitable Slot
  }
  
  state PatientNotification {
    [*] --> ComposingNotification
    ComposingNotification --> SendingNotification : Notification Composed
    SendingNotification --> ConfirmingDelivery : Notification Sent
    ConfirmingDelivery --> ResendingNotification : Delivery Failed
    ResendingNotification --> ConfirmingDelivery : Resend Attempt
  }
  
  state WaitlistManagement {
    [*] --> ViewingCurrentList
    ViewingCurrentList --> UpdatingList : Changes Needed
    UpdatingList --> ReorderingPriorities : Urgent Case
    ReorderingPriorities --> ViewingCurrentList : List Updated
    ViewingCurrentList --> RemovingPatient : Patient Seen
  }
  
  Dashboard --> PatientRegistration : New Patient
  Dashboard --> AppointmentScheduling : Schedule Appointment
  Dashboard --> PatientNotification : Notify Patient
  Dashboard --> WaitlistManagement : Manage Waitlist
}

NotLoggedIn --> LoggedIn : Successful Login
LoggedIn --> NotLoggedIn : Logout

@enduml
```

![Receptionist](https://github.com/user-attachments/assets/cabf0015-9844-4fde-9e00-ee1de5ad562c)

# Patient
This diagram shows workflow for patient's interaction with the system. They will start as **NotLoggedIn**, and then can log in with **LoginPrompt**, or register as a new user. After login is successful, they will have access to **Dashboard**. **AccountManagement** allows user to view and update their health profile. **HospitalServices** lets them search hospital and check details. **EmergencyServices** connects them with an emergency hotline. **VirtualTriage** lets the user submit their symptoms and view triage results. **WaitlistManagement** checks users waitlist position with of leaving the waitlist. **MedicalRecords** lets them view their medical history. User returns to **NotLoggedIn** after logging out. 
```
@startuml
[*] --> NotLoggedIn

state NotLoggedIn {
  [*] --> LoginPrompt
  LoginPrompt --> AuthenticatingCredentials : Enter Credentials
  AuthenticatingCredentials --> LoginPrompt : Invalid Credentials
  LoginPrompt --> RegistrationForm : New User
}

state LoggedIn {
  [*] --> Dashboard
  
  state AccountManagement {
    [*] --> ViewingProfile
    ViewingProfile --> UpdatingHealthProfile : Edit Profile
    UpdatingHealthProfile --> ViewingProfile : Save Changes
  }
  
  state HospitalServices {
    [*] --> SearchingHospitals
    SearchingHospitals --> ViewingHospitalDetails : Select Hospital
    ViewingHospitalDetails --> ViewingWaitTimes : Check Wait Times
  }
  
  state EmergencyServices {
    [*] --> InitiatingEmergencyCall
    InitiatingEmergencyCall --> OnEmergencyCall : Connect to Hotline
  }
  
  state VirtualTriage {
    [*] --> EnteringSymptoms
    EnteringSymptoms --> AwaitingResults : Submit Symptoms
    AwaitingResults --> ViewingTriageResults : Results Ready
  }
  
  state WaitlistManagement {
    [*] --> CheckingWaitlistPosition
    CheckingWaitlistPosition --> LeavingWaitlist : Choose to Leave
  }
  
  state MedicalRecords {
    [*] --> ViewingMedicalHistory
    ViewingMedicalHistory --> FilteringRecords : Search/Filter
  }
  
  Dashboard --> AccountManagement
  Dashboard --> HospitalServices
  Dashboard --> EmergencyServices
  Dashboard --> VirtualTriage
  Dashboard --> WaitlistManagement
  Dashboard --> MedicalRecords
}

NotLoggedIn --> LoggedIn : Successful Login
LoggedIn --> NotLoggedIn : Logout
RegistrationForm --> LoggedIn : Account Created

@enduml
```

![Patient](https://github.com/user-attachments/assets/80669157-3a4d-40c4-a214-efb3275e0699)
