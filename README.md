# 🎓 Student Management Web Application using 2-Tier Architecture on AWS

## 📌 Project Overview

This project demonstrates the deployment of a Java-based Student Management Web Application using **2-Tier Architecture on AWS**.

The application is hosted on an Amazon EC2 instance using Apache Tomcat Server, while student information is stored in an Amazon RDS MySQL database.

Users can enter and manage student information through a web interface, and the application stores the submitted records in the RDS database.

## 🏗️ Architecture

The project follows a 2-Tier Architecture:

**Tier 1 – Application Tier**
- Amazon EC2
- Amazon Linux
- Apache Tomcat 9
- Java Web Application
- JDBC Connectivity

**Tier 2 – Database Tier**
- Amazon RDS
- MySQL Database
- Student Database (`studentapp`)
- Students Table

### Architecture Diagram

```text
              INTERNET
                  |
                  |
                  v
          Web Browser
                  |
                  |
                  v
          Amazon EC2 Instance
             (Amazon Linux)
                  |
                  |
                  v
          Apache Tomcat 9
                  |
                  |
                  v
        Student Management App
                  |
                  |
                  v
             JDBC Driver
                  |
                  |
                  v
           Amazon RDS
             (MySQL)
                  |
                  |
                  v
          Student Database
             (studentapp)
                  |
                  |
                  v
             Students Table
```

## 🛠️ Technologies & AWS Services

| Technology | Purpose |
|---|---|
| AWS EC2 | Application hosting |
| Amazon RDS | Managed database |
| Amazon Linux | Server operating system |
| Apache Tomcat 9 | Java application server |
| Java | Application backend |
| JSP | Web pages |
| JDBC | Database connectivity |
| MySQL | Database management |
| Security Groups | Network access control |
| Linux | Server administration |

## 🚀 Project Implementation

### Step 1: Create Amazon RDS Database
- Created an Amazon RDS database.
- Selected MySQL/MariaDB engine.
- Configured database credentials.
- Configured database security group.
- Copied the RDS endpoint.

### Step 2: Configure EC2 Security Group
Configured inbound rules:

| Type | Port |
|---|---|
| SSH | 22 |
| Custom TCP (Tomcat) | 8080 |

Allowed MySQL traffic on port 3306 from the EC2 security group in the RDS security group.

### Step 3: Launch EC2 Instance
- Launched an Amazon Linux EC2 instance.
- Connected to EC2 using SSH.
- Updated and prepared the Linux environment.

### Step 4: Connect EC2 to RDS
Installed the MySQL client and tested the database connection.

```bash
mysql -h RDS-ENDPOINT -u admin -p
```

Created the database:

```sql
CREATE DATABASE studentapp;
USE studentapp;
```

Created the students table:

```sql
CREATE TABLE students (
    student_id INT NOT NULL AUTO_INCREMENT,
    student_name VARCHAR(100) NOT NULL,
    student_addr VARCHAR(100) NOT NULL,
    student_age VARCHAR(3) NOT NULL,
    student_qual VARCHAR(20) NOT NULL,
    student_percent VARCHAR(10) NOT NULL,
    student_year_passed VARCHAR(10) NOT NULL,
    PRIMARY KEY (student_id)
);
```

### Step 5: Install Java and Apache Tomcat

Installed Java and downloaded Apache Tomcat 9 binary distribution.

Extracted Tomcat under `/opt`.

### Step 6: Deploy Student Application

- Deployed the Student Management WAR application.
- Configured Apache Tomcat.
- Started the Tomcat server.
- Accessed the application through the EC2 public IP and port 8080.

### Step 7: Configure JDBC Connectivity

- Downloaded MySQL Connector/J.
- Added the JDBC driver to the Tomcat `lib` directory.
- Configured database connectivity in Tomcat `context.xml`.
- Connected the Java application to Amazon RDS.

### Step 8: Test Application

- Opened the Student Management web application.
- Entered student information.
- Submitted student records.
- Verified the stored records in MySQL.

```sql
USE studentapp;
SELECT * FROM students;
```

## 📂 Project Structure

```text
AWS-Student-Management-2-Tier-Architecture/
│
├── application/
│   ├── META-INF/
│   ├── WEB-INF/
│   ├── index.jsp
│   ├── home.jsp
│   └── NewFile.jsp
│
├── database/
│   └── student-table.sql
│
├── screenshots/
│
├── .gitignore
└── README.md
```

## 🔐 Security Considerations

- Used AWS Security Groups to control network access.
- Configured database access from the application server.
- Kept database credentials out of the public GitHub repository.
- Excluded private SSH keys and sensitive configuration files.

## 🎯 Key Learning Outcomes

Through this project, I gained practical experience in:

- AWS EC2 instance creation and management.
- Amazon RDS database configuration.
- Linux server administration.
- Apache Tomcat installation and configuration.
- Java web application deployment.
- JDBC and MySQL connectivity.
- AWS Security Group configuration.
- Troubleshooting application and server logs.
- Implementing 2-Tier Architecture on AWS.

## 👩‍💻 Author

**Monali Rajput**

GitHub: https://github.com/monalirajput

## ⭐ Conclusion

Successfully implemented a Student Management Web Application using AWS 2-Tier Architecture.

This project provided practical exposure to AWS cloud infrastructure, Linux administration, Java application deployment, and database connectivity.
