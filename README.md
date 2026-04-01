School Management System - User Story
This document outlines the user story for a School Management System (SMS) where multiple schools have multiple classes, each class has a teacher, and students can be added to classes. The system is designed for two primary user roles: Teacher and Student. It also includes details of the data model, login, and CRUD operations for students.
School Information (CRUD data)
This section defines the static data for each school in the system. CRUD operations are needed for school information. Each school has the following attributes:
• School Name
• School Address
• City
• State
• Postcode
Class Information (CRUD data)
This section defines the static data for each class in the system. CRUD operations are needed for class information. Each class has the following attributes:
• Class Name
• Class Code (optional)
• Teacher First Name
• Teacher Last Name
• Teacher Email (optional)
• School ID (Foreign Key)
Student Information (CRUD operations required)
The system allows CRUD operations for student information. The following attributes define a student:
• First Name
• Last Name
• Email
• Date of Birth
• Gender (Male/Female)
• Class ID (Foreign Key)
Login System (Students & Teachers)
Both students and teachers are required to log in to the system. The login API should include the following fields:
• Email/Username
• Password (Password Rules: Minimum 8 characters, At least 1 uppercase letter, At least 1 special character)
Teacher Role & Functionalities
The teacher role includes managing the class and students under their supervision. Teachers can perform the following actions:
• View and manage their class information (class name, students)
• Add and remove students from the class (1 student per class only)
• Swap students between classes
• Assign rewards to students, 
·  Swap students between classes. When a student is swapped from one class to another, the points assigned to them in the original class will remain unchanged. 
·  Assign rewards to students. When points are assigned by the teacher, the new points will be added to the points the student already has from the previous class. 
• Activate or deactivate student accounts
• View the student's details, including the school, class, teacher, and rewards
Student Role & Functionalities
Students can log in to view their class and teacher information. The following functionalities are available for students:
• View their class details
• View teacher's information (name, email, etc.)
• View assigned rewards
• View their school and class details
