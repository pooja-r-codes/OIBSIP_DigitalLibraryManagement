# OIBSIP Task 5: Digital Library Management System

A Java web application for running a small library. It has separate Admin and Member areas, a SQLite database, hashed passwords and role-based access.

| Component  | Technology           |
| ---------- | -------------------- |
| Backend    | Java Spring Boot 3.4 |
| Frontend   | HTML, CSS, Thymeleaf |
| Database   | SQLite               |
| Build tool | Maven                |
| Java       | Java 21              |

## Run it

```
mvn spring-boot:run
```

Then open http://localhost:8080. The database file `library.db` is created on first start, with a few sample books.

| Role   | Email              | Password  |
| ------ | ------------------ | --------- |
| Admin  | admin@library.com  | admin123  |
| Member | member@library.com | member123 |

In VS Code, install the "Extension Pack for Java" and "Spring Boot Extension Pack", open this folder and run `LibraryApplication`.

## Features

| Module            | What it does                                                    |
| ----------------- | --------------------------------------------------------------- |
| Login / Register  | Members register themselves; admin account is created at start  |
| Book management   | Admin adds, edits, deletes and searches books                   |
| Member management | Admin sees members, books out and unpaid fines                  |
| Issue management  | Admin issues books, due date is 14 days later                   |
| Return management | Return restores the copy count and records any fine             |
| Fine management   | Rs 5 per overdue day, admin marks fines as paid                 |
| Advance booking   | Members reserve books with no free copies                       |
| User dashboard    | Members browse, search, borrow, return and reserve              |
| Contact form      | Messages are saved for the admin to read                        |

## Rules built in

- A member can hold 3 books at once and cannot borrow the same title twice.
- A member with an unpaid fine cannot borrow until it is marked paid.
- Books with borrowing history cannot be deleted.
- Passwords are stored as salted PBKDF2-SHA256 hashes (`util/PasswordUtil`).
- `config/AuthInterceptor` guards `/admin/**` (admin only) and `/user/**` (members only), so typing an admin URL as a member opens the "access denied" page.

## Structure

```
src/main/java/com/library
  LibraryApplication.java
  config/       AuthInterceptor, WebConfig, GlobalModelAttributes, DataSeeder
  controller/   AuthController, AdminController, UserController
  dto/          RegisterForm, ContactForm, SessionUser, MemberView
  model/        User, Book, Issue, Fine, Booking, Message and enums
  repository/   Spring Data JPA repositories
  service/      business rules (issue, return, fines, reservations)
  util/         PasswordUtil
src/main/resources
  application.properties
  templates/    fragments, admin pages, user pages, login, register
  static/css/   style.css
```
