# Campus Course & Records Manager - Usage Guide

## Getting Started

1. Run the application by executing the `Main.java` class
2. Follow the menu prompts to navigate through the system

## Basic Operations

### Managing Students
- Onboarding New Students: We can enroll new students into the system, ensuring each one is assigned a unique identifier (ID) and a distinct registration number for tracking.

- Managing Student Records: You can easily update essential student information, such as correcting a name or changing a contact email address, to keep our records current.

- Handling Withdrawals and Leave: Students who leave the institution are never truly deleted; we simply deactivate their account (a "soft delete") so their historical data is preserved but they are no longer actively enrolled.

- Finding Specific Individuals: We allow you to search for any student using various criteria, such as name, ID, registration number, or even year of enrollment.

- Academic Performance Review: The system can quickly generate a student's full transcript, which includes all their completed coursework along with an automatic GPA calculatio

### Managing Courses
- Add courses with codes, titles, credits, instructors, semesters, and departments

- Update course information

- Deactivate courses

- Search courses by instructor, department, or semester

### Enrollment Management
- Smart Course Registration: Students can easily enroll in their chosen courses, but the system acts as a safety net. It automatically checks the credit limit (a maximum of 18 credits per semester) and will stop them from overloading their schedule.

- Simple Drop/Withdrawal: If a student needs to change their schedule, they can quickly unenroll or drop courses without hassle.

- Comprehensive Enrollment View: You can instantly view a complete list of all current course enrollments, giving you a clear, up-to-the-minute overview of who is taking what.

### Grade Management
- Record grades for students in courses

- View grade distribution statistics

## File Operations

### Importing Data
- Place CSV files in the `data` directory

- Use the import menu options to load students and courses from CSV files

- CSV format must match the sample files provided

### Exporting Data
- Export current data to CSV files for backup and external processing

- Exports include students, courses, enrollment information

### Backup Operations
- Automated, Timestamped Snapshots: The system will automatically create complete copies of all data, with each backup clearly labeled using a timestamp so you always know exactly when it was saved.

- Centralized Storage: All generated backups are securely filed in a single, easy-to-find location: the data/backups directory.

- Transparent Management: You have the ability to view the size of each backup and examine a detailed listing of every file it contains, allowing for clear storage oversigh

## Reports

- Top students by GPA
- Course enrollment statistics
- Department statistics

## Sample Data

The application includes sample data for testing:
- 8 sample students
- 8 sample courses

You can add more data through the menu system or by importing CSV files.