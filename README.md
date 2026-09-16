# 🛒 ElectroSh5 — Java Servlet E-commerce Store

> A server-rendered electronics storefront for browsing products, managing a session cart and wishlist, and completing orders with shipping and payment details.

## Overview

ElectroSh5 covers the core shopping flow for a small electronics retailer: customers can discover products, filter and sort the catalog, maintain a cart or wishlist, and submit an order. Store staff can manage product records, update order status, and inspect revenue by day, month, year, or a rolling seven-day period. The application is designed as a traditional Java web application with server-side rendering and Microsoft SQL Server persistence.

## Links

- Source code: https://github.com/vinhhien88/shop-electronics

## 📸 Demo

[▶️ Watch video demo](https://youtu.be/xNw5Iu7kyOA)

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | Java 8, Java Servlet API, JSP, JSTL, JDBC |
| Frontend | HTML, CSS, JavaScript, jQuery, Bootstrap, Slick Carousel, noUiSlider, Font Awesome |
| Database | Microsoft SQL Server, Microsoft JDBC Driver for SQL Server 9.4.1 (JRE 8) |
| Runtime / tooling | Apache Tomcat, Apache Ant, NetBeans project configuration |

## Highlights

- **End-to-end checkout transaction:** creates shipping, order, order-detail, and payment records in one JDBC transaction; rolls back all writes if any step fails.
- **Session-based shopping state:** supports adding, updating, removing, and clearing cart items, plus a separate wishlist; the UI updates cart and wishlist counters through jQuery AJAX requests.
- **Catalog discovery:** provides keyword search with optional category filtering, category browsing, discounted-price sorting, price-range filtering, and paginated hot-deal results.
- **Merchandising queries:** surfaces the five newest products and up to **18** best-selling products, arranged into six groups of three for the storefront.
- **Account lifecycle:** implements registration, login/logout, and profile updates; passwords are hashed with SHA-256 before persistence and user input is validated server-side.
- **Staff operations and reporting:** includes product CRUD with validation, order-status updates, and revenue aggregation by daily, monthly, yearly, and rolling seven-day intervals.

## Architecture

```text
Browser
  |
  v
FrontController (*.do) ──> Domain Servlet Controllers
                              |-- ProductController
                              |-- CartController
                              |-- UserController
                              |-- OrderController
                              `-- ManagerController
                                      |
                                      v
                              DAO / Facade layer
                                      |
                                      v
                         JDBC + Microsoft SQL Server
```

The application uses a Front Controller plus MVC-style organization. `FrontController` parses `*.do` routes and dispatches requests to domain servlet controllers; controllers populate request/session state and render JSP views through a shared layout. Data access is isolated in three DAO/facade classes (`ProductFacade`, `UserFacade`, and `OrderFacade`) over JDBC, while entity classes model the database and session-cart data.

## My Role

**Full-stack Java Web Developer — scope to tailor to your actual contribution**

- Built JDBC DAO/facade operations and the SQL Server schema for users, catalog, orders, shipping, payments, and order details.
- Implemented the transactional checkout workflow and order-status management.
- Developed catalog search, category and price filtering, sorting, best-seller/new-arrival queries, and hot-deal pagination.
- Built session-backed cart and wishlist interactions, including AJAX counter updates in the client UI.
- Implemented registration, login/logout, profile editing, SHA-256 password hashing, and server-side form validation.
- Implemented product CRUD validation and revenue reporting queries.

## Project Scale

The source code contains:

- **5** domain servlet controllers plus **1** front controller for `*.do` route dispatch
- **3** JDBC DAO/facade classes
- **9** Java entity/model classes, including session-cart models
- **7** SQL Server tables: `Users`, `Categories`, `Products`, `Shipping`, `Orders`, `OrderDetails`, and `Payments`
- **20** JSP view files under `WEB-INF`, organized into product, cart, user, order, manager, menu, and layout areas
