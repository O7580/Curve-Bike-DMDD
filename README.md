# Curve Bike Management System

Oracle database for an electric-bike rental business: customers, bikes, rentals, maintenance and reporting, with role-based database users, views, PL/SQL packages, test cases, scheduled jobs and a small Streamlit GUI.

DAMG6210 (Data Management and Database Design) group project, Northeastern University, Spring 2025.

**Design docs:** [UML](Curve%20Bike%20UML.pdf) · [ERD & normalization](Phase%202%20Documents/ERD%20and%20Normalization.pdf) · [DFD](Phase%202%20Documents/DFD%20-%20Cure%20Bike%20Management.pdf) · [Business rules](Phase%202%20Documents/Business%20Rules%20for%20Curve%20Electric%20E.pdf) · [Slides](Curve-Bike-Management-System.pptx)

> The database user passwords in `Admin-CreateUser.sql` and `Admin-Create Other User roles.sql` are placeholders; change them before running. The GUI reads its password from the `BIKE_DB_PASSWORD` environment variable.

Group Number - 15

Team Members : 
Shubham Bagwe
Siddhesh Sawant
Omkar Salian
Soham Chavan


# Project Database Setup

This project involves setting up a database environment with specific user permissions and configurations. Please follow the steps below to ensure the database is configured correctly.

## Prerequisites

- Oracle Database or compatible database environment.
- Access to an SQL client to execute `.sql` files.

## Setup Instructions

### Flow

1. **Run `Admin-CreateUser.sql`**
   - This script sets up the initial configuration by creating new user BikeUser and grants required permissions to the 'BikeUser' user. (Use Admin User)

2. **Run `BikeUser-DDL Script.sql`**
   - This script creates necessary tables. (Use newly created BikeUser)

3. **Run `Admin-GrantBikeUser.sql`**
   - This script grants insert, select, update, delete to 'BikeUser' user. (Use Admin User)

4. **Run `BikeUser-DML Script.sql`**
   - This script inserts data into tables. (Use BikeUser)

5. **Run `BikeUser-Run Package Files`**
   - This script inserts packages for the tables. (Use BikeUser)

6. **Run `Admin-Create Other User roles.sql`**
   - This script create other users and grants then create session and create view permissions. (Use Admin User)

7. **Run `BikeUser-Grant DataViewerUser.sql`**
   - This script grants the neccessary role-specific permissions to the specific user role. (Use BikeUser)

8. **Run `DataViewerUser - Views`**
   - This script creates the role-specific views. (Use DataViewer User)


## Roles

Admin role - System Admin
App Admin role - BikeUser
Business Analyst role - DataViewerUser

## Files for Presentation (Not to be run)
Bike_Maintenance_Test case.sql Customer_PKG_Test_Case.sql DBMS_Scheduler.sql Rental_PKG_Test_Case.sql Reports.sql Testcases.sql

### Notes

- Ensure that each script is run in the specified order to avoid permission issues.
- If any script fails due to missing tables or objects, please check if the previous scripts executed successfully.
- The scripts are designed to handle exceptions for missing tables, so if certain tables are not found, the script will continue without error.

## Troubleshooting

- **Permission Errors:** Ensure that each script is run in the correct order. Missing permissions can result if scripts are run out of sequence.
- **Table Not Found Errors:** If certain tables do not exist, the scripts are designed to skip permissions for them without causing the process to halt.
