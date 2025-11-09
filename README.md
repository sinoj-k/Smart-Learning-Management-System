📚 Smart Learning Management System (Smart LMS)
A web-based Smart Learning Management System (Smart LMS) built with Java Spring Boot to manage online courses, assessments, user roles, and performance tracking. The system supports Admins, Instructors, and Students, offering features such as course creation, quizzes, assignments, attendance, and notifications.

🔧 Features
1. 👤 User Management
Role-Based Access Control: Admin, Instructor, and Student roles.

User Registration & Login: Secure authentication and access control.

Profile Management: View and update personal details.

2. 📘 Course Management
Course Creation: Instructors can create courses with media files (videos, PDFs).

Enrollment Management: Students enroll in courses; Instructors/Admins manage enrollments.

Attendance Tracking: OTP-based attendance for real-time session verification.

3. 📝 Assessments & Grading
Quiz Creation: Supports MCQs, True/False, and short answer questions.

Assignment Submission: Students can upload assignments for evaluation.

Grading & Feedback: Instructors provide grades and written feedback.

4. 📊 Performance Tracking
Track student progress through:

Quiz scores

Assignment submissions

Attendance records

5. 🔔 Notifications
System Alerts: Instant updates on enrollment, grades, and course events.

Email Notifications: Auto-generated emails for key actions (e.g., new grades, course updates).

6. 🌟 Bonus Features
Excel Report Generation: Export student performance using Apache POI.

Visual Analytics: Charts to visualize learning progress and course completion rates.

🛠️ Tech Stack
Component	Technology
Backend	Java Spring Boot (RESTful APIs)
Database	MySQL / PostgreSQL
Security	Spring Security (Role-based access)
Email Service	JavaMailSender
Testing	JUnit
Excel Reports	Apache POI
Build Tool	Maven
Frontend	Thymeleaf (Templating)

🚀 Getting Started
✅ Prerequisites
Java 17 or higher

MySQL or PostgreSQL

Maven

IDE (IntelliJ IDEA, Eclipse, etc.)

🖥️ Installation Steps
Clone the Repository

bash
Copy
Edit
git clone https://github.com/yourusername/Smart_Learning_Management_System.git
cd Smart_Learning_Management_System
Configure the Application

Set up your database.

Edit application.properties with DB credentials and mail settings.

Build & Run

bash
Copy
Edit
mvn spring-boot:run
Access the App

Visit: http://localhost:8080

🤝 Contributing
Fork the repository.

Create a new branch:

bash
Copy
Edit
git checkout -b feature-branch
Commit your changes:

bash
Copy
Edit
git commit -am 'Add new feature'
Push the branch:

bash
Copy
Edit
git push origin feature-branch
Open a Pull Request.