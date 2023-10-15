# Software Requirements Specification Wiki (SRS) for IE Bank Corp Account Management System

## 1.0 Introduction

### Product Description:
The IE Bank Corp is developing a bank account management system to modernize and streamline its services. This software will:

Allow users to view and manage their bank account details online.
Enable the addition of a country field for bank accounts.
Facilitate User Acceptance Testing (UAT) for stakeholders.
The software is being developed to meet the rising demand for online banking facilities and to incorporate new features requested by business analysts.

## 2.0 Team Members

(Here, you would typically list the names, titles, and roles of the project team members. For the sake of this example, I'll make up some roles.)

Jane Doe: Project Manager - Oversees the entire project, ensuring milestones are met.
John Smith: Lead Developer - In charge of the development team, ensures code quality and functionality.
Alice Brown: QA Engineer - Handles testing, ensures the software meets quality standards.
Bob Green: Infrastructure Specialist - Manages deployment, cloud resources, and infrastructure-related tasks.

## 3.0 Assumptions, Constraints, Schedule, and Design

### 3.1 Assumptions

The software will be deployed on a robust cloud platform (Azure).
Necessary hardware/software platforms will be available.
The team will have access to all required tools and technologies.
Continuous developments in technology will be incorporated as needed.

### 3.2 Constraints

The software needs to comply with banking standards and regulations.
Development is constrained by the given schedule and budget.
The chosen programming language is Python (for backend) and JavaScript (for frontend).
There are specific security requirements to ensure the safety of user data.

### 3.3 Schedule
(Here, you would typically provide a detailed schedule of tasks, milestones, and deliverables. This is a mock schedule for the sake of example.)

Task 1: Set up development environment - Date: 01/01/2023
Milestone 1: Initial prototype ready - Date: 15/01/2023
Task 2: Implement the 'country' field for bank accounts - Date: 20/01/2023
Milestone 2: UAT environment setup - Date: 01/02/2023

## 4.0 General System Description

### 4.1 System Context
The bank account management system is a standalone web application designed to operate within the infrastructure of IE Bank Corp. It communicates with a database for data storage and retrieval, and integrates with Azure for deployment and cloud functionalities.

### 4.2 System Environments and Modes
The system will operate in various environments:

Development: Where new features and fixes are developed and initially tested.
User Acceptance Testing (UAT): A pre-production environment that mimics the live setting for stakeholders to validate functionality.
Production: The live environment accessible by the end-users.
Modes of operation include:

Normal: Standard operations like account viewing, management, etc.
Maintenance: When updates are applied or routine checks are performed.
Recovery: In the event of failures or issues, the system switches to this mode to safeguard data and functionalities.

### 4.3 User Characteristics
End-users of the system are bank account holders of IE Bank Corp. Their interactions include:

Browsing their account details.
Modifying account information, such as adding a country to their bank account data.
Using a user-friendly interface designed for a wide range of users, from tech-savvy to beginners.

### 4.4 Operational Scenarios

Normal Operation: A user logs in, views their account details, adds/edits the 'country' field, and logs out.
Maintenance Mode: Regular updates are applied, and users might experience brief downtimes. They are notified in advance.
Disaster Recovery: In case of a major issue or failure, the system switches to a safe mode, ensuring data integrity and availability.
### 4.5 Standards, Procedures, and Processes Used in this Project

Coding Standards: Adherence to PEP 8 for Python and ES6 standards for JavaScript.
Documentation Procedures: Use of Markdown and wikis for documenting both code and processes.
Review Standards: Periodic code reviews using GitHub's pull request mechanism.

### 5.0 Functional Requirements

Homepage Display: On accessing the root URL, users should view a homepage.
Country Field Addition: Users should be able to add/edit a 'country' field in their bank account details.
User Authentication: Secure login and logout functionalities.

### 6.0 Interface Requirements

User Interface: Responsive web interface compatible with various devices.
Database Interface: Secure and efficient communication with the SQLite (local) and Azure PostgreSQL (production) databases.
Cloud Interface: Integration with Azure for deployment, storage, and other cloud functionalities.

### 7.0 Data Management

Primary data sources include user inputs and the database. Data retention policies are in line with banking regulations, and archival processes are in place for historical data.

## 8.0 Non-Functional / Operational Requirements

### 8.1 Security, Availability, Reliability, Recoverability, and Business Continuity

Security: User data will be encrypted both in transit and at rest. Authentication mechanisms will be in place to ensure only authorized users can access their account details.
Availability: The application will be hosted on Azure, ensuring high availability with uptime guarantees of 99.9%.
Reliability: Regular backups and rigorous testing ensure that the system functions reliably under various scenarios.
Recoverability: In the event of a failure, the system can quickly revert to the most recent backup, ensuring minimal data loss.
Business Continuity: Plans are in place to ensure service continuity even in the event of unforeseen circumstances, such as natural disasters.

### 8.2 Maintenance and Support
A dedicated support team will address user queries and technical issues. Regular maintenance windows will be communicated to users in advance.

### 8.3 Performance, Capacity, and Scalability

Performance: The system is optimized for quick response times and seamless user experience.
Capacity: Designed to handle the current customer base of IE Bank Corp with provisions to accommodate growth.
Scalability: The architecture allows for easy scalability, ensuring the system can handle increased loads without performance degradation.
8.4 Technical Reviews, Audits, and Walk-Through
Regular technical reviews will ensure code quality. Audits will be conducted to ensure compliance with banking regulations and best practices.

## 9.0 Software Modeling

### 9.1 Use Case and Sequential Model

Use Case Name: Add Country to Account
Summary: Users can add a country to their bank account details.
Basic Flow:

User logs in.
Navigates to 'Edit Account Details'.
Adds/edits the 'country' field.
Saves changes.
System validates and updates the account details.
User receives a confirmation.
9.2 Class Model
(Here, you would incorporate the class diagrams and models for the software. For this example, we're providing a description.)
The system will have classes representing Users, Accounts, Transactions, and more. Relationships and methods will be defined for operations like login, account modification, etc.

## 10.0 SQA Requirements

### 10.1 Quality Plan

Change Control: Any changes to the project scope or features will undergo a review process and will be documented.
Configuration Management: Use of Git and GitHub to track different versions of the software.
Release Control: Rigorous testing ensures that only well-tested and validated features make it to the production environment.
Testing Description: Use of unit tests and functional tests to ensure software quality.
Defect Tracking: Bugs and issues will be tracked using GitHub's issue tracker.

### 10.2 Test Plan

The software will undergo various testing phases:

Unit Testing: To test individual components.
Integration Testing: To test the interaction between different components.
UAT: Where stakeholders validate the functionality.

### 10.3 Testing Schedule

(Here, you'd provide a detailed schedule of testing milestones and phases. This is a mock schedule for the sake of example.)

Unit Testing Start: 10/02/2023
Integration Testing Start: 15/02/2023
UAT Start: 20/02/2023
Final Release: 01/03/2023

### 10.4 Documentation Plan

Documentation will include:

User Manual: With installation instructions and FAQs.
Developer's Guide: Detailing code structure, classes, and methodologies.
API Documentation: For backend endpoints.

### 10.5 Delivery, Installation, and Acceptance

Software will be delivered via GitHub. Installation processes will be documented in the User Manual. Acceptance will be based on successful UAT and stakeholder approval.

## 11.0 Appendices
(Any additional information, references, or acknowledgments can be added here.)
