🏥 Hospital Management System – C# & .NET
📘 Overview

The Hospital Management System is a comprehensive desktop application built using C# and .NET Framework that streamlines hospital operations by managing doctors, patients, and diagnosis records in a centralized database.

The system provides an intuitive interface starting with a splash screen, followed by a secure login, and a main dashboard that connects all key modules — Doctor Management, Patient Management, and Diagnosis Tracking.

This project demonstrates full-stack application development in C# — covering UI design, database connectivity, CRUD operations, authentication, and report generation.

🚀 Key Features
🔐 Authentication & Login

Interactive Splash Form leading to a Login Form.

User credentials are validated against the database.

Only verified users can access the main application.

Role-based access can be implemented for doctors or admin users.

👨‍⚕️ Doctor Management

Add, Edit, Delete, and View doctor records.

Store detailed information such as specialization, contact details, and experience.

Data persistence ensured using SQL Server.

🧑‍🤝‍🧑 Patient Management

Doctors can register new patients or edit existing ones.

Patient records include demographics, symptoms, diagnosis history, and prescribed treatments.

Quick search and filter functionality for easy navigation.

🩺 Diagnosis & Reports

Doctors can establish diagnoses based on entered symptoms.

The diagnosis summary can be printed or exported for patients.

All diagnosis reports are stored in the database, allowing longitudinal tracking of patient history.

📊 Data Storage & Tracking

Uses SQL Server to manage all hospital-related data.

Secure and normalized database schema for efficient data handling.

Enables doctors to revisit diagnosis history for better treatment planning.

🛠️ Tech Stack
Layer	Technology
Frontend (UI)	Windows Forms (.NET Framework)
Backend Logic	C# (.NET Framework)
Database	Microsoft SQL Server
ORM / Data Access	ADO.NET
Version Control	Git
IDE	Visual Studio
⚙️ Application Workflow

Splash Screen:
A visually appealing splash form appears on startup.

Login Form:

User enters credentials.

System verifies against SQL database records.

Upon successful login, redirects to Main Form.

Main Dashboard:

Serves as the control hub for navigation.

Buttons to access Doctor, Patient, and Diagnosis forms.

Doctor Form:

CRUD operations (Create, Read, Update, Delete).

Displays list of doctors with filtering options.

Patient Form:

Add or edit patient details.

Link patients to assigned doctors.

Diagnosis Form:

Enter symptoms → generate diagnosis summary.

Print or save diagnosis report.

View past diagnoses of any patient.
