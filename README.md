🎯 Donation & Charity Management Portal

A full-stack web application designed to connect donors and NGOs through a centralized platform for managing and tracking charitable donations such as funds, food, clothes, and other essential resources.

The platform provides a structured workflow for donation requests, contributions, pickup scheduling, status tracking, and role-based access.

⸻

📌 Project Objective

The main objective of the Donation & Charity Management Portal is to provide a secure, transparent, and user-friendly platform where:

* Donors can browse and contribute to active donation requests.
* NGOs can create and manage donation requests.
* Donors can schedule pickups for physical donations.
* NGOs can manage and approve received contributions.
* Administrators can monitor platform activity and donation records.

The project focuses on transparency, usability, security, and real-world charity management workflows.

⸻

👥 User Roles

🧑‍💼 Donor

Donors can:

* Register and log in to the platform.
* Browse active donation requests.
* Contribute to donation requests.
* Schedule pickups for physical donations.
* Track donation status.
* View their donation history.

🏢 NGO

NGOs can:

* Register and manage their organization profile.
* Create donation requests.
* Update existing donation requests.
* Cancel donation requests.
* Manage pickup schedules.
* Approve received contributions.
* Track donation status.

👑 Admin

Administrators can:

* Monitor registered donors and NGOs.
* Manage donation records.
* Monitor platform activity.
* View donation statistics and analytics.
* Manage users and system activities.

⸻

🔑 Core Features

* 🔐 Secure user authentication and authorization
* 👥 Role-based access control
* 📢 Donation request creation and management
* 💰 Donation contribution management
* 📦 Physical donation management
* 🚚 Pickup scheduling
* 📊 Donation status tracking
* 🖼️ Image upload support
* ✅ Form validation
* ⚠️ Error handling and user-friendly messages
* 📱 Responsive user interface
* 🔒 Password hashing and JWT authentication
* 🤖 Help chatbot for basic user guidance
* 📩 OTP-based verification support

⸻

🛠️ Technology Stack

Frontend

* Angular
* HTML5
* CSS3
* JavaScript / TypeScript
* Angular Material

Backend

* Node.js
* Express.js
* TypeScript

Database

* MySQL

Authentication & Security

* JSON Web Token (JWT)
* bcrypt
* OTP-based verification

Other Tools & Libraries

* Multer
* Git
* GitHub
* npm

⸻

🏗️ Project Architecture

Donation-Charity-Management-Portal/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── angular.json
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── src/
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── middleware/
│   ├── uploads/
│   ├── package.json
│   └── ...
│
├── README.md
└── .gitignore

The exact folder structure may vary depending on the current implementation of the project.

⸻

▶️ How to Run the Project

1️⃣ Clone the Repository

git clone https://github.com/rajagopalan2225-rgb/donation-charity-management-portal.git

Move into the project directory:

cd donation-charity-management-portal

⸻

2️⃣ Backend Setup

Navigate to the backend folder:

cd backend

Install the required dependencies:

npm install

Start the development server:

npm run dev

The backend server runs on:

http://localhost:3000

⸻

3️⃣ Frontend Setup

Open another terminal and navigate to the frontend:

cd frontend

Install dependencies:

npm install

Start the Angular development server:

ng serve

The frontend application runs on:

http://localhost:4200

⸻

🔐 Environment Configuration

Create a .env file inside the backend directory.

Example:

PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=donation_portal
JWT_SECRET=your_secret_key

⚠️ Important

Do not upload your .env file to GitHub if it contains passwords, database credentials, API keys, or other secrets.

Add the following to .gitignore:

.env
node_modules/

⸻

🗄️ Database Configuration

The project uses MySQL as the database.

Create a database:

CREATE DATABASE donation_portal;

Configure the database credentials in the backend .env file:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=donation_portal

Make sure the MySQL server is running before starting the backend.

⸻

🔄 Donation Workflow

The general donation workflow is:

Donor
   ↓
Browse Donation Requests
   ↓
Select Donation
   ↓
Make Contribution
   ↓
Schedule Pickup
   ↓
NGO Receives Contribution
   ↓
NGO Approves Contribution
   ↓
Donation Completed

Donation Status

The system supports different donation states:

Pending
   ↓
Confirmed
   ↓
Completed

⸻

🧪 Validation & Error Handling

The application includes validation and error-handling mechanisms such as:

* Mandatory field validation
* Donation amount validation
* Pickup date validation
* Future-date validation for pickup scheduling
* Authentication validation
* Authorization checks
* Proper HTTP status codes
* User-friendly success messages
* User-friendly error messages
* Graceful handling of optional features

⸻

🔒 Security Features

The application focuses on protecting user and donation information through:

* JWT-based authentication
* Password hashing using bcrypt
* Role-based authorization
* Protected API endpoints
* Environment-based configuration
* Input validation
* Secure authentication workflows

⸻

🎓 Extra Features

The project also includes several value-added features:

📱 Responsive Design

The application is designed to work across:

* Desktop
* Laptop
* Tablet
* Mobile devices

🤖 Help Chatbot

A chatbot can provide users with basic guidance regarding:

* Donations
* Requests
* Pickup scheduling
* General platform usage

📩 OTP Verification

OTP-based verification can be used to improve account security and login verification.

🖼️ Image Upload

NGOs can upload images related to donation requests using Multer-based file handling.

⸻

🚀 Future Enhancements

The following features can be added in future versions:

* 💳 Online payment gateway integration
* 📧 Email notifications
* 📱 SMS notifications
* 📊 Advanced admin analytics dashboard
* 📍 Location-based NGO and donor matching
* 📱 Dedicated mobile application
* 🔔 Real-time donation notifications
* ☁️ Cloud deployment
* 🤖 AI-powered donation recommendations

⸻

👥 Team Collaboration

The project can be developed collaboratively with responsibilities divided across:

* Frontend development
* Backend API development
* Database design
* Authentication and authorization
* UI/UX design
* Integration
* Testing
* Deployment

Git and GitHub are used for source-code management and collaboration.

⸻

📚 Learning Outcomes

Through this project, the following concepts are demonstrated:

* Full-stack web development
* Angular application development
* REST API development
* Node.js and Express.js
* TypeScript
* MySQL database management
* Authentication and authorization
* JWT implementation
* Role-based access control
* File upload handling
* API integration
* Git and GitHub
* Software architecture
* Form validation
* Error handling

⸻

📄 License

This project is developed for academic, educational, and learning purposes.

⸻

⭐ Conclusion

The Donation & Charity Management Portal demonstrates the implementation of a real-world full-stack web application for managing charitable activities.

By connecting donors and NGOs through a centralized platform, the system aims to improve transparency, accessibility, donation tracking, and overall management of charitable contributions.

The project showcases practical skills in Angular, Node.js, Express.js, TypeScript, MySQL, authentication, REST APIs, and Git/GitHub.

⸻

🔗 Repository

GitHub:
https://github.com/rajagopalan2225-rgb/donation-charity-management-portal

⸻

👨‍💻 Developed By

Rajagopalan

B.Tech Information Technology
Donation & Charity Management Portal
