# Targhee Sports Rental

Training project: a web store for renting ski and sports equipment, built with Java and Spring Boot.

1. [Overview](#overview)
2. [Features](#features)
3. [Architecture](#architecture)
4. [Setup](#setup)
   - [Prerequisites](#prerequisites)
   - [Installation](#installation)
   - [Database setup](#database-setup)
5. [Usage](#usage)
   - [Running the application](#running-the-application)
   - [Example scenarios](#example-scenarios)
6. [Tests](#tests)
7. [Dependencies](#dependencies)
8. [Status](#status)

## Overview
The Targhee Sports Rental application manages sports equipment rentals. Users can create an account, search products, add them to a cart and check out. Admin users can create and edit products.

## Features
- Create an account and log in (Spring Security)
- Search products
- Add products to a cart, remove them, and check out
- Admin dashboard and a form to create or edit products
- Custom 404 and 500 error pages
- Data stored in MySQL: users, roles, products, orders and order details

## Architecture
The project follows the MVC pattern:

- **Views:** JSP pages in `src/main/webapp/WEB-INF/jsp/`
- **Controllers:** `src/main/java/.../controller/` (Index, Login, Product, Order, OrderDetail, Admin, Error)
- **Service layer:** `UserService` for account creation
- **Data access layer:** DAOs in `database/dao/` using Spring Data JPA
- **Entities:** `User`, `UserRole`, `Product`, `Order`, `OrderDetail` in `database/entity/`
- **Security:** `config/SpringSecurity.java` and `security/`. Admin, order and employee pages require login.

## Setup

### Prerequisites
- Java 17 or higher
- Maven (or the included Maven wrapper)
- MySQL

### Installation
```
git clone https://github.com/Hsan2022/Targhee-Sports-Rental.git
cd Targhee-Sports-Rental
./mvnw clean install
```

### Database setup
1. Create a MySQL database named `case_study`.
2. Create the tables for users, user roles, products, orders and order details (the app validates the schema at startup).
3. Set your MySQL username and password in `src/main/resources/application.properties`.

## Usage

### Running the application
```
./mvnw spring-boot:run
```
Then open http://localhost:8080

### Example scenarios
- **Create an account:** go to `/account/create-account`
- **Search:** use the search page to find products by name or product code
- **Shop:** add a product to the cart, review the cart, remove items, and check out
- **Admin:** log in as an admin and open `/admin/dashboard` or `/product/create`

## Tests
Integration tests in `src/test/java` cover the DAOs:
- `OrderDAOTest`: tests the OrderDAO for retrieving Order entities
- `OrderDetailsDAOTest`: tests the OrderDetailsDAO for retrieving OrderDetail entities
- `ProductDAOTest`: tests the ProductDAO for retrieving Product entities

Run them with:
```
./mvnw test
```

## Dependencies
Spring Boot 3.3.1 parent, plus:
- spring-boot-starter-web, spring-boot-starter-data-jpa
- spring-boot-starter-security, spring-security-taglibs
- spring-boot-starter-validation
- tomcat-embed-jasper and Jakarta JSTL (JSP views)
- mysql-connector-j
- Lombok
- commons-lang3
- spring-boot-devtools
- spring-boot-starter-test, JUnit Jupiter 5.10.2, AssertJ 3.22.0

## Status
In progress. Next: employee management pages.
