# Database Normalization for Hostel Management System

This document outlines the normalized database schema for the hostel management system. The schema follows Third Normal Form (3NF) to eliminate redundancy and ensure data integrity.

## Tables and Normalization

### 1. Hostel Table (1NF, 2NF, 3NF)
- **Primary Key**: hostel_id
- **Attributes**: name, address, created_at
- **Normalization**: All attributes depend on the primary key. No transitive dependencies.

```sql
CREATE TABLE hostel (
    hostel_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    address TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2. Room Table (1NF, 2NF, 3NF)
- **Primary Key**: room_id
- **Foreign Key**: hostel_id (references hostel)
- **Attributes**: room_number, capacity
- **Normalization**: room_number and capacity depend on room_id. hostel_id is a foreign key with no partial dependencies.

```sql
CREATE TABLE room (
    room_id SERIAL PRIMARY KEY,
    hostel_id INT NOT NULL REFERENCES hostel(hostel_id) ON DELETE CASCADE,
    room_number VARCHAR(10) NOT NULL,
    capacity INT NOT NULL CHECK (capacity > 0),
    UNIQUE (hostel_id, room_number)
);
```

### 3. Warden Table (1NF, 2NF, 3NF)
- **Primary Key**: warden_id
- **Foreign Key**: hostel_id (references hostel)
- **Attributes**: name, email, contact, created_at
- **Normalization**: Attributes depend on warden_id. hostel_id is a foreign key.

```sql
CREATE TABLE warden (
    warden_id SERIAL PRIMARY KEY,
    hostel_id INT NOT NULL REFERENCES hostel(hostel_id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    contact VARCHAR(15) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4. Student Table (1NF, 2NF, 3NF)
- **Primary Key**: student_id
- **Attributes**: name, email, usn, created_at
- **Normalization**: All attributes depend on student_id. usn is unique but not a key issue.

```sql
CREATE TABLE student (
    student_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    usn VARCHAR(20) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5. Student_Phone Table (1NF, 2NF, 3NF)
- **Primary Key**: phone_id
- **Foreign Key**: student_id (references student)
- **Attributes**: phone_number
- **Normalization**: Handles multiple phone numbers per student (eliminates repeating groups).

```sql
CREATE TABLE student_phone (
    phone_id SERIAL PRIMARY KEY,
    student_id INT NOT NULL REFERENCES student(student_id) ON DELETE CASCADE,
    phone_number VARCHAR(15) NOT NULL,
    UNIQUE (student_id, phone_number)
);
```

### 6. Room_Allocation Table (1NF, 2NF, 3NF)
- **Primary Key**: allocation_id
- **Foreign Keys**: student_id (references student), room_id (references room)
- **Attributes**: start_date, end_date, created_at, updated_at
- **Normalization**: Links students to rooms with dates. No transitive dependencies.

```sql
CREATE TABLE room_allocation (
    allocation_id SERIAL PRIMARY KEY,
    student_id INT NOT NULL REFERENCES student(student_id) ON DELETE CASCADE,
    room_id INT NOT NULL REFERENCES room(room_id) ON DELETE CASCADE,
    start_date DATE NOT NULL,
    end_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CHECK (end_date IS NULL OR end_date > start_date)
);
```

### 7. Maintenance_Staff Table (1NF, 2NF, 3NF)
- **Primary Key**: staff_id
- **Attributes**: name, email, contact, specialty, created_at
- **Normalization**: All attributes depend on staff_id.

```sql
CREATE TABLE maintenance_staff (
    staff_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    contact VARCHAR(15) NOT NULL,
    specialty VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 8. Complaint Table (1NF, 2NF, 3NF)
- **Primary Key**: complaint_id
- **Foreign Keys**: student_id (references student), staff_id (references maintenance_staff)
- **Attributes**: description, status, created_at, updated_at
- **Normalization**: status has a check constraint for valid values.

```sql
CREATE TABLE complaint (
    complaint_id SERIAL PRIMARY KEY,
    student_id INT NOT NULL REFERENCES student(student_id) ON DELETE CASCADE,
    staff_id INT REFERENCES maintenance_staff(staff_id) ON DELETE SET NULL,
    description TEXT NOT NULL,
    status VARCHAR(20) DEFAULT 'Open' CHECK (status IN ('Open', 'In Progress', 'Resolved')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Normalization Summary
- **1NF**: No repeating groups or arrays (e.g., student_phone table for multiple phones).
- **2NF**: No partial dependencies on composite keys.
- **3NF**: No transitive dependencies (e.g., hostel info is not stored in student; accessed via room_allocation -> room -> hostel).

This schema ensures data integrity, reduces redundancy, and supports efficient queries.