# SpringBoot-Admin-API

A complete RESTful Admin API built with **Spring Boot** that provides secure authentication, product management, media uploads, payment gateway integration, and email notifications.

## 🚀 Features

- 🔐 JWT Authentication & Authorization
- 🛡️ Spring Security Integration
- 📦 Product Management
- 🏷️ Product Category Management
- 🖼️ Image Upload API
- 💳 Razorpay Payment Gateway Integration
- 📧 Email Notification Service
- 📄 Pagination
- 📊 RESTful API Architecture
- 📝 Exception Handling
- ✅ Input Validation
- 🗄️ MySQL Database Integration

---

## 🛠️ Tech Stack

- Java 17+
- Spring Boot
- Spring Security
- Spring Data JPA (Hibernate)
- JWT Authentication
- MySQL
- Maven
- Razorpay API
- Java Mail Sender
- Lombok

---

## 📂 Project Structure

```
src
├── controller
├── service
├── repository
├── entity
├── config
├── util
└── resources
```

---

## ⚙️ Prerequisites

Before running the project, make sure you have installed:

- Java 17 or later
- Maven
- MySQL
- Git
- IntelliJ IDEA / Eclipse / VS Code

---

## 📥 Clone the Repository

```bash
git clone https://github.com/NiteshSultaniya/SpringBoot-Admin-API-Paradise.git
```

```bash
cd SpringBoot-Admin-API
```

---

## ⚙️ Configure Database

Update the `application.properties` file.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/your_database
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

## 🔑 Configure JWT

```properties
jwt.secret=your-secret-key
```

---

## 📧 Configure Email

```properties
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your_email@gmail.com
spring.mail.password=your_app_password

spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

---

## 💳 Razorpay Configuration

```properties
razorpay.key.id=YOUR_KEY_ID
razorpay.key.secret=YOUR_KEY_SECRET
```

---

## ▶️ Run the Project

Using Maven

```bash
mvn spring-boot:run
```

Or

```bash
mvn clean install
```

```bash
java -jar target/SpringBoot-Admin-API.jar
```

---

## 📌 API Modules

- Authentication
- User Management
- Role Management
- Permission Management
- Product Management
- Product Category
- Media Upload
- Payment Gateway
- Email Service

---

## 🔒 Authentication

This project uses **JWT (JSON Web Token)**.

After login, include the token in every protected request.

```
Authorization: Bearer YOUR_TOKEN
```

---

## 📷 Image Upload

Supports multipart file uploads for:

- Product Images
- Category Images
- User Images

---

## 💳 Payment Gateway

Integrated with Razorpay.

Features:

- Create Order
- Verify Payment
- Payment Status
- Payment History

---

## 📧 Email Service

Supports sending:

- Payment Confirmation
- Order Updates
- Custom Emails

---

## 📖 REST API

Example Login Request

```
POST /api/auth/login
```

Request

```json
{
    "email":"admin@example.com",
    "password":"password"
}
```

Response

```json
{
    "token":"JWT_TOKEN"
}
```

---

## 🧪 Testing

You can test APIs using:

- Postman

---


## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Push your branch.
5. Create a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Nitesh Yadav**

GitHub: https://github.com/NiteshSultaniya
LinkedIn: https://linkedin.com/in/niteshyadav09

---

⭐ If you like this project, don't forget to give it a star!
