# 🚀 Project Portal & Workspace Setup Guide

Welcome to the project workspace! This repository contains two major applications:

1. **[E-Commerce Web Application](./EcommerceApp)** - A classic Java JSP & Servlets web app running on Apache Tomcat with a MySQL backend.
2. **[Hospital Management System](./hospital-management-system)** - A modern Spring Boot MVC application featuring role-based dashboards (Admin, Doctor, Patient) with an SQLite database.

Below is the comprehensive guide to setting up and running the **Frontend, Backend, and Database** for both applications.

---

## 🏬 Project 1: E-Commerce Web Application

A complete, responsive online shopping platform with a built-in AI/Rule-based Customer Support Chatbot.

### 📋 Prerequisites
* **Java**: JDK 8 or higher
* **IDE**: Eclipse IDE for Enterprise Java and Web Developers
* **Web Server**: Apache Tomcat 9.0 or higher
* **Database**: MySQL Server 8.x

---

### 🗄️ 1. Database Setup (MySQL)
1. Open your MySQL client (e.g., MySQL Workbench, Command Line, or phpMyAdmin).
2. Execute the schema script located at:
   `./EcommerceApp/db/db_schema.sql`
   * *This script automatically creates the `ecommerce_db` database, sets up all necessary tables (users, categories, products, sizes, cart, orders), and seeds them with sample products and categories.*
3. **Configure Connection Credentials**:
   * Open the connection class in your project:
     `./EcommerceApp/src/utility/DBConnection.java`
   * Modify the credentials to match your local MySQL configuration:
     ```java
     private static final String DB_URL = "jdbc:mysql://localhost:3306/ecommerce_db";
     private static final String DB_USER = "root";     // Your MySQL username
     private static final String DB_PASSWORD = "root"; // Your MySQL password
     ```

---

### ⚙️ 2. Backend Setup (Servlets & Tomcat)
1. **Import the Project into Eclipse**:
   * Select `File` -> `Import...`
   * Select `General` -> `Projects from Folder or Archive` -> click `Next`.
   * Click `Directory` and select the `./EcommerceApp` folder, then click `Finish`.
2. **Configure Project Facets**:
   * Right-click the `EcommerceApp` project in the Project Explorer -> select `Properties`.
   * Under `Project Facets`, ensure that **Dynamic Web Module** (version 3.1 or 4.0) and **Java** (matching your installed JDK) are checked. Click `Apply and Close`.
3. **Configure Dependencies & Libraries**:
   * The project requires the MySQL JDBC driver and the JSTL library.
   * Verify or place the following `.jar` files in `WebContent/WEB-INF/lib/`:
     * `mysql-connector-j-8.0.x.jar` (MySQL Driver)
     * `jstl-1.2.jar` (JSP Standard Tag Library)
   * Right-click both `.jar` files -> `Build Path` -> `Add to Build Path`.

---

### 💻 3. Frontend Setup (JSPs & Assets)
The frontend uses JavaServer Pages (JSP) and JSP Standard Tag Libraries (JSTL) along with vanilla CSS/JS.
* **Layouts**: Located in `WebContent/jsp/` (`header.jsp`, `footer.jsp`, `login.jsp`, `register.jsp`, `cart.jsp`, `checkout.jsp`, `admin_dashboard.jsp`, `product_detail.jsp`).
* **Static Assets**: Located in `WebContent/css/`, `WebContent/js/`, and `WebContent/images/`.
* **Chatbot UI**: Embedded on pages using a modular widget styled dynamically via `chat.css` and powered by `chat.js`.

---

### 🚀 Running the E-Commerce App
1. Right-click on the `EcommerceApp` project in Eclipse.
2. Select `Run As` -> `Run on Server`.
3. Choose your configured **Apache Tomcat Server** and click `Finish`.
4. The application will launch and be accessible at:
   `http://localhost:8080/EcommerceApp/`
5. **Default Admin Credentials**:
   * **Email**: `admin@ecommerce.com`
   * **Password**: `admin123`
