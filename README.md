
# 🛒 E-Commerce Web Application | Spring Boot, JSP & Hibernate

A full-stack Java-based E-Commerce Web Application developed using **Spring Boot, Spring MVC, JSP, Hibernate ORM, Spring Security, and MySQL**. The application follows a layered MVC architecture and provides separate functionalities for administrators and customers.

## 🚀 Project Overview

This project demonstrates the development of a Java-based e-commerce platform with structured backend architecture, database integration, and role-based access control.

The application separates business logic, database operations, and presentation logic into dedicated layers, making the codebase easier to maintain and extend.

## ✨ Key Features

### 👨‍💼 Admin Module
- Secure admin authentication.
- Admin dashboard.
- Add, update, and manage products.
- Manage product categories.
- View and manage customer information.
- Role-based access to administrative modules.

### 🛍️ Customer Module
- Customer registration and login.
- Secure user authentication.
- Browse available products.
- View and manage customer profiles.
- Access customer-specific pages.

### 🔐 Security Features
- Spring Security integration.
- Role-based authorization for ADMIN and USER.
- Protected administrative endpoints.
- CSRF protection for form submissions.
- Separate login pages for administrators and customers.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 11 |
| Backend Framework | Spring Boot 2.6.4 |
| Web Framework | Spring MVC |
| Security | Spring Security 5.x |
| ORM | Hibernate |
| Frontend | JSP, HTML, CSS, JavaScript |
| Template Technologies | JSTL |
| Database | MySQL 8 |
| Build Tool | Maven |
| Application Server | Embedded Apache Tomcat |
| CI/CD | Jenkins |

## 🏗️ Application Architecture

The application follows a layered MVC architecture.

```text
             Client Browser
                    |
                    v
             JSP Presentation
                    |
                    v
               Spring MVC
                    |
                    v
               Controllers
                    |
                    v
              Service Layer
                    |
                    v
                 DAO Layer
                    |
                    v
               Hibernate ORM
                    |
                    v
                 MySQL DB
```

### Architecture Components

- **Controller Layer:** Handles incoming HTTP requests and manages application navigation.
- **Service Layer:** Contains business logic and application workflows.
- **DAO Layer:** Handles database operations.
- **Model Layer:** Defines application entities and data structures.
- **Configuration Layer:** Manages Hibernate and Spring Security configurations.
- **Presentation Layer:** Uses JSP and JSTL for server-side rendering.

## 📁 Project Structure

```text
E-commerce-project-springBoot/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/jtspringproject/JtSpringProject/
│       │       ├── configuration/
│       │       ├── controller/
│       │       ├── dao/
│       │       ├── models/
│       │       ├── services/
│       │       ├── repository/
│       │       ├── HibernateConfiguration.java
│       │       └── JtSpringProjectApplication.java
│       │
│       ├── resources/
│       │   └── application.properties
│       │
│       └── webapp/
│           └── views/
│               └── *.jsp
│
├── basedata.sql
├── jenkins file
├── pom.xml
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

- Java JDK 11 or higher
- Apache Maven 3.8+
- MySQL 8.0
- IntelliJ IDEA / Eclipse
- Git

### Step 1: Clone the Repository

```bash
https://github.com/itspranavssgit/E-commerce-platform-Java-Project

cd E-commerce-project-springBoot
```

### Step 2: Configure MySQL Database

Update the following configuration in:

`src/main/resources/application.properties`

```properties
db.driver=com.mysql.cj.jdbc.Driver
db.url=jdbc:mysql://localhost:3306/ecommjava?createDatabaseIfNotExist=true
db.username=your_db_username
db.password=your_db_password

hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
hibernate.show_sql=true
hibernate.hbm2ddl.auto=update
entitymanager.packagesToScan=com
```

Replace the database username and password with your local MySQL credentials.

### Step 3: Import Sample Data

Optionally execute the `basedata.sql` file in MySQL to initialize sample categories, users, and products.

### Step 4: Build the Application

```bash
mvn clean package
```

### Step 5: Run the Application

```bash
mvn spring-boot:run
```

Access the application:

`http://localhost:8080/`

## 🔗 Application Endpoints

### Customer Endpoints

| Endpoint | Description |
|---|---|
| `/` | Home page |
| `/login` | Customer login |
| `/register` | Customer registration |
| `/newuserregister` | New user registration |
| `/user/products` | Browse products |
| `/profileDisplay` | Customer profile |

### Admin Endpoints

| Endpoint | Description |
|---|---|
| `/admin/` | Admin module |
| `/admin/Dashboard` | Admin dashboard |
| `/admin/products` | Product management |
| `/admin/categories` | Category management |
| `/admin/customers` | Customer management |

## 🔒 Role-Based Access Control

The application uses Spring Security to implement role-based access control.

| Role | Permissions |
|---|---|
| ADMIN | Access administrative modules and management features |
| USER | Access customer-facing functionalities |

Administrative routes are protected under `/admin/**`, while customer functionality is restricted according to the configured USER authorization rules.

## 🔄 Database & ORM Integration

The application uses Hibernate ORM with a custom `LocalSessionFactoryBean` configuration for database connectivity and persistence.

Key implementation components:

- Hibernate SessionFactory configuration.
- Entity-based database mapping.
- DAO-based database operations.
- MySQL database connectivity.
- Service-layer separation.
- Hibernate schema management.

## 🔧 CI/CD Integration

A Jenkins pipeline configuration is included to provide a foundation for continuous integration and deployment.

The pipeline includes:

1. Source code checkout.
2. Maven build.
3. Test execution.
4. Deployment stage placeholder.

Deployment configuration and credentials can be customized according to the target environment.

## 📸 Application Screenshots

Add your application screenshots below.

| Module | Screenshot |
|---|---|
| Customer Interface | Add screenshot |
| Product Listing | Add screenshot |
| Admin Dashboard | Add screenshot |

## 🎯 Future Enhancements

- Shopping cart functionality.
- Order placement and checkout.
- Payment gateway integration.
- Product search and filtering.
- Product inventory management.
- REST API integration.
- Docker-based deployment.
- Automated unit and integration testing.
- Application monitoring and logging.
- Caching and performance optimization.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Java application development.
- Spring Boot and Spring MVC architecture.
- Hibernate ORM and database connectivity.
- Spring Security and role-based authorization.
- JSP-based server-side rendering.
- Layered application architecture.
- Maven-based project management.
- CI/CD fundamentals using Jenkins.

## 👨‍💻 Developer

**Pranav Narayankar**

B.Tech – Computer Science Engineering  
DKTE Society's Textile & Engineering Institute, Ichalkaranji

**Technical Interests:** Java Development | Backend Development | Spring Boot | SQL | Full-Stack Development

---

⭐ If you find this project useful, consider giving the repository a star.

**Technologies:** Java | Spring Boot | JSP | Hibernate | Spring Security | MySQL | Maven | Jenkins
