# bookstoree
Bookstore Application
A full-featured online bookstore web application built with Java Spring Boot, Spring MVC, Spring Security, Hibernate (JPA), and Thymeleaf.

Features
* User authentication (admin and customer roles)
* Book catalog with search and details
* Shopping cart and checkout process
* Order management
* Email notifications (mocked)
* In-memory H2 database with sample data
* Responsive UI with Thymeleaf templates

Tech Stack
* Java 11
* Spring Boot 2.6.x
* Spring MVC, Spring Data JPA, Spring Security
* Hibernate
* H2 Database (in-memory, with console)
* Thymeleaf

Getting Started
1. Clone the repository.
2. Run ./mvnw spring-boot:run (on macOS/Linux) or mvnw.cmd spring-boot:run (on Windows).
3. Access the app at http://localhost:8080.
4. H2 Console: http://localhost:8080/h2-console
    * JDBC URL: jdbc:h2:mem:bookstore
    * User: crni99
    * Password: og
5. Admin login:
    * Username: admin
    * Password: admin


