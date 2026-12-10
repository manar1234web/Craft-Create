# 🛠️ Craft & Create — Maker & Creator Hub Management System

## 📌 Overview
A centralized **MySQL** relational database system designed for a Maker & Creator Hub to manage workshops, equipment bookings, material inventory, and member projects. It eliminates double-booked equipment, enforces workshop seat capacities, automatically tracks material stock levels, and monitors project milestones.

---

## ✨ Features
* **Specialization Hierarchies (EERD):** Models `Person` as a Disjoint/Total superclass (`Member`, `Staff`) and `Member` as an Overlapping/Partial superclass (`Hobbyist`, `ContentCreator`).
* **Equipment Conflict Prevention:** Organizes equipment reservations (`Booking`) with start and end times to prevent double bookings.
* **Workshop Capacity Control:** Enforces seat limits automatically via database triggers (`trg_check_capacity`) upon member enrollment.
* **Automated Material Inventory Tracking:** Validates available stock (`trg_check_stock`) and deducts used quantities (`trg_decrease_stock`) when materials are assigned to projects.
* **Project & Milestone Tracking:** Links member projects (`Project`) to weak-entity progress milestones (`Milestone`) with cascading referential integrity (`ON DELETE CASCADE`).
* **Database Views, Indexes & Transactions:** Includes reporting views (`Available_Equipment`, `Upcoming_Workshops`, `Creator_Projects`), performance indexes, and atomic stored procedures (`BookAndUseMaterial`).

---

## 🏗️ Architecture
* **Architecture Type:** Centralized Client-Server (3-Tier: Interface → Application → MySQL Database)
* **Network Type:** Local Area Network (LAN) connecting front desk and workshop stations to the central database server

---

## 📐 Database Design & Diagrams

<details>
<summary>Click to view EERD and Relational Schema files</summary>

* **Enhanced Entity-Relationship Diagram (EERD):** [`MakerHub_EERD.pdf`](MakerHub_EERD.pdf)
* **Relational Schema:** [`MakerHub_Schema.pdf`](MakerHub_Schema.pdf)

</details>

---

## 💻 SQL Implementation & Execution Screenshots

<details>
<summary>Click to expand or collapse SQL & Execution screenshots </summary>

### 1. Tables & Sample Data (`DDL` & `DML`)
* **Create Table — `Project`:**
  ![Create Table Project](7.jpg)
* **Create Table — `Project_Material` (M:N Relationship):**
  ![Create Table Project_Material](8.jpg)
* **Create Table — `Material`:**
  ![Create Table Material](9.jpg)
* **Insert Sample Data — `Person`:**
  ![Insert Into Person](10.jpg)
* **Insert Sample Data — `Member`:**
  ![Insert Into Member](11.jpg)
* **Insert Sample Data — `Workshop`:**
  ![Insert Into Workshop](12.jpg)
* **Insert Sample Data — `Equipment`:**
  ![Insert Into Equipment](13.jpg)
* **Insert Sample Data — `Material`:**
  ![Insert Into Material](14.jpg)

### 2. Queries & Views
* **Q1 — All Members with Membership Type & Join Date:**
  ![Q1 All Members](1.jpg)
* **Q2 — Overlapping Specialization (Hobbyists & Content Creators):**
  ![Q2 Overlapping Members](2.jpg)
* **Q3 — Enrollments per Workshop Category:**
  ![Q3 Enrollments per Category](3.jpg)
* **Q4 — Low-Stock Materials (`Stock < 15`):**
  ![Q4 Low Stock Materials](4.jpg)
* **Q5 — Project Progress (% of Milestones Done):**
  ![Q5 Project Progress](5.jpg)
* **Q6 — Querying Database Views (`Available_Equipment`, `Upcoming_Workshops`, `Creator_Projects`):**
  ![Q6 Using Views](6.jpg)

### 3. Triggers & Stored Procedures (Transactions)
* **Create Triggers (`trg_check_capacity`, `trg_check_stock`, `trg_decrease_stock`):**
  ![Create Triggers](15.jpg)
* **Trigger Validation Test (`Error Code: 1644. Workshop is full`):**
  ![Trigger Error Workshop Full](16.jpg)
* **Create Transaction Procedure (`BookAndUseMaterial`):**
  ![Create Procedure BookAndUseMaterial](17.jpg)
* **Execute Transaction (`CALL BookAndUseMaterial` — Committed):**
  ![Call Procedure Committed](18.jpg)
* **Verify Booking Table After Transaction (`SELECT * FROM Booking`):**
  ![Select From Booking](19.jpg)
* **Verify Booking Table (`SELECT * FROM Booking` — `20_2.jpg`):**
  ![Select From Booking 20_2](20.jpg)

### 4. Indexes & Query Optimization
* **Create Indexes (`idx_workshop_category`, `idx_equipment_type`):**
  ![Create Indexes](21.jpg)
* **Inspect Indexes (`SHOW INDEX FROM Workshop`):**
  ![Show Index From Workshop](22.jpg)
* **Execution Plan Analysis (`EXPLAIN SELECT * FROM Workshop WHERE Category = 'Content'`):**
  ![Explain Select From Workshop](23.jpg)

### 5. Application Interface & Live Database Integration
* **Main Interface — Upcoming Workshops & Live Connection (`makerhub`):**
  ![Interface 1 Main Screen](interface-1.jpg)
* **Successful Workshop Enrollment (`Member 5` enrolled in Workshop `101`):**
  ![Interface 2 Enrollment Success](interface-2.jpg)
* **Capacity Trigger Check via UI (`Workshop is full` on Workshop `104`):**
  ![Interface 3 Workshop Full](interface-3.jpg)
* **Primary Key Constraint Check via UI (`Duplicate entry '5-101' for key 'enrollment.PRIMARY'`):**
  ![Interface 4 Duplicate Enrollment](interface-4.jpg)
* **Foreign Key Constraint Check via UI (`enrollment_ibfk_1` referencing `member`):**
  ![Interface 5 Foreign Key Error](interface-5.jpg)

</details>


---

## 👥 Team Members
* **Abrar Ibrahim**
* **Elan Almajmaj**
* **Manar Alsubaihi**
* **Montaha AlRashed**
* **Noor Alwakel**

