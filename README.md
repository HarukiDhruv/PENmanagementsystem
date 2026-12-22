# Student Management System

A local Flask and MySQL learning project for student registration, class assignment, instructor records and performance reporting. Use fictional student data only.

## Setup

Create a MySQL database with tables for students, classes, instructors, enrollments, class_instructors and performance. The original repository does not include a schema migration, so this setup requires the matching database schema.

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:DB_USER = Read-Host "MySQL user"
$env:DB_PASSWORD = Read-Host "MySQL password" -MaskInput
$env:ADMIN_USERNAME = Read-Host "Admin username"
$env:ADMIN_PASSWORD = Read-Host "Admin password" -MaskInput
python app.py
```

The database defaults to `PENmanagement` on localhost; set `DB_NAME` and `DB_HOST` if needed.
Set a securely generated `FLASK_SECRET_KEY` for persistent sessions. Without it the app generates a new session key each launch.

Open http://127.0.0.1:5000. The app runs locally with debug disabled. This prototype is not designed to handle real student records or public deployment.

## Features

- Administrator login and student registration
- Class and instructor assignment
- Student dashboards and performance charts
- MySQL-backed records
