## Functional Requirements for the Advantis Dental Surgeries Management System

### A. User Management (Office Manager)

1.  The system must allow an Office Manager to register new Dentists.
2.  The system must record and store the following details for each Dentist: Unique ID Number, First Name, Last Name, Contact Phone Number, Email, and Specialization.
3.  The system must allow an Office Manager to enroll new Patients.
4.  The system must record and store the following details for each Patient: First Name, Last Name, Contact Phone Number, Email, Mailing Address, and Date of Birth.
5.  The system must allow Dentists to sign in (authenticate) to the system.
6.  The system must allow Patients to sign in (authenticate) to the system.

### B. Appointment Management (Patient & Office Manager)

7.  The system must allow a Patient to request an appointment by submitting an online form.
8.  The system must allow an Office Manager to book an appointment following a request (via call-in or online form).
9.  The system must record the Date and Time for each appointment.
10. The system must record the Dentist assigned to the appointment.
11. The system must record the Surgery Location for the appointment.
12. The system must send a confirmation email to the Patient upon a successful appointment booking.
13. The system must allow a Patient to request to cancel an existing appointment.
14. The system must allow a Patient to request to change an existing appointment.

### C. Information Viewing (Dentist & Patient)

15. The system must allow an authenticated Dentist to view a listing of all their scheduled appointments.
16. The system must display the Patient details associated with each of the Dentist’s appointments.
17. The system must allow an authenticated Patient to view a listing of all their scheduled appointments.
18. The system must display the Dentist information associated with the Patient's appointments.
19. The system must store and display Surgery information, including name, location address, and telephone number.

### D. Business Rule Enforcement

20. The system must prevent booking a Dentist for more than 5 appointments in any given week.
21. The system must prevent a Patient from requesting a new appointment if they have an outstanding, unpaid bill for a dental service.
