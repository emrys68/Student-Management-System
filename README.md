# Student Management System

A lightweight, full-stack web application designed to handle standard CRUD (Create, Read, Update, Delete) operations for student records. Built using Flask for the backend, SQLite for data persistence, and Jinja2 for dynamic server-side template rendering.

## ✨ Features
* **Full CRUD Functionality:** Seamlessly add, view, update, and remove student profiles.
* **Relational Database:** Stores student details (ID, Name, Student ID, Department, Email) reliably using a local SQLite database file.
* **Dry Template Inheritance:** Utilizes Jinja2 layout extensions (`base.html`) to keep components modular and eliminate redundant HTML code blocks.
* **Modern UI Styling:** Styled with custom CSS elements integrated locally within static folders.

## 🛠️ Tech Stack
* **Backend:** Python, Flask (WSGI framework)
* **Database:** SQLite3
* **Frontend:** HTML5, CSS3, Jinja2 Template Engine

## 📂 Project Structure
As structured in the workspace:
```text
├── static/
│   └── style.css          # Core application styling
├── templates/
│   ├── base.html          # Global layout structure (Navbar, boilerplate)
│   ├── index.html         # Live dashboard containing student directory table
│   ├── add_student.html   # Creation form template
│   └── edit_student.html  # Dynamic context-aware update form
├── venv/                  # Local python isolation environment
├── .gitignore             # Version tracking rules exclusion list
├── app.py                 # Core application controller and API routes
├── database.db            # Embedded SQLite localized data binary
└── requirements.txt       # Project dependency management file
