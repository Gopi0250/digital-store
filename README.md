# Digital Store

A full-stack digital marketplace web application where users can register, browse, and purchase digital products — eBooks, music, software, and photography — through a simulated PIN-based checkout flow. Built with Java, Spring Boot, Thymeleaf, and MySQL.

## Features

- **User Authentication** — Registration and login with session-based access control
- **Product Catalog** — Browse products organized by category (eBooks, Music, Software, Photography)
- **Checkout Flow** — Simulated PIN-based payment verification before granting product access
- **Download Access** — Direct download links for purchased digital products
- **Admin Dashboard** — Separate admin login to add, view, and remove products, and view registered users
- **REST API** — JSON endpoints for users and products, alongside the main server-rendered web app
- **File Uploads** — Admins can upload product images and files directly through the dashboard

## Tech Stack

| Layer          | Technology                              |
|----------------|------------------------------------------|
| Language       | Java 21                                  |
| Framework      | Spring Boot 3.4.4                        |
| Web Layer      | Spring MVC, Thymeleaf                    |
| Data Layer     | Spring Data JPA, Hibernate               |
| Database       | MySQL                                    |
| Build Tool     | Maven                                    |
| Utilities      | Lombok                                   |

## Project Structure

```
digital-store/
├── src/main/java/com/app/digital_store/
│   ├── config/          # Startup helpers (admin session tracking, product seeding)
│   ├── controller/      # Web page controllers + REST API controller
│   ├── entity/          # JPA entities: User, Product, ProductType
│   ├── repository/      # Spring Data JPA repositories
│   └── service/         # Business logic layer
├── src/main/resources/
│   ├── templates/       # Thymeleaf HTML pages
│   ├── static/          # Images and downloadable product files
│   └── application.properties
└── pom.xml
```

## Getting Started

### Prerequisites

- Java 21+
- Maven
- MySQL Server running locally

### Setup

1. Clone the repository
   ```bash
   git clone https://github.com/Gopi0250/digital-store.git
   cd digital-store
   ```

2. Create a MySQL database named `store`
   ```sql
   CREATE DATABASE store;
   ```

3. Configure your database credentials in `src/main/resources/application.properties`
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/store
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   ```

4. Run the application
   ```bash
   ./mvnw spring-boot:run
   ```

5. Visit `http://localhost:8080` in your browser

On first run, the application automatically seeds the database with a starter catalog of products.

## Admin Access

Navigate to `/adminLogin` to access the admin dashboard for managing products and viewing registered users.

## API Endpoints

| Method | Endpoint             | Description                |
|--------|-----------------------|-----------------------------|
| GET    | `/api/users`          | List all users             |
| GET    | `/api/users/{id}`     | Get a user by ID           |
| GET    | `/api/products`       | List all products          |
| GET    | `/api/products/{id}`  | Get a product by ID        |
| POST   | `/api/login`          | Authenticate a user        |
| POST   | `/api/register`       | Register a new user        |

## Known Limitations

This was built as a college learning project, and a few things are intentionally simplified rather than production-ready:

- Passwords and PINs are stored in plain text (no hashing) — would use Spring Security with BCrypt in a production version
- The checkout flow is a simulated PIN check, not a real payment gateway integration
- The REST API endpoints are not currently secured with authentication

## Contributors

Built as a team project during our B.E. Computer Science coursework.

## License

This project was built for educational purposes.
