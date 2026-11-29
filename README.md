# Hotel Management System

A full-stack hotel operations and analytics web application built with React, Spring Boot, Spring JDBC, and MySQL to manage guests, room inventory, bookings, payments, and real-time operational metrics.

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.4-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring JDBC](https://img.shields.io/badge/Spring%20JDBC-JdbcTemplate-6DB33F?style=flat-square&logo=spring&logoColor=white)
![React](https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5.2-646CFF?style=flat-square&logo=vite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)

---

## Project Preview

![Analytics Dashboard](screenshots/02-dashboard.png)

*Analytics Dashboard displaying live KPI summary cards, booking trends, room occupancy breakdown, and revenue charts fetched from MySQL.*

---

## Project Overview

The **Hotel Management System** centralizes day-to-day front-desk and administrative workflows into a single responsive web portal. Built around a clean layered backend (Controller, Service, DAO) and a component-driven single-page frontend, it eliminates manual record tracking by connecting operational views directly to a relational MySQL database.

Administrators can sign in to monitor occupancy and revenue metrics on the analytics dashboard, maintain customer profiles, manage room availability across room tiers, create and update reservations, and process or look up booking payments.

---

## Key Features

- **Admin Authentication**
  - Dedicated administrator login portal (`Grand Plaza Hotel — Administrator Portal`) with validation feedback.
  - Route protection via `ProtectedRoute` and `AuthContext`, persisting login state in `localStorage` across page refreshes with one-click logout.

- **Customer Management**
  - View all registered guests in a structured table (`ID`, `Name`, `Email`, `Phone`, `DOB`).
  - Create new customer records and edit or delete existing profiles through Bootstrap modal forms.

- **Room Management**
  - Visual card grid displaying all rooms (`101`–`410`) with room type (`Single`, `Double`, `Suite`) and color-coded status badges (`Available`, `Occupied`, `Maintenance`).
  - Instant inline room status updates persisted directly to the database.

- **Booking Management**
  - View all reservations with customer ID, room number, check-in/check-out dates, and status badges (`Pending`, `Confirmed`, `Completed`, `Cancelled`).
  - Create new bookings with automatic date validation (`checkInDate < checkOutDate`) and transactional room status synchronization.

- **Check-In and Check-Out Tracking**
  - Each reservation records `Booking_Date`, `Check_In_Date`, and `Check_Out_Date` along with lifecycle status transitions (`Pending`, `Confirmed`, `Completed`, `Cancelled`).
  - Creating a booking automatically marks the assigned room as `Occupied`, and administrators can update booking and room states as guests check in or check out.

- **Payment Management**
  - Process payments linked to a `Booking_ID` with support for `Credit Card`, `Debit Card`, `Cash`, and `UPI` in INR (`₹`).
  - Look up existing transaction details (`Transaction ID`, `Method`, `Date`, `Status`, `Amount`) by Booking ID.

- **Dashboard Analytics**
  - Six live summary cards: Total Customers, Total Rooms, Available Rooms, Occupied Rooms, Total Bookings, and Total Revenue.
  - Interactive `Recharts` visualizations: Booking Trends line chart, Room Occupancy donut chart, and Recent Revenue Trends bar chart.
  - Recent Activity panels listing the latest bookings, customers, and payment transactions.

---

## Application Screenshots

| Admin Login | Analytics Dashboard |
| :---: | :---: |
| ![Admin Login](screenshots/01-admin-login.png) | ![Analytics Dashboard](screenshots/02-dashboard.png) |
| Administrator sign-in screen with form validation. | Live KPI cards, booking trends, occupancy donut, and revenue bar chart. |

| Customer Management | Room Management |
| :---: | :---: |
| ![Customer Management](screenshots/03-customers.png) | ![Room Management](screenshots/04-rooms.png) |
| Guest directory table with modal forms for creating and editing profiles. | Card-based inventory view with room types and inline status controls. |

| Booking Management | Payment Management |
| :---: | :---: |
| ![Booking Management](screenshots/05-bookings.png) | ![Payment Management](screenshots/06-payments.png) |
| Reservation list with status transitions and new booking modal. | Split view for recording new payments and looking up transactions by Booking ID. |

---

## Technology Stack

### Frontend
- **React 18.2** & **React DOM 18.2** — Component-based UI
- **Vite 5.2** — Fast development server and production bundler
- **JavaScript (ES Modules)** — Application logic
- **Bootstrap 5.3** & **React-Bootstrap 2.10** — Responsive layout, tables, cards, and modals
- **Axios 1.6** — HTTP client configured for the Spring Boot REST API
- **React Router DOM 6.22** — Client-side routing and protected routes
- **Recharts 3.10** — Line, bar, and pie/donut analytics charts
- **React Icons 5.7** — Dashboard KPI iconography

### Backend
- **Java 17** — Core backend language
- **Spring Boot 3.2.4** (`spring-boot-starter-web`, `spring-boot-starter-jdbc`) — REST API and data access
- **Spring JDBC** (`JdbcTemplate` & `RowMapper`) — Direct SQL execution without JPA/Hibernate overhead
- **Maven** — Dependency management and build lifecycle (`spring-boot-maven-plugin`)

### Database
- **MySQL** (`mysql-connector-j`) — Relational database (`hotel_management_system`)
- **MySQL Workbench** — Schema execution and database inspection

### Development Tools
- **Visual Studio Code** — Primary code editor
- **Node.js & npm** — Frontend package management and scripts
- **Git & GitHub** — Version control and repository hosting

---

## System Architecture

```mermaid
flowchart LR
    UI["React 18 + Vite UI<br/>(Bootstrap 5 & Recharts)"] -->|Axios HTTP JSON| API["Spring Boot REST Controllers<br/>(/api/*, CORS: localhost:5173)"]
    API --> SVC["Service Layer<br/>(Validation & @Transactional)"]
    SVC --> DAO["DAO Layer<br/>(Spring JdbcTemplate + RowMapper)"]
    DAO -->|JDBC| DB[("MySQL Database<br/>hotel_management_system")]
```

---

## Project Folder Structure

```text
Hotel-Management-System/
├── backend/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/hotelmanagement/
│       │   ├── HotelApplication.java
│       │   ├── config/
│       │   │   └── CorsConfig.java
│       │   ├── controller/
│       │   │   ├── AdminController.java
│       │   │   ├── BookingController.java
│       │   │   ├── CustomerController.java
│       │   │   ├── PaymentController.java
│       │   │   └── RoomController.java
│       │   ├── dao/
│       │   │   ├── AdminDAO.java
│       │   │   ├── BookingDAO.java
│       │   │   ├── CustomerDAO.java
│       │   │   ├── PaymentDAO.java
│       │   │   ├── RoomDAO.java
│       │   │   └── RoomTypeDAO.java
│       │   ├── model/
│       │   │   ├── Admin.java
│       │   │   ├── Booking.java
│       │   │   ├── Customer.java
│       │   │   ├── Payment.java
│       │   │   ├── Room.java
│       │   │   └── RoomType.java
│       │   └── service/
│       │       ├── AdminService.java
│       │       ├── BookingService.java
│       │       ├── CustomerService.java
│       │       ├── PaymentService.java
│       │       └── RoomService.java
│       └── resources/
│           └── application.properties
├── database/
│   └── init.sql
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       ├── components/
│       │   ├── Layout.jsx
│       │   ├── Navbar.jsx
│       │   ├── ProtectedRoute.jsx
│       │   └── Sidebar.jsx
│       ├── context/
│       │   └── AuthContext.jsx
│       ├── pages/
│       │   ├── Bookings.jsx
│       │   ├── Customers.jsx
│       │   ├── Dashboard.jsx
│       │   ├── Login.jsx
│       │   ├── Payments.jsx
│       │   └── Rooms.jsx
│       └── services/
│           └── api.js
├── screenshots/
│   ├── 01-admin-login.png
│   ├── 02-dashboard.png
│   ├── 03-customers.png
│   ├── 04-rooms.png
│   ├── 05-bookings.png
│   └── 06-payments.png
├── gen_sql.js
└── README.md
```

---

## Database Overview

The SQL script [`database/init.sql`](database/init.sql) creates the `hotel_management_system` schema with six normalized tables and foreign-key constraints:

| Table | Primary Key | Key Columns & Constraints | Relationships |
| :--- | :--- | :--- | :--- |
| `Admin` | `Admin_ID` (`AUTO_INCREMENT`) | `Username` (`UNIQUE`), `Password` | Standalone administrator credentials table |
| `Customer` | `Customer_ID` (`AUTO_INCREMENT`) | `Customer_Name`, `Customer_Email` (`UNIQUE`), `Customer_Phone`, `Customer_DOB` | Referenced by `Booking.Customer_ID` |
| `Room_Type` | `Room_Type` (`VARCHAR(50)`) | `Capacity`, `Price_Per_Night` (`DECIMAL(10, 2)`) | Referenced by `Room.Room_Type` |
| `Room` | `Room_Number` (`VARCHAR(20)`) | `Room_Type`, `Room_Status` (default `'Available'`) | `Room_Type` → `Room_Type(Room_Type)` |
| `Booking` | `Booking_ID` (`AUTO_INCREMENT`) | `Customer_ID`, `Booking_Date`, `Check_In_Date`, `Room_Number`, `Check_Out_Date`, `Booking_Status` (`ENUM`: `Pending`, `Confirmed`, `Cancelled`, `Completed`) | `Customer_ID` → `Customer(Customer_ID)`, `Room_Number` → `Room(Room_Number)` |
| `Payment` | `Transaction_ID` (`AUTO_INCREMENT`) | `Booking_ID`, `Payment_Method`, `Payment_Date`, `Payment_Status`, `Payment_Amount` (`DECIMAL(10, 2)`) | `Booking_ID` → `Booking(Booking_ID)` |

### Seeded Sample Data
`database/init.sql` uses `INSERT IGNORE` to populate an initial realistic dataset:
- **1** Admin account (`admin` / `admin123`)
- **3** Room types: `Single` (Capacity 1, ₹2,500/night), `Double` (Capacity 2, ₹3,500/night), and `Suite` (Capacity 4, ₹6,000/night)
- **25** Customers
- **40** Rooms (`101`–`410`)
- **25** Bookings and **25** corresponding Payments

---

## Installation and Setup Instructions

### Prerequisites
- **Java 17+** and **Maven**
- **Node.js (v18+)** and **npm**
- **MySQL Server** (with MySQL Workbench or `mysql` CLI)

### 1. Clone the Repository
```bash
git clone <your-repository-url>
cd Hotel-Management-System
```

### 2. Set Up the MySQL Database
Run `database/init.sql` in MySQL Workbench or via the MySQL CLI:
```bash
mysql -u root -p < database/init.sql
```
This creates the `hotel_management_system` database, all six tables, and the initial sample data.

### 3. Configure and Run the Backend
Update `backend/src/main/resources/application.properties` with your local MySQL credentials:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/hotel_management_system
spring.datasource.username=<your-mysql-username>
spring.datasource.password=<your-mysql-password>
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
server.port=8080
```

Start the Spring Boot server:
```bash
cd backend
mvn spring-boot:run
```
The backend REST API will start on `http://localhost:8080`.

### 4. Install and Run the Frontend
In a separate terminal, install dependencies and launch the Vite development server:
```bash
cd frontend
npm install
npm run dev
```
The application will be available at `http://localhost:5173`.

### Default Login Credentials
- **Username:** `admin`
- **Password:** `admin123`

---

## API Endpoints

Base URL: `http://localhost:8080`

### Admin
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/admin/login` | Validate admin username and password against the `Admin` table |

### Customers
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/customers` | Retrieve all customers |
| `GET` | `/api/customers/{id}` | Retrieve a single customer by ID |
| `POST` | `/api/customers` | Create a new customer |
| `PUT` | `/api/customers/{id}` | Update an existing customer |
| `DELETE` | `/api/customers/{id}` | Delete a customer by ID |

### Rooms
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/rooms` | Retrieve all rooms |
| `GET` | `/api/rooms/available` | Retrieve rooms with status `Available` |
| `PUT` | `/api/rooms/{roomNumber}/status` | Update a room's status (`{ "status": "Available" \| "Occupied" \| "Maintenance" }`) |

### Bookings
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/bookings` | Retrieve all bookings |
| `POST` | `/api/bookings` | Create a booking (validates dates and sets the room status to `Occupied`) |
| `PUT` | `/api/bookings/{id}/status` | Update a booking's status (`{ "status": "Pending" \| "Confirmed" \| "Completed" \| "Cancelled" }`) |

### Payments
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/payments` | Retrieve all payment transactions |
| `POST` | `/api/payments` | Record a new payment for a booking |
| `GET` | `/api/payments/booking/{id}` | Look up payment details by Booking ID |

---

## Implementation Details

- **Plain POJOs + Spring JDBC:** Instead of JPA/Hibernate, the backend maps relational rows using `JdbcTemplate` and custom `RowMapper` implementations across six DAO classes (`AdminDAO`, `CustomerDAO`, `RoomTypeDAO`, `RoomDAO`, `BookingDAO`, `PaymentDAO`).
- **Transactional Integrity:** `BookingService.createBooking` is annotated with `@Transactional` so creating a booking and updating the corresponding room status to `Occupied` succeed or roll back atomically. Date validation enforces that `checkInDate` is strictly before `checkOutDate`.
- **CORS Configuration:** `CorsConfig.java` enables cross-origin requests from `http://localhost:5173` for `GET`, `POST`, `PUT`, `DELETE`, and `OPTIONS`.
- **Frontend Auth & Routing:** `AuthContext.jsx` manages admin session state in `localStorage` (`hotel_admin`) and pairs with `ProtectedRoute.jsx` to guard `/dashboard`, `/customers`, `/rooms`, `/bookings`, and `/payments`. Currently, the frontend `login()` helper validates against the demo admin credentials (`admin` / `admin123`) locally while the backend also exposes `POST /api/admin/login`.
- **Parallel Dashboard Fetching:** `Dashboard.jsx` uses `Promise.all` to fetch `/customers`, `/rooms`, `/bookings`, and `/payments` concurrently, computing room occupancy counts, grouping booking counts and revenue by date for Recharts, and rendering the five most recent records per entity.

---

## Future Improvements

- Connect the frontend login flow directly to `POST /api/admin/login` with JWT/session tokens and BCrypt password hashing on the backend.
- Automatically set a room's status back to `Available` when its booking status transitions to `Completed` or `Cancelled`, and prevent double-booking overlapping dates.
- Add search, sorting, and pagination across Customer, Booking, and Payment tables, plus customer/room name joins in the Bookings view.
- Automatically calculate suggested payment amounts from `Room_Type.Price_Per_Night` and stay duration (`Check_Out_Date - Check_In_Date`).
- Expand automated unit and integration tests for Spring Boot services/controllers and React components.

---

## Author

**Aishvarya Perumalsamy**  
Full-Stack Hotel Management System Project
