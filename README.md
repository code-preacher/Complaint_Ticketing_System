# Student Complaint Ticketing System

Lets students raise complaints about courses and track the replies.

## Features

- Students submit complaints and general messages
- Lecturers view complaints and course allocations
- Admins manage departments, courses, course allocation, lecturers, students and replies

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Complaint_Ticketing_System.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `lecturer/extract_here.zip`, `student/extract_here.zip`.
4. Create a MySQL database named `complaint` and import `sql/complaint.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/Complaint_Ticketing_System/`.

## Database tables

`complain`, `complain_g`, `course`, `course_allocation`, `department`, `lecturer`, `login`, `state`, `student`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `lecturer/` | Lecturer pages |
| `library/` | Helper functions |
| `sql/` | Database file |
| `student/` | Student pages |
