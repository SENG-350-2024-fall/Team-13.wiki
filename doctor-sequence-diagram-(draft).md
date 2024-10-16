```
@startuml
actor Doctor
actor Patient
actor Pharmacist
entity System
database database

Doctor -> System: Log in
System -> Doctor: success
Doctor -> System: fill out precription
System -> database: Save prescription
database--> System: Prescription saved

System -> Pharmacist: Notify pharmacist
Pharmacist -> System: View prescription
Pharmacist -> Patient: Notify that medication is ready

Patient -> System: Receives notification
@enduml
```
![image](https://github.com/user-attachments/assets/d787dc7f-3e7b-49e3-a6ef-49652a702085)
