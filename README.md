# 🛠️ Craft & Create — Maker & Creator Hub Management System

## 📌 Overview
A centralized **MySQL** relational database system designed for a Maker & Creator Hub to manage workshops, equipment bookings, material inventory, and member projects. It eliminates double-booked equipment, enforces workshop seat capacities, automatically tracks material stock levels, and monitors project milestones.

---

## ✨ Features
- **Specialization Hierarchies (EERD):** Models `Person` as a Disjoint/Total superclass (`Member`, `Staff`) and `Member` as an Overlapping/Partial superclass (`Hobbyist`, `ContentCreator`).
- **Equipment Conflict Prevention:** Organizes equipment reservations (`Booking`) with start and end times to prevent double bookings.
- **Workshop Capacity Control:** Enforces seat limits automatically via database triggers (`trg_check_capacity`) upon member enrollment.
- **Automated Material Inventory Tracking:** Validates available stock (`trg_check_stock`) and deducts used quantities (`trg_decrease_stock`) when materials are assigned to projects.
- **Project & Milestone Tracking:** Links member projects (`Project`) to weak-entity progress milestones (`Milestone`) with cascading referential integrity (`ON DELETE CASCADE`).
- **Database Views, Indexes & Transactions:** Includes reporting views (`Available_Equipment`, `Upcoming_Workshops`, `Creator_Projects`), performance indexes, and atomic stored procedures (`BookAndUseMaterial`).

---

## 🏗️ Architecture
- **Architecture Type:** Centralized Client-Server (3-Tier: Interface → Application → MySQL Database)
- **Network Type:** Local Area Network (LAN) connecting front desk and workshop stations to the central database server

---

## 📐 Database Design & Diagrams

### Enhanced Entity-Relationship Diagram (EERD)
Models the hub's entities, specialization hierarchies (`Person` → `Member` / `Staff` and `Member` → `Hobbyist` / `ContentCreator`), relationships, and weak entities.

![Enhanced Entity-Relationship Diagram](MakerHub_EERD.png)

<sub>Reference document: <a href="MakerHub_EERD.pdf">MakerHub_EERD.pdf</a></sub>

### Relational Schema
Defines the relational tables, primary/foreign keys, and referential integrity constraints derived from the EERD.

![Relational Schema](MakerHub_Schema.png)

<sub>Reference document: <a href="MakerHub_Schema.pdf">MakerHub_Schema.pdf</a></sub>

---

## 💻 SQL Implementation & Execution Screenshots

### 1. Tables & Sample Data (`DDL` & `DML`)

#### Create Table — `Project`
Defines the `Project` table structure and constraints for member projects.

![Create Table Project](7.jpg)

#### Create Table — `Project_Material` (M:N Relationship)
Represents the many-to-many association between projects and assigned materials.

![Create Table Project_Material](8.jpg)

#### Create Table — `Material`
Defines the `Material` inventory table structure and stock attributes.

![Create Table Material](9.jpg)

#### Insert Sample Data — `Person`
Populates initial sample records into the `Person` superclass table.

![Insert Into Person](10.jpg)

#### Insert Sample Data — `Member`
Inserts member records linked to `Person` entries.

![Insert Into Member](11.jpg)

#### Insert Sample Data — `Workshop`
Populates sample workshops with categories and seat capacities.

![Insert Into Workshop](12.jpg)

#### Insert Sample Data — `Equipment`
Inserts equipment items available for reservation in the hub.

![Insert Into Equipment](13.jpg)

#### Insert Sample Data — `Material`
Inserts initial material stock records into the inventory table.

![Insert Into Material](14.jpg)

### 2. Queries & Views

#### Q1 — All Members with Membership Type & Join Date
Retrieves all members along with their membership classification and join dates.

![Q1 All Members](1.jpg)

#### Q2 — Overlapping Specialization (Hobbyists & Content Creators)
Demonstrates overlapping member specializations across `Hobbyist` and `ContentCreator`.

![Q2 Overlapping Members](2.jpg)

#### Q3 — Enrollments per Workshop Category
Aggregates member enrollment counts grouped by workshop category.

![Q3 Enrollments per Category](3.jpg)

#### Q4 — Low-Stock Materials (`Stock < 15`)
Filters materials whose current stock level is below 15 units.

![Q4 Low Stock Materials](4.jpg)

#### Q5 — Project Progress (% of Milestones Done)
Calculates completion percentage for projects based on completed milestones.

![Q5 Project Progress](5.jpg)

#### Q6 — Querying Database Views (`Available_Equipment`, `Upcoming_Workshops`, `Creator_Projects`)
Queries the database views to inspect available equipment, upcoming workshops, and creator projects.

![Q6 Using Views](6.jpg)

### 3. Triggers & Stored Procedures (Transactions)

#### Create Triggers (`trg_check_capacity`, `trg_check_stock`, `trg_decrease_stock`)
Creates triggers to validate workshop capacity and manage material stock automatically.

![Create Triggers](15.jpg)

#### Trigger Validation Test (`Error Code: 1644. Workshop is full`)
Tests the capacity trigger when attempting to enroll in a full workshop.

![Trigger Error Workshop Full](16.jpg)

#### Create Transaction Procedure (`BookAndUseMaterial`)
Defines the stored procedure handling equipment booking and material usage atomically.

![Create Procedure BookAndUseMaterial](17.jpg)

#### Execute Transaction (`CALL BookAndUseMaterial` — Committed)
Executes the `BookAndUseMaterial` procedure and commits the transaction.

![Call Procedure Committed](18.jpg)

#### Verify Booking Table After Transaction (`SELECT * FROM Booking`)
Confirms the new booking record saved inside the `Booking` table.

![Select From Booking](19.jpg)

#### Verify Booking Table (`SELECT * FROM Booking` — `20_2.jpg`)
Additional verification view of `Booking` records after execution.

![Select From Booking 20_2](20.jpg)

### 4. Indexes & Query Optimization

#### Create Indexes (`idx_workshop_category`, `idx_equipment_type`)
Creates indexes on workshop category and equipment type to optimize lookups.

![Create Indexes](21.jpg)

#### Inspect Indexes (`SHOW INDEX FROM Workshop`)
Displays index metadata and structure on the `Workshop` table.

![Show Index From Workshop](22.jpg)

#### Execution Plan Analysis (`EXPLAIN SELECT * FROM Workshop WHERE Category = 'Content'`)
Analyzes the query execution plan to verify index usage.

![Explain Select From Workshop](23.jpg)

### 5. Application Interface & Live Database Integration

#### Main Interface — Upcoming Workshops & Live Connection (`makerhub`)
Displays the main interface showing upcoming workshops and a live database connection to `makerhub`.

![Interface 1 Main Screen](interface-1.jpg)

#### Successful Workshop Enrollment (`Member 5` enrolled in Workshop `101`)
Shows confirmation when `Member 5` is enrolled in Workshop `101`.

![Interface 2 Enrollment Success](interface-2.jpg)

#### Capacity Trigger Check via UI (`Workshop is full` on Workshop `104`)
Shows the capacity constraint triggered through the UI when Workshop `104` reaches full capacity.

![Interface 3 Workshop Full](interface-3.jpg)

#### Primary Key Constraint Check via UI (`Duplicate entry '5-101' for key 'enrollment.PRIMARY'`)
Demonstrates primary key duplicate rejection when enrolling the same member twice in the same workshop.

![Interface 4 Duplicate Enrollment](interface-4.jpg)

#### Foreign Key Constraint Check via UI (`enrollment_ibfk_1` referencing `member`)
Demonstrates foreign key validation (`enrollment_ibfk_1`) when referencing a non-existent member.

![Interface 5 Foreign Key Error](interface-5.jpg)

---

## 👥 Team Members
- **Abrar Ibrahim**
- **Elan Almajmaj**
- **Manar Alsubaihi**
- **Montaha AlRashed**
- **Noor Alwakel**
```[cite: 23, 24]

هل في أي تعديل ثاني تبين نضيفه في ملف **Craft & Create**؟
