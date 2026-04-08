# ⚡ Power Station Management System

> **Bangladesh Power Station Management System (BPSMS)**  
> A relational database project designed to efficiently manage power station operations, user connections, and employee records.

---

## 🏫 Project Information

| Field | Details |
|-------|---------|
| **University** | American International University-Bangladesh (AIUB) |
| **Faculty** | Faculty of Science & Technology |
| **Department** | Computer Science & Engineering (CSE) |
| **Course** | Introduction to Database |
| **Section** | B |
| **Semester** | Summer 2022–2023 |
| **Supervisor** | Saeeda Sharmeen Raman |

---

## 👥 Team Members

| # | Name | Student ID | Department |
|---|------|-----------|------------|
| 1 | Hedayet Ullah Patwary | 22-47904-2 | CSE |
| 2 | Humaira Zannat | 22-47789-2 | CSE |
| 3 | Md. Mashrur Rahman | 22-47503-2 | CSE |

---

## 📖 Introduction

This project presents a complete relational database system for the **Bangladesh Power Station Management System (BPSMS)**. The system enables power station authorities to manage their operations efficiently.

The database consists of **6 entities** with their respective attributes and **5 relationships** between them. Based on these entities and their relations, data tables were designed and created to ensure reliable and optimal operation of the power station.

---

## 📋 Case Study

BPSMS provides a management system for power station connections to users. The system handles:

- **Departments** — identified by department number (primary key), with branch, high salary, and low salary details
- **Connections** — each with a connection ID, name, phase, and connection date (multiple dates possible)
- **Clearance** — identified by clearance ID, managing payment processes
- **Payments** — supports both pre-paid (mobile banking, internet banking) and post-paid (BPSMS mobile app, mobile banking, credit/debit banking) methods
- **Users** — identified by user ID, name, phone numbers (multiple allowed), and a composite address (house number, street name, area); every user has an online account
- **Employees** — identified by employee ID, name, job type, and salary

---

## 📦 Database Structure

### Entities & Final Tables

| Table | Attributes |
|-------|-----------|
| **Account** | Account_ID *(PK)*, Password, Account_name |
| **BPSMS** | Department_number *(PK)*, High_salary, Low_salary, Branch |
| **Address** | A_id *(PK)*, House_number, Street_name, Area |
| **Users** | User_ID *(PK)*, User_name, Account_ID *(FK)*, A_id *(FK)*, Department_Number *(FK)*, Phone_number |
| **Employee** | E_ID *(PK)*, E_name, Job, Salary, Department_number *(FK)* |
| **Connection** | Con_ID *(PK)*, Con_phase, Con_name, Con_date, Department_number *(FK)* |
| **Clearance** | Clearance_ID *(PK)*, Internet_banking, Pre_mobile_banking, Post_mobile_banking, Mobile_app, Credit/Debit_banking, Department_number *(FK)* |

---

## 🗂️ Table of Contents

The project report covers the following topics:

1. Introduction
2. Case Study
3. ER Diagram
4. Normalization (UNF → 1NF → 2NF → 3NF)
5. Schema Diagram
6. Table Creation
7. Data Insertion
8. Single Row Functions
9. Group Functions
10. Subqueries
11. Joining
12. Views
13. Relational Algebra
14. Conclusion

---

## 🔄 Normalization Summary

All relations were normalized up to **Third Normal Form (3NF)**.

| Relation | Key Issue Resolved |
|----------|-------------------|
| **WORKS FOR** (Employee–BPSMS) | No multivalued attributes in UNF; clean decomposition to 3NF |
| **HAS A** (User–Account) | Phone number was multivalued (1NF fix); address decomposed (3NF) |
| **DISTRIBUTE** (User–BPSMS) | Phone number multivalued (1NF); transitive dependency resolved in 3NF |
| **PROVIDING** (BPSMS–Connection) | Connection date was multivalued (1NF fix); decomposed cleanly to 3NF |
| **MANAGE** (BPSMS–Clearance) | No multivalued attributes; clean decomposition to 3NF |

---

## 📁 Project Files

```
intro-to-db-project/
├── Project report.pdf        # Full written report with SQL code, diagrams & queries
└── Project presentation.pptx # Slide deck used for the project presentation
```

---

## 📝 Conclusion

The BPSMS database was built on a well-designed schema to serve as the backbone for efficient power station operations and maintenance. The project bridges theoretical database knowledge with a practical, real-world system — covering entity design, normalization, SQL operations, views, and relational algebra.

---

*AIUB · Department of CSE · Summer 2022–2023*
