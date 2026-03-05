Practical Activity Assessment 1: Demonstrating a Working Subsystem
 
Student Information (Sample)
●	Student Name: Ana Mae Castillon, Earl Jude Dice, Edito Mantac, Rojen Bolido
●	Course / Section: BSCS 3-B
●	Programming Language: HTML, CSS, JavaScript, and MySQL
●	Testing Framework: Manual Testing
●	Repository: https://github.com/shiyerra/Incident-Report-System-for-CDRRMO.git
 
1.	Research Foundation & Feasibility Study
Selected Software Problem
The selected software problem is the development of an Emergency Report Validation Subsystem for the City Disaster Risk Reduction and Management Office (CDRRMO) Web-Based Public Emergency Reporting System.
This subsystem is responsible for validating emergency reports submitted by the public before they are accepted by the system. It ensures that required information such as incident type, location, and description are complete and valid, helping reduce false, incomplete, or unusable reports.
The subsystem operates independently from the full web system and focuses only on report validation logic.
Fundamental Research Question
How can an emergency report validation subsystem be designed and tested to ensure that submitted public emergency reports are complete, accurate, and reliable using basic software engineering and testing principles?

Key Requirements
●	Accept emergency report input from users.
●	Validate required fields (incident type, location, description).
●	Reject incomplete or invalid reports.
●	Return clear validation results (accepted or rejected).
●	Be testable as an independent subsystem.

Constraints
●	Limited user technical knowledge.
●	Multilingual input issues.
●	Possibility of duplicate or prank reports.
●	Lack of real-time verification.

Feasibility Study
●	Technical Feasibility: The system can be developed using common web technologies such as HTML, CSS, JavaScript, and MySQL. HTML and CSS will be used to create the structure and design of the user interface, while JavaScript will provide client-side validation and interactive features for the emergency report form. PHP will handle server-side processing and validation of submitted reports, ensuring that required fields are properly checked before the data is accepted. MySQL will serve as the database for storing and managing emergency report records.
The report validation subsystem can function as an independent module that processes form inputs and verifies their completeness and correctness. This modular approach allows the validation logic to be tested separately before integrating it into the full web-based emergency reporting system.
●	Time Feasibility: The subsystem can be developed within the recommended 3–4 weeks using commonly available tools such as Visual Studio Code, XAMPP or WAMP for running MySQL locally, and Git for version control. Because the subsystem focuses mainly on input validation and database interaction, development can be completed efficiently without requiring specialized hardware or complex infrastructure.

●	Risk: Potential risks include the submission of incomplete or incorrect emergency reports due to weak validation rules, duplicate or prank reports from users, and possible system downtime caused by internet connectivity issues. Security risks such as unauthorized or malicious submissions may also occur. These risks can be minimized through stronger input validation, database checks for duplicate entries, proper testing procedures, and future implementation of authentication and verification mechanisms.
Testing Framework
●	Manual Testing – Checking system functionality by manually submitting reports and verifying the results.
●	Browser Testing – Ensuring the system works correctly across different web browsers.
●	Unit Testing in JavaScript – Testing individual validation functions to verify that input fields are properly validated before submission.


 

2.	Environment & Workflow Setup
Development Environment
●	OS: Windows 10 Pro
●	IDE: VS Code
●	PHP Version: 8.x
●	Git Version: 2.x
●	MySQL Version: 8.x
●	XAMPP Server 
●	Testing Framework: Manual Testing, Browser Testing, Unit Testing in JavaScript 
●	

Git Workflow Evidence
●	Initialized Git repository
●	Created .gitignore file
●	Used feature branches (feature-tests, feature-core)
●	Regular commits with meaningful messages
● 

 
3.	Project Structure

 

4.	Subsystem Design & Implementation
Description
The subsystem developed for the City Disaster Risk Reduction and Management Office (CDRRMO) Web-Based Public Emergency Reporting System focuses on the Incident Report Submission and Validation Module.
This module allows users to submit emergency incident reports through a web form. The system validates the required information such as incident type, location, and description before storing the report in the database.
The subsystem is implemented using HTML for structure, CSS for styling, JavaScript for validation logic, and MySQL for data storage.
To maintain clarity and modularity, the subsystem separates user interface, validation logic, and database interaction.
FUNCTIONALITY
•	Collects incident information from users.
•	Checks if required fields are filled correctly.
•	Saves validated reports into the database.

 
5.	Testing & Test-Driven Development Practice
Testing Strategy
●	Black-box testing: Submit the incident report form with different inputs (complete and incomplete fields) and verify if the system correctly shows validation messages or generates the incident report receipt.
●	White-box testing: Examine the internal JavaScript functions such as changeCount(), pinLocation(), and the form submit validation logic to ensure the conditions, counters, and location functions execute correctly and produce the expected outputs.


6.	Integration & Version Control Workflow

 

7.	Demonstration Summary
Demo Highlights

•	Successfully login and out of all users The system verified secure access and session termination for all user roles, ensuring that the incident dashboard remains secure and restricted to authorized personnel.
•	System records incident data efficiently The CDRRMO subsystem successfully captured, processed, and stored emergency reports in real-time, proving it can handle the high-speed requirements of disaster management.
•	All tests executed successfully Every functional component of the website—from form submissions to navigation—was tested thoroughly and performed without errors.
 

Challenges Encountered
The team experienced challenges with input validation, database connection issues, browser compatibility, handling duplicate reports, and managing version control during development.

Lessons Learned
The project taught us the importance of proper project structure, regular testing, effective use of version control, and creating clear validation to improve system reliability and usability.
 
8.	Conclusion

The Emergency Report Validation Subsystem was successfully developed to validate and manage emergency incident reports by ensuring that required information is complete and accurate before being stored in the database. Through the use of HTML, CSS, JavaScript, PHP, and MySQL, the subsystem demonstrated the practical application of software development, validation techniques, testing practices, and version control. Overall, the project achieved its objective of creating a functional and reliable module that can support the CDRRMO emergency reporting system and serve as a foundation for future system improvements.

 
Deliverables Summary
1.	Research & Feasibility Document (PDF)
2.	Source Code Repository (Git link)
3.	Unit Test Files
4.	Test Coverage Report
5.	README File
6.	Demonstration (live or video)
 
Marking Rubric (Summary)
Criteria	Weight
Research & Feasibility	15%
Environment & Git Setup	15%
Subsystem Implementation	25%
Testing & TDD Practice	25%
Integration Workflow	10%
Demonstration & Reflection	10%
Total	100%
 
Notes to Students
•	Focus on quality over size
•	A simple, well-tested subsystem scores higher than a complex but poorly tested one
•	Commit early and commit often
•	Testing evidence is as important as working code
 
EndofPracticalActivityAssessment1
