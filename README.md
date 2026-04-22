QuickLoan - Your Trusted Financial Partner
A web-based loan application platform built and deployed on AWS infrastructure.

📋 Features

Home page with loan products showcase
Online loan application form
Form data stored in MySQL database
Responsive design

🏗️ Tech Stack
LayerTechnologyWeb ServerNginxBackendPHPDatabaseMySQL (AWS RDS)StorageAWS S3 (images)HostingAWS EC2 (Amazon Linux)
💰 Loan Products

Home Loans
Gold Loans
Vehicle Loans
Personal Loans

☁️ AWS Services Used

EC2 - Application server (Amazon Linux)
RDS - MySQL database (quickloan_db)
S3 - Static image storage (batch13-wakad bucket)

🗄️ Database Schema
sqlCREATE TABLE applications (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    contact VARCHAR(15),
    email VARCHAR(100),
    loan_type VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
📁 Project Structure
public/
├── index.html              # Home page
├── styles.css              # Stylesheet
├── apply.php               # Loan application form
└── submit_application.php  # Form submission handler

includes/
└── db_connect.php          # Database connection
⚙️ Setup Instructions
1. Clone the repository
bashgit clone https://github.com/Ravina2342003/QuickLoan-Application.git
2. Configure database connection
Edit includes/db_connect.php:
php$host = "your-rds-endpoint";
$user = "admin";
$password = "your-password";
$database = "quickloan_db";
3. Deploy to EC2
bashsudo cp -r public/ /usr/share/nginx/html/
sudo systemctl restart nginx
👩‍💻 Author
Ravina Deore

GitHub: @Ravina2342003
Email: ravinadeore5@gmail.com
