# Receptionist Requirements

## 1. Functional Requirements

### 1.1 Account Management

| ID | Requirement |
|---|---|
| REC-01 | The system shall allow registered receptionists to log in using their email or username and password. |
| REC-02 | The system shall allow receptionists to log out. |
| REC-03 | The system shall allow receptionists to change their account password. |
| REC-04 | The system shall display the receptionist's basic account information. |
| REC-05 | The system shall allow receptionists to update their editable personal information. |
| REC-06 | The system shall prevent unauthorized users from accessing receptionist accounts. |

### 1.2 Patient Registration and Management

| ID | Requirement |
|---|---|
| REC-07 | The system shall allow receptionists to register new patients. |
| REC-08 | The system shall allow receptionists to enter patient information, including full name, age or date of birth, gender, phone number, and address. |
| REC-09 | The system shall allow receptionists to search for registered patients. |
| REC-10 | The system shall allow receptionists to view patient information required for clinic services. |
| REC-11 | The system shall allow receptionists to update patient contact and editable personal information. |
| REC-12 | The system shall validate patient information before saving registration or updates. |
| REC-13 | The system shall prevent duplicate patient records where possible. |
| REC-14 | The system shall allow receptionists to identify registered patients during appointment booking. |

### 1.3 Appointment Scheduling and Management

| ID | Requirement |
|---|---|
| REC-15 | The system shall allow receptionists to view doctors and their specialties. |
| REC-16 | The system shall allow receptionists to view doctor availability and schedules. |
| REC-17 | The system shall allow receptionists to book appointments on behalf of patients. |
| REC-18 | The system shall allow receptionists to select a patient, doctor, appointment date, and available time slot. |
| REC-19 | The system shall check doctor availability before saving an appointment. |
| REC-20 | The system shall prevent double-booking of doctors for overlapping appointment times. |
| REC-21 | The system shall allow receptionists to confirm appointment requests according to clinic rules. |
| REC-22 | The system shall allow receptionists to cancel appointments when authorized. |
| REC-23 | The system shall allow receptionists to reschedule appointments. |
| REC-24 | The system shall display appointment status and details. |
| REC-25 | The system shall allow receptionists to search appointments by patient, doctor, date, or status. |
| REC-26 | The system shall allow receptionists to manage walk-in patients and arrange appointments based on available schedules. |
| REC-27 | The system shall allow receptionists to update appointment status when a patient arrives at the clinic. |

### 1.4 Doctor Schedule and Availability

| ID | Requirement |
|---|---|
| REC-28 | The system shall allow receptionists to view doctor working schedules. |
| REC-29 | The system shall display available and occupied appointment time slots. |
| REC-30 | The system shall allow receptionists to identify doctors who are unavailable on specific dates. |
| REC-31 | The system shall prevent appointment booking during doctor unavailable periods. |
| REC-32 | The system shall display schedule changes made by authorized users. |

### 1.5 Status and Notifications

| ID | Requirement |
|---|---|
| REC-33 | The system shall allow receptionists to view notifications related to appointments and patient registration. |
| REC-34 | The system shall notify receptionists when appointment requests require action. |
| REC-35 | The system shall notify receptionists when appointment schedules change. |
| REC-36 | The system shall display pending, confirmed, cancelled, and completed appointment statuses. |
| REC-37 | The system shall allow receptionists to view appointment management history where available. |

### 1.6 Access Control

| ID | Requirement |
|---|---|
| REC-38 | The system shall restrict receptionists from accessing administrator-only functions. |
| REC-39 | The system shall restrict receptionists from changing system-wide configurations and permissions. |
| REC-40 | The system shall restrict receptionists from accessing patient information unrelated to their authorized clinic duties. |
| REC-41 | The system shall prevent receptionists from modifying doctor information and schedules unless authorized. |
| REC-42 | The system shall protect patient records against unauthorized modification or deletion. |
