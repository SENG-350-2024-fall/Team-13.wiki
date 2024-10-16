
**textual expalination**
this is an example of the different classes...
@startuml
class Pharmacist {
  +viewPrescriptions()
  +markPrescriptionAsFull()
  +notifyPatientForPickup()
}

class Nurse {
  +editTriageResults()
  +checkAvailableBeds()
  +checkWaitQueue()
  +conductVirtualTriage()
}

class Person {
  +name: str
  +phoneNumber: str
  +emailAddress: str
}

class Appointments {
  +startTime: str
  +endTime: str
  +location: str
  +scheduleAppointment()
}

class Schedule {
  +date: str
}

class Patient {
  +Issue: str
  +Allergies: str
  +currentMedication: str
  +triageResults: str
  +prescribedMedication: str
  +labTests: str
  +medicalAdvice: str
  +checkQueue()
  +checkSchedule()
}

class Doctor {
  +Specialty: str
  +reviewTriageResults()
  +editTriageResults()
  +prescribeMedication()
  +orderLabTests()
  +provideMedicalAdvice()
}

class Queue {
  +addToQueue()
  +removeFromQueue()
}

class Secretary {
  +editAppointmentData()
  +editPatientData()
  +registerPatient()
  +notifyPatientToAttendED()
}

class Lab {
  +orderLabTest()
  +viewLabResults()
}

Person <|-- Patient
Person <|-- Doctor
Person <|-- Nurse
Person <|-- Pharmacist

Doctor --> Patient
Doctor --> Pharmacist
Doctor --> Lab 

Secretary --> Patient 
Secretary --> Appointments

Appointments --> Schedule
Secretary --> Schedule

Nurse --> Schedule
Nurse --> Queue 
Nurse --> Patient

Pharmacist --> Patient
Pharmacist --> Doctor
Pharmacist --> Schedule

Lab --> Patient
Lab --> Doctor
Patient --> Queue

@enduml
![image](https://github.com/user-attachments/assets/c453f473-df15-49f3-8686-fcef320861cb)

<img width="579" alt="image" src="https://github.com/user-attachments/assets/522c1733-6bdb-4a3b-955e-826d164f1c73">
