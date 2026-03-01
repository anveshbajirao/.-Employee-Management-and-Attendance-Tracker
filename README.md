# Employee Management and Attendance Tracker

 Project Overview
The Employee Management and Attendance Tracker is a database-driven system built using **MySQL (MariaDB) and phpMyAdmin**.  
It manages employee records, department details, roles, and tracks daily attendance including late arrivals and work hours.

This project demonstrates database design, stored procedures, triggers, functions, and analytical reporting using SQL.

---

 Tools & Technologies
- MySQL / MariaDB
- phpMyAdmin
- SQL (DDL, DML, Stored Procedures, Triggers, Functions)
- XAMPP (Local Server)

---

 Database Structure

 Departments Table
Stores department details.

- department_id (Primary Key)
- department_name

 Roles Table
Stores employee roles and salary information.

- role_id (Primary Key)
- role_name
- salary

Employees Table
Stores employee personal and job details.

- employee_id (Primary Key)
- first_name
- last_name
- email
- phone
- hire_date
- department_id (Foreign Key)
- role_id (Foreign Key)
- created_at

 Attendance Table
Tracks daily attendance records.

- attendance_id (Primary Key)
- employee_id (Foreign Key)
- attendance_date
- check_in
- check_out
- status (Present / Late / Absent)
- created_at

---

 Features Implemented

1. Bulk Employee Insertion
- Stored Procedure used to insert 200+ employees.

 2. Attendance Data Generation
- Inserted 30 days of attendance per employee.
- Total 6000+ attendance records generated.

 3. Trigger for Late Marking
- Automatically marks employee as **Late** if check-in time is after 9:30 AM.

 4. Function to Calculate Work Hours
- Calculates total working hours using `TIMEDIFF()`.

 5. Reports Using GROUP BY & HAVING

Monthly Attendance Report
Counts employee attendance per month.

 Late Arrivals Report
Shows employees with more than 5 late entries.

 Department Wise Attendance Report
Counts attendance records grouped by department.

 Employees with Less Than 20 Days Attendance
Identifies low-attendance employees.

---

 Sample Report Query

```sql
SELECT d.department_name, COUNT(a.attendance_id) AS total_attendance
FROM attendance a
JOIN employees e ON a.employee_id = e.employee_id
JOIN departments d ON e.department_id = d.department_id
GROUP BY d.department_name
ORDER BY total_attendance DESC;
