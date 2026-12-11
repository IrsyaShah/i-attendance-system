# I-Attendance System

## Overview

The I-Attendance System is a Windows desktop application that replaces manual student attendance with a **fingerprint scanner**. Built using **Visual Basic and SQL Server**, this system connects directly to the device to track attendance easily, securely and accurately.


*(Note: The system design and documentation are protected under MyIPO copyright.)*

The system supports two primary roles :
- **Administrator**
- **Teacher**

---

## Demo Video

Watch the system demo here :
https://youtu.be/B7sGv8t-04k

This demo shows how the whole system works including how to add students, scan fingerprints, record attendance and use the admin dashboard.

---

## Objectives

- Automate student attendance using fingerprint scanning
- Minimize manual mistakes and reduce physical paperwork
- Provide secure access levels for administrators and teachers
- Present attendance data and student information using visual dashboards

---

## Features

### Administrator Module
- Secure administrator login
- Register student profiles and capture photos
- Enroll and manage student fingerprints
- Manage classes and academic standards
- Start and end classes to track attendance and late status
- Manage student and user profiles
- Register new teacher accounts
- Export attendance records and print reports

### Teacher Module
- Secure teacher login
- Register student profiles and enroll fingerprints
- Start and end classes to track attendance
- Export attendance records and print reports
- Manage personal account passwords

---

## Data Visualization & Analytics

The system integrates with **Microsoft Power BI** located in the `powerbi-dashboard` folder to visualize attendance and student data.
- **Power BI Desktop**: Used to design and view comprehensive dashboards for student attendance reports, time logs and demographic charts.
- **Power BI Mobile**: Fully supported for viewing interactive dashboards on mobile devices for on-the-go data tracking.
---

## Technologies Used

| **Category**               | **Technology** |
|----------------------------|----------------|
| Frontend & Backend         | Visual Basic (VB.NET) |
| Hardware Integration & SDK | DigitalPersona U.are.U 4500 Fingerprint Reader, DigitalPersona SDK (`digital-persona-sdk.rar`) |
| Database                   | SQL Server |
| Analytics                  | Microsoft Power BI |

---

## System Screenshots

### Fingerprint Enrollment
![Enroll Fingerprint](screenshots/enroll-fingerprint.png)

### Student Attendance
![Student Attendance](screenshots/student-attendance.png)

### Admin Dashboard Analytics
![Admin Dashboard](screenshots/dashboard-admin.png)

### Teacher Dashboard Analytics
![Teacher Dashboard](screenshots/dashboard-teacher.png)

---

## Installation & Setup

1. Clone the repository :
   ```bash
   git clone https://github.com/IrsyaShah/i-attendance-system.git
   ```
   
2. Extract and install the SDK :
   - Download the SDK package from here: https://github.com/IrsyaShah/i-attendance-system/releases/download/v1.0.0/digital-persona-sdk.rar
   - Extract the archive and install the required DigitalPersona SDK

3. Open the project solution file (`.sln`) in **Visual Studio**

4. Setup the SQL Server database :
   - Open SQL Server Management Studio (SSMS)
   - Create a new database for the system
   - Execute the provided SQL script to generate the required tables

5. Update the database connection string in the VB configuration file to match your local SQL Server instance name and credentials

6. Connect the compatible fingerprint scanner to your machine via USB

7. Build and run the project in Visual Studio

---

## Author

### Irsya Shah

This project was designed and developed as a Final Year Project (FYP) for Saint International School by :
- Muhammad Irsyaruddin Shah Bin Abdul Halim Shah
- Govinesh Sarma A/L Velayutam
- Sneha Seenivasan
- Tan Rhu Choon (Supervisor)

Team SYAGONA

LinkedIn : [Irsya Shah](https://www.linkedin.com/in/irsyashah/)
