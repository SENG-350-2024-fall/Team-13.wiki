#### Account Registration (Patient)
This diagram explains the interactions the patient must perform to register for an account using our system. First, the patient must click register and then input their information, which the database checks. If the username is not already taken, the user account information gets stored and the user can sign in. If not, the user is prompted to create a different username.

![Screenshot 2024-10-16 153732](https://github.com/user-attachments/assets/0a427927-f05a-4340-b0e0-16c72b7ad591)


#### Login (Patient)
The patient logs in by inputting their credentials. If the credentials are valid, the patient is redirected to the homepage. If they are not valid, the user is given an error message. Once the patient wants to leave, they can log out.

![Screenshot 2024-10-16 153807](https://github.com/user-attachments/assets/7fe6e592-682d-4a5d-8648-b06c87fd4c24)


#### Update Health Profile (Patient)
The patient navigates to the health profile section and submits updated information. The system forwards the update to the database, where it is saved. A confirmation is sent back to the patient to indicate the successful update.

![Screenshot 2024-10-16 153821](https://github.com/user-attachments/assets/97b8318c-61fd-44ff-a63a-aee5e2bdaa75)


#### View Hospital Information (Patient)
The patient requests to view hospital information. The system retrieves the relevant data from the database and displays it to the patient.

![Screenshot 2024-10-16 153830](https://github.com/user-attachments/assets/a660999a-bb39-4bec-ba44-cbd1a9abfe5d)


#### View Triage Request (Patient)
The patient views their triage request status. The system retrieves the request status from the database and shows it to the patient.

![Screenshot 2024-10-16 153840](https://github.com/user-attachments/assets/a217500e-ff0f-4693-83e6-b5c9fbb8e585)


#### Prescription Request (Patient, Pharmacist)
The patient sends a prescription request, which is forwarded by the system to the pharmacist. The pharmacist reviews the request and either processes it or sends a response. The system updates the patient on the status of the request.

![Screenshot 2024-10-16 153851](https://github.com/user-attachments/assets/0141e472-1d68-4a7a-be7e-4e8252eec505)


#### Access Patient Profile (Doctor/Nurse)
A doctor or nurse requests access to a patient's profile. The system retrieves the relevant information from the database and displays it to the doctor or nurse.

![Screenshot 2024-10-16 153907](https://github.com/user-attachments/assets/07d5222a-f96f-455b-9732-5bfaca518b75)


#### Update Triage Status (Nurse)
The nurse updates the patient's triage status. The updated information is sent to the system, which stores it in the database and confirms the update with the nurse.

![Screenshot 2024-10-16 153921](https://github.com/user-attachments/assets/4fbf34f9-4c12-42b4-9ac1-a3323bd083a7)


#### Consultation (Doctor)
The doctor initiates a consultation with the patient. During this interaction, the doctor may update the patient's medical information, which the system saves in the database and confirms to the doctor.

![Screenshot 2024-10-16 153936](https://github.com/user-attachments/assets/165156ec-3e0d-4b4d-83bf-3571bf4dc8c4)


#### Prescription Approval (Doctor)
The doctor reviews a prescription request and either approves or denies it. The system updates the prescription status in the database and informs the pharmacist or patient of the decision.

![Screenshot 2024-10-16 153949](https://github.com/user-attachments/assets/a43ff964-e7f7-42e3-a54f-6dd18f1213f4)


#### Schedule Appointment (Patient/Receptionist)
The patient or receptionist schedules an appointment. The system checks availability, stores the appointment details in the database, and confirms the appointment with the patient.

![Screenshot 2024-10-16 154010](https://github.com/user-attachments/assets/5c41f215-b30f-46c2-b9d9-4a0dc1a2014e)
