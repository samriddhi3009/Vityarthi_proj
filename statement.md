Problem Statement
Design and implement a console-based Java application called Campus Course Records Manager (CCRM) that allows an institute to manage:

Students: Create, update, list, and deactivate students. Each student has an ID, registration number, full name, email, status, enrolled courses, and date fields (using Java DateTime API). The application should be able to print a student profile and transcript.

Courses: Create, update, list, and deactivate courses. Each course includes code, title, credits, instructor, semester, and department. Provide search and filter options (by instructor, department, semester) using the Stream API.

Enrollments and Grades: Enroll and unenroll students in courses, with business rules (e.g., max credits per semester). Record marks, compute letter grades and GPA, generate transcripts using enum for semesters (SPRING, SUMMER, FALL) and grades (S, A, B, C, F).

File Operations: Import and export student and course data from simple CSV-like text files, export current data, and provide a backup function that copies data to a timestamped folder using NIO.2 APIs. Include a recursive utility to compute and print the total size of the backup directory.

CLI Workflow: Provide a menu-driven console interface for all operations, demonstrating decision and loop constructs (if, switch, while, for, break, continue, etc.).

The application must be structured with clear packages and demonstrate principles of Object-Oriented Programming including encapsulation, inheritance, abstraction, and polymorphism. You must use robust exception handling, modern IO (NIO.2), streams, DateTime API, interfaces, abstract classes, nested classes, enums, lambdas, recursion, and at least two design patterns (Singleton and Builder).
