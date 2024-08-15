# Installation Guide

This section provides a step-by-step guide to setting up the eCommerce platform on your local machine or server. By following these instructions, you'll have the platform up and running in no time.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Java Development Kit (JDK) 11+**: [Download JDK](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)
- **Maven**: [Download Maven](https://maven.apache.org/download.cgi)
- **PostgreSQL**: [Download PostgreSQL](https://www.postgresql.org/download/)
- **Git**: [Download Git](https://git-scm.com/downloads)
- **An IDE** (Optional, but recommended): IntelliJ IDEA, Eclipse, or any other Java IDE.

## Step 1: Clone the Repository

First, clone the project repository to your local machine using Git.

```bash
git clone https://github.com/yourusername/your-repository.git
cd your-repository
```
## Step 2: Configure the Database

1. Create a Database: Open your PostgreSQL client and create a new database for the eCommerce platform.
```SQL
CREATE DATABASE ecommerce_db;
```
2. Update Application Properties:
Navigate to src/main/resources/application.properties in the project directory.
Update the database configuration with your PostgreSQL credentials.
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/ecommerce_db
spring.datasource.username=yourusername
spring.datasource.password=yourpassword
```
## Step 3: Build the Project
Use Maven to build the project. This will compile the code and download all necessary dependencies.
```bash
mvn clean install
```
## Step 4: Run the Application
Once the build is successful, you can run the application using Maven:
```bash
mvn spring-boot:run
```
## Step 5: Access the Application
If everything is set up correctly, the application will start, and you can access it in your web browser at:
```bash
http://localhost:8080
```
If you have Intellij IDEA => 
<img src="https://github.com/Ruyllex/ecommerce/blob/main/src/main/resources/static/img/Capturas de pantalla 15_8_2024 14_36_23.png" alt="StartButtom" width="1000" height="500"/>

