# 🏥 Clinic Appointment Management System

A complete Windows desktop application for managing clinic appointments — developed in both Entity Framework (EF) and ADO.NET versions.

## 📘 Overview

This project provides a management solution for small and medium-sized clinics. It allows staff to manage patients, doctors, rooms, and appointment schedules with a clear and simple interface.

### The repository includes:

EF_Version/ — using Entity Framework Code-First

ADO_Version/ — using ADO.NET for database operations

## 🎯 Key Features

Patient record management (CRUD)
Doctor and room management
Appointment scheduling and rescheduling
Viewing appointment history and reports
Search and filter functions
Layered architecture: UI → BLL → DAL → Database

## 🧰 Technologies

| Category    | Technology                    |
| ----------- | ----------------------------- |
| Language    | C#                            |
| Framework   | .NET Framework                |
| Database    | Microsoft SQL Server          |
| ORM         | Entity Framework (EF_Version) |
| Data Access | ADO.NET (ADO_Version)         |
| UI          | Windows Forms                 |

## 🗂️ Folder Structure

/Clinic-Appointment-Management-System/

 ├─ EF_Version/         # EF Code-First version  
 ├─ ADO_Version/        # ADO.NET version  
 ├─ LICENSE             # MIT License file  
 └─ .gitattributes
 
## ⚙️ Setup

1. Clone the repository:
`git clone https://github.com/TVNPeter/Clinic-Appointment-Management-System.git`
2. Open either EF_Version.sln or ADO_Version.sln in Visual Studio.
3. Update the connection string in App.config.
4. Ensure the SQL database is created or attached.
5. Build and run the project.

## 💡 Usage

Add and manage patients and doctors.
Create or modify appointments.
Generate reports for each day or doctor.
Compare EF vs ADO.NET implementations for educational purposes.

## 🧑‍💻 Author

Trác Văn Ngọc Phúc
🎓 Ho Chi Minh City University of Technology and Education (HCMUTE)
📘 Windows Programming Course Project

## 📜 License

This project is licensed under the MIT License.

© 2025 Trác Văn Ngọc Phúc — All rights reserved.
