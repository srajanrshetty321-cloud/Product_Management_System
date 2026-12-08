# Product Management System

A Java web application for managing product records through a browser-based interface. The project demonstrates CRUD operations, servlet-based request handling, JSP pages, and database connectivity using JDBC.

## ✨ Features

- Add new product records
- Display product information
- Update existing product details
- Delete products with a confirmation page
- Generate product reports using report criteria
- Separate model, DAO, and servlet layers

## 🧰 Technology Stack

- **Language:** Java
- **Web:** Java Servlets and JSP
- **Database access:** JDBC
- **Database:** MySQL
- **Frontend:** JSP, HTML, CSS
- **Deployment runtime:** Servlet-compatible Java application server (for example, Apache Tomcat)

## 📸 Screenshots

The repository includes screenshots of the main product workflows:

| Screen | Preview |
|---|---|
| Add Product | ![Add Product](addproduct.png) |
| View Products | ![View Products](viewproduct.png) |
| Update Product | ![Update Product](update1.png) |
| Delete Product | ![Delete Product](delete1.png) |
| Product Reports | ![Product Reports](report1.png) |

## 📁 Project Structure

```text
Product_Management_System/
├── main/
│   ├── java/com/pms/
│   │   ├── dao/          # Database connection and product data access
│   │   ├── model/        # Product model
│   │   └── servlet/      # Add, display, update, delete and report servlets
│   └── webapp/
│       ├── WEB-INF/
│       │   └── web.xml
│       ├── index.jsp
│       ├── productadd.jsp
│       ├── productdisplay.jsp
│       ├── productupdate.jsp
│       └── reports.jsp
└── README.md
```

## ⚙️ Setup

### Prerequisites

- JDK installed
- MySQL Server
- Apache Tomcat or another compatible servlet container
- MySQL Connector/J
- An IDE such as Eclipse (recommended)

### Database configuration

1. Start MySQL Server.
2. Create a database named `productdb`.
3. Configure the JDBC URL, MySQL username, and password in `DBConnection.java` to match your local environment.
4. Ensure MySQL Connector/J is available to the application.
5. Import the project into your Java web application IDE and configure the servlet runtime.

> **Security:** Do not commit real database passwords. Use local configuration or environment-based secrets instead of storing credentials in source code.

### Run the application

1. Import the project into Eclipse as a web application project.
2. Configure Apache Tomcat in the IDE.
3. Verify the database connection settings.
4. Deploy and run the project on the configured server.
5. Open the local URL provided by Tomcat and navigate to the application.

The exact context path depends on the project name and server configuration.

## 🧠 What This Project Demonstrates

- Java web application structure
- Servlet request and response handling
- JSP-based user interface rendering
- JDBC database connectivity
- DAO and model separation
- Product CRUD workflows
- Basic reporting functionality

## 👨‍💻 Author

**Srajan R Shetty**

[GitHub Profile](https://github.com/srajanrshetty321-cloud)

---

*Built as a practical project to explore Java web development and database-driven applications.*
