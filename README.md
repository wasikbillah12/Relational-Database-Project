# Gym Management System – Relational Database Design
### Introduction to Database Project

![Course](https://img.shields.io/badge/Course-Introduction%20to%20Database-1f3b73)
![Oracle](https://img.shields.io/badge/Oracle-10g%20XE-F80000?logo=oracle&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-XAMPP-4479A1?logo=mysql&logoColor=white)
![Java](https://img.shields.io/badge/Java-JDBC-007396?logo=openjdk&logoColor=white)

A relational database for a gym that manages **members, managers, staff, and trainers**, and the relationships between them: payments, supervision, training, and assistance.

The project covers the whole database lifecycle: **case study → ER diagram → normalization (UNF → 3NF) → schema creation in Oracle → sample data → SQL query testing → connecting the database to a Java application with JDBC**.

> 📄 **Full report:** [`docs/Gym_Management_System_Report.pdf`](docs/Gym_Management_System_Report.pdf) (29 pages)

---

## 🛠️ What I Did and How

### 1. Case Study and Requirements
We modeled a gym where:
- **Members** (specialized as Male/Female) pay a **Manager** for a membership package
- **Managers** supervise **Staff** and manage **Trainers**
- **Trainers** train members and **Staff** assist members, each with defined cardinalities

### 2. ER Diagram
Five entities (Manager, Member, Staff, Trainer, plus the Employee generalization) and five relationships (**Pays, Supervises, Manages, Trains, Assists**), including multivalued attributes (contact numbers) and member specialization.

![ER Diagram](images/er-diagram.png)

### 3. Normalization: UNF → 1NF → 2NF → 3NF
Each relationship was normalized step by step to remove partial and transitive dependencies. The result was **8 final relations**:

| Table | Key attributes |
|---|---|
| `manager` | **M_ID** (PK), name, contact, address, joining date |
| `member` | **ME_ID** (PK), name, contact, email, joining date, address, package, M_ID (FK → manager) |
| `stuff` (staff) | **S_ID** (PK), name, address, contact, joining date, M_ID (FK → manager) |
| `trainer` | **T_ID** (PK), name, email, contact, address, joining date, M_ID (FK → manager) |
| `membertrain` | member ↔ trainer mapping (T_ID FK) |
| `memberstuff` | member ↔ staff mapping (S_ID FK) |
| `traininfo` | trainer details |
| `stuffinfo` | staff details |

### 4. Schema Creation (Oracle 10g XE)
Tables were created with primary keys and **named foreign-key constraints**:

```sql
CREATE TABLE manager (
  M_ID      NUMBER(10) PRIMARY KEY,
  MN        VARCHAR(30),
  M_C_NO    NUMBER(14),
  M_ADD     VARCHAR(40),
  M_J_DATE  DATE
);

CREATE TABLE member (
  ME_ID     NUMBER(10) PRIMARY KEY,
  Me_Name   VARCHAR(30),
  Me_C_No   NUMBER(14),
  Me_Email  VARCHAR(30),
  Me_J_D    DATE,
  Me_Add    VARCHAR(40),
  Me_Pack   VARCHAR(10),
  M_ID      NUMBER(10),
  CONSTRAINT manfk FOREIGN KEY (M_ID) REFERENCES manager(M_ID)
);
```

![Table creation in Oracle](images/table-creation.png)

### 5. Data Insertion
Each table was filled with realistic sample records: 3 managers, 8 members on Gold/Silver/Bronze packages, 4 staff, 3 trainers, and the mapping tables.

### 6. SQL Query Testing
Wrote and ran queries covering the core SQL feature set:

| Category | Example from the project |
|---|---|
| **Simple query** | `SELECT me_id, me_name, me_email, me_pack FROM member;` |
| **Single-row functions** | `LOWER(me_name)`, `TO_CHAR(me_j_d, 'fmdd month yyyy')`, `NVL(me_pack, 'PACK IS GOLD')` |
| **Single-row subquery** | Trainers who joined on the same date as trainer `40001` |
| **Multiple-row subquery** | Members who joined after `ANY` member under manager `20001` |
| **Joins** | `SELECT tr.t_name \|\| ' WORKS UNDER ' \|\| man.mn AS "SUPERVISED" FROM trainer tr, manager man WHERE tr.m_id = man.m_id;` |
| **Simple view** | `CREATE VIEW maninfo AS SELECT m_id, mn, m_j_date, m_add FROM manager;` |
| **Complex view** | `main`: a joined view of trainers and their managers with renamed columns |

| Join Query | Complex View |
|---|---|
| ![Join query](images/join-query.png) | ![Complex view](images/complex-view.png) |

### 7. Database Connectivity: Java + MySQL (JDBC)
- Set up **MySQL on XAMPP** (Apache and MySQL), then created and populated tables through phpMyAdmin.
- Wrote a **Java program** that uses the MySQL Connector/J driver to open a JDBC connection, run a `SELECT` with `Statement`/`ResultSet`, and print the records to the console.
- Each team member connected their own table: `member` and `trainer`.

![Java JDBC connection](images/java-jdbc-connection.png)

---

## 🧠 Skills Demonstrated

`ER Modeling` · `Normalization (1NF–3NF)` · `Relational Schema Design` · `Primary/Foreign Key Constraints` · `SQL (DDL & DML)` · `Subqueries` · `Joins` · `Views` · `Oracle SQL Functions` · `JDBC` · `Java` · `MySQL`

**Tools:** Oracle Database 10g Express Edition · MySQL (XAMPP / phpMyAdmin) · Java · MySQL Connector/J · draw.io

---

## 📁 Repository Structure

```
├── docs/
│   └── Gym_Management_System_Report.pdf   # Full project report
└── images/                                # ER diagram, schema, query and JDBC screenshots
```

---

## 👥 Team

Group 10, Section G · Introduction to Database · **American International University-Bangladesh (AIUB)** · Summer 2022–23
Supervised by **MD Sajid Bin Faisal**

| Name | Highlights |
|---|---|
| **Md. Wasik Billah** | Database design and SQL; Java–MySQL JDBC connection for the `trainer` table |
| Kingkor Karmoker | Database design and SQL; Java–MySQL JDBC connection for the `member` table |
