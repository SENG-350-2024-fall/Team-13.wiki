# Use Case Diagram:

![ucd](https://github.com/user-attachments/assets/72ddb0c0-919c-4644-8ffe-13df8ecdd79d)

![image](https://github.com/user-attachments/assets/2b670030-cf81-4b63-8ea0-dd0007b8f8af)


# Use Cases:

### Use Case: **Create Account**
| Use Case   | Create Account |
| --------   | --------------- |
| Description  | A new user (pharmacist, doctor, nurse, or patient) creates an account to access the system. |
| Actors       | User (pharmacist, doctor, nurse, patient), System. |
| Assumption   | The user has internet access and valid credentials to create an account. |
| Steps        | 1. User selects 'Create Account' option.<br> 2. User enters required details (name, role, email, password).<br> 3. System verifies input.<br> 4. User submits details.<br> 5. System creates account and sends confirmation email. |
| Variations   | 1. User enters invalid email.<br> 2. User enters weak password.<br> 3. Email already exists in the system. |
| Non-Functional   | Account creation should be processed within 2 seconds. |
| Issues       | Ensuring secure storage of passwords.<br> Preventing account duplication. |

---

### Use Case: **Log in/Log out**
| Use Case   | Log in/Log out |
| --------   | --------------- |
| Description  | The user logs in to access their account or logs out to end the session. |
| Actors       | User (pharmacist, doctor, nurse, patient), System. |
| Assumption   | The user already has an account and knows their login credentials. |
| Steps        | 1. User enters username and password.<br> 2. System verifies credentials.<br> 3. User is logged in and redirected to their dashboard.<br> 4. User selects 'Log out' when finished.<br> 5. System logs out the user. |
| Variations   | 1. Forgotten password.<br> 2. Incorrect password.<br> 3. Multiple failed login attempts. |
| Non-Functional   | User session should expire after 15 minutes of inactivity.<br> Password reset emails should be sent within 30 seconds. |
| Issues       | Session management (timeout, concurrent logins).<br> Secure authentication mechanisms. |

---

### Use Case: **Receive Prescription From Doctor**
| Use Case   | Receive Prescription From Doctor |
| --------   | --------------------------------- |
| Description  | Pharmacist receives a prescription order from a doctor. |
| Actors       | Doctor, Pharmacist, System. |
| Assumption   | The doctor has entered the prescription into the system, and the pharmacist is available to review it. |
| Steps        | 1. Doctor enters prescription details.<br> 2. System sends prescription to pharmacist.<br> 3. Pharmacist receives notification.<br> 4. Pharmacist reviews and accepts prescription. |
| Variations   | 1. Prescription contains incomplete details.<br> 2. Prescription needs clarification (pharmacist can query doctor). |
| Non-Functional   | Prescription should be transmitted within 1 second.<br> Pharmacist must acknowledge receipt within 15 minutes. |
| Issues       | Ensuring data accuracy during transmission.<br> Handling prescription conflicts (e.g., allergies). |

---

### Use Case: **Receive Recommendation From Nurse**
| Use Case   | Receive Recommendation From Nurse |
| --------   | --------------------------------- |
| Description  | Pharmacist receives medication recommendations from a nurse, typically for over-the-counter treatments. |
| Actors       | Nurse, Pharmacist, System. |
| Assumption   | The nurse has the authority to recommend medications, and the pharmacist is responsible for reviewing and approving the recommendation. |
| Steps        | 1. Nurse enters recommendation into the system.<br> 2. System notifies pharmacist.<br> 3. Pharmacist reviews recommendation.<br> 4. Pharmacist approves or queries the recommendation. |
| Variations   | 1. Recommendation is incomplete.<br> 2. Pharmacist needs further clarification from the nurse. |
| Non-Functional   | Recommendations should be delivered instantly.<br> The pharmacist's response time should not exceed 15 minutes. |
| Issues       | Avoiding medication conflicts.<br> Ensuring recommendations are based on patient records. |

---

### Use Case: **Prescribe Medication**
| Use Case   | Prescribe Medication |
| --------   | --------------------- |
| Description  | The pharmacist prescribes medication to a patient based on the doctor’s orders or the pharmacist’s discretion for over-the-counter treatments. |
| Actors       | Pharmacist, Patient, System. |
| Assumption   | The patient’s medical history is available, and the pharmacist has reviewed relevant information. |
| Steps        | 1. Pharmacist selects medication for the patient.<br> 2. Pharmacist enters dosage and instructions.<br> 3. System updates patient records and notifies patient. |
| Variations   | 1. Pharmacist changes dosage based on patient condition.<br> 2. Prescription needs approval from the doctor. |
| Non-Functional   | Prescription details should be saved in under 2 seconds.<br> Prescription history should be available instantly for review. |
| Issues       | Ensuring prescription accuracy.<br> Handling legal restrictions on certain medications. |

---

### Use Case: **Prepare Prescription**
| Use Case   | Prepare Prescription |
| --------   | --------------------- |
| Description  | The pharmacist prepares the prescribed medication for the patient, including packaging and labeling. |
| Actors       | Pharmacist, System, Patient. |
| Assumption   | The prescription has been reviewed and approved by the pharmacist. |
| Steps        | 1. Pharmacist retrieves prescription from the system.<br> 2. Pharmacist prepares medication (measuring dosage, labeling).<br> 3. System updates prescription status to 'Ready for Pickup'.<br> 4. Patient is notified. |
| Variations   | 1. Prescription is delayed (e.g., medication out of stock).<br> 2. Labeling requires special instructions. |
| Non-Functional   | Prescription preparation should be completed within 10 minutes, barring stock issues. |
| Issues       | Ensuring proper dosage and labeling.<br> Managing medication inventory effectively. |

---

### Use Case: **Provide Prescription Wait Time**
| Use Case   | Provide Prescription Wait Time |
| --------   | ------------------------------- |
| Description  | The system estimates and provides the patient with the expected wait time for prescription preparation. |
| Actors       | Pharmacist, Patient, System. |
| Assumption   | The pharmacist has started the prescription preparation process, and the system can estimate wait time based on workload. |
| Steps        | 1. Patient requests wait time for prescription.<br> 2. System checks pharmacist's current workload.<br> 3. System calculates and displays estimated wait time. |
| Variations   | 1. Estimate changes due to unexpected delays (e.g., inventory issues).<br> 2. Patient requests updates on the wait time. |
| Non-Functional   | Wait time estimation should be accurate within ±2 minutes.<br> Updates should be provided to the patient in real time. |
| Issues       | Handling unexpected delays.<br> Ensuring patient satisfaction with real-time updates. |

---