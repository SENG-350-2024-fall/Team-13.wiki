# Diagram
***
<img width="767" alt="Screenshot 2024-09-30 at 5 33 53 AM" src="https://github.com/user-attachments/assets/28e745d1-10a5-4eb2-b8b6-9376e282b136">
***

# User Cases
***

## Use Case: Register Patient
<b id="docs-internal-guid-658871a7-7fff-3f4e-fcaa-cba2b1dd2fd8" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><br><br><div dir="ltr" align="left" style="margin-left: 0pt;">
Use case | Register Patient
-- | --
Description | Registers patients, verifying their information then adds them onto the waitlist
Actors | Receptionist, patient
Assumptions | The waiting list has space for another Patient has information ready
Steps | Receptionist gets information from patient Receptionist verifies information registers and adds patient onto waiting list
Variations | There may be no need to add to waiting list
Non-Functional | Should not take longer than 30 minutes
Issues | The patient is not comfortable sharing information

</div></b>

## Use Case: Schedule Appointments
<b id="docs-internal-guid-aa408408-7fff-af38-fb00-9b1ef8d031d8" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">
Use case | Schedule Appointments
-- | --
Description | Schedules appointment for patients
Actors | Receptionist, patient
Assumptions | There is available space for the appointment
Steps | Patient goes through registration receptionist looks at doctors schedule and makes an appointment that works for both parties
Variations | Patient can also request to reschedule
Non-Functional | N/A
Issues | There is no available appointment

</div></b>


## Use Case: Notify Patient
<b id="docs-internal-guid-adb1f949-7fff-eb94-1dfc-4a94a44bd63a" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">
Use case | Notify Patient
-- | --
Description | Receptionist sends notification to patient
Actors | Receptionist, patient
Assumptions | The patient gave correct contact information
Steps | Receptionist sends patient a notification
Variations | Patient can also request to reschedule
Non-Functional | Notification should be sent within 10 minutes
Issues | The patient’s device cannot be reached

</div></b>


## Use Case: Verify Patient Information
<b id="docs-internal-guid-2c9e69f0-7fff-72d5-90a4-f9f4d0fe2c25" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">
Use case | Verify Patient Information
-- | --
Description | Receptionist verifies patient details
Actors | Receptionist
Assumptions | The patient gave the correct contact information
Steps | Check and compare information on file and information given
Variations | Can request missing documents and update information
Non-Functional | Verification should take less than 10 minutes, and information should remain private
Issues | Could lead to false information by human error

</div><br></b>


## Use Case: Manage Waiting List
<b id="docs-internal-guid-b236fb4a-7fff-069f-0303-76ce5458d74c" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: 0pt;">
Use case | Manage Waiting List
-- | --
Description | Manges waiting list  by adding and removing patients
Actors | Receptionist
Assumptions | The list has been updated correctly
Steps | Look up current list information/remove from the list
Variations | Move people around to accommodate when needed urgent cases do not need to wait
Non-Functional | Should be updated in real-time
Issues | There can be a slight delay while updating

</div></b>