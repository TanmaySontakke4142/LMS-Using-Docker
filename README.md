LMS Using Docker

A web-based Learning Management System (LMS) designed to simplify the management of students, teachers, courses, payments, and academic activities. The project uses Docker to make application deployment and environment management easier.

🚀 Features
Admin Dashboard – Manage and monitor the learning management system.
Student Management – Add, manage, and view student information.
Teacher Management – Manage faculty and teacher details.
Course Management – Create and manage courses.
Student Dashboard – Access student-related information and courses.
Payment Management – Manage student payments and payment records.
Salary Management – Manage staff salary information.
Quiz Module – Support quiz-related academic activities.
Certificate Management – Manage student certificates.
Authentication – Login and protected application routes.
Docker Support – Containerized deployment environment.
🛠️ Tech Stack
Technology	Purpose
React.js	Frontend development
JavaScript	Application logic
HTML5	Web structure
CSS3	Styling
PHP	Backend functionality
MySQL	Database management
Docker	Containerization
Vite	Frontend build tool
ESLint	Code quality
📁 Project Structure
text
LMS-Using-Docker/
│
├── public/
│   └── icons.svg
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── context/
│   ├── layouts/
│   ├── pages/
│   │   ├── admin/
│   │   └── student/
│   ├── api/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── schema.sql
├── package.json
├── package-lock.json
├── vite.config.js
├── eslint.config.js
└── index.html

⚙️ Installation and Setup
1. Clone the repository
bash
git clone https://github.com/TanmaySontakke4142/LMS-Using-Docker.git

2. Navigate to the project directory
bash
cd LMS-Using-Docker

3. Install dependencies
bash
npm install

4. Start the development server
bash
npm run dev

5. Open in browser
text
http://localhost:5173

🐳 Docker Setup

If Docker configuration is included in the project, build and run the application using:

bash
docker compose up --build


To stop the containers:

bash
docker compose down

🗄️ Database Setup
Install and configure MySQL.
Create the required database.
Import the schema.sql file.
Configure the database connection in the backend.
Start the application.
🔐 Security
Keep database credentials and API keys private.
Do not upload authentication cookies or session tokens.
Use environment variables for sensitive configuration.
Configure appropriate authentication and authorization.
👨‍💻 Author

Tanmay Sontakke

GitHub: [@TanmaySontakke4142](https://github.com/T
