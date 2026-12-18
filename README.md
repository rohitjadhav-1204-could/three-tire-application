# AWS Three-Tier Architecture – Student Application Deployment

## Project Overview

This project demonstrates the deployment of a Java-based Student Application using AWS Three-Tier Architecture.

The infrastructure was configured using AWS services such as Amazon VPC, EC2, NAT Gateway, Internet Gateway, and Amazon RDS for MariaDB.

The Student WAR application was provided by the course instructor. My work focused on AWS infrastructure setup, server configuration, application deployment, and database connectivity.

## Architecture

```text
                 Internet
                    |
             Internet Gateway
                    |
             Public Subnet
                    |
             Proxy Server (EC2)
                  Nginx
                    |
             Private Subnet 1
                    |
             App Server (EC2)
             Java + Tomcat
                    |
             Private Subnet 2
                    |
             Amazon RDS
               MariaDB
```

## AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Elastic IP
- Route Tables
- Security Groups
- Amazon EC2
- Amazon RDS (MariaDB)

## Technologies Used

- Linux
- Nginx
- Java
- Apache Tomcat
- MariaDB
- Git
- GitHub

## Project Implementation

### 1. VPC Configuration
- Created a custom VPC.
- Created public and private subnets.
- Configured Internet Gateway.
- Configured NAT Gateway and Elastic IP.
- Created and associated route tables.

### 2. EC2 Configuration

**Proxy Server**
- Launched EC2 in the public subnet.
- Installed and configured Nginx.
- Configured reverse proxy.

**Application Server**
- Launched EC2 in a private subnet.
- Installed Java and Apache Tomcat.
- Deployed the instructor-provided Student WAR application.

### 3. Database Configuration
- Created Amazon RDS for MariaDB.
- Created database named `studentapp`.
- Created the `students` table.
- Configured application database connectivity.

### 4. Nginx Reverse Proxy
Configured Nginx to forward incoming HTTP requests to the Tomcat application server.

### 5. Application Deployment
Deployed the instructor-provided `student.war` application on Apache Tomcat.

## Database Table

Table Name: `students`

Columns:
- student_id
- student_name
- student_addr
- student_age
- student_qual
- student_percent
- student_year_passed

## Learning Outcomes

- AWS VPC and networking configuration.
- EC2 instance deployment.
- Nginx reverse proxy configuration.
- Java application deployment using Apache Tomcat.
- Amazon RDS MariaDB connectivity.
- Three-Tier Architecture implementation.

## Acknowledgement

Thanks to Fortune Cloud Technologies and the course instructor for their guidance and for providing the Student WAR application used in this project.

## Author

**Rohit Jadhav**

BCA Graduate | AWS & Cloud Computing Learner
