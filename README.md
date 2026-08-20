Movie Ticket Booking System

A web-based **Movie Ticket Booking System** developed using **PHP, MySQL, HTML, CSS, and JavaScript**. The application simulates an online cinema booking platform where users can create an account, log in, browse movies, select show dates and timings, choose seats, order food and beverages, apply membership discounts, and confirm their booking.

## 📌 Project Overview

**World Cinemas** is designed to provide users with a complete movie-booking experience through a simple and interactive web interface.

The application maintains user information, movie/show details, seat availability, booking status, payment status, and membership information using a MySQL database.

The booking workflow is:

```text
User Registration
       ↓
Email OTP Verification
       ↓
Login
       ↓
Select Movie
       ↓
Select Date & Show Time
       ↓
Select Seats
       ↓
Food & Beverages
       ↓
Bill Calculation
       ↓
Membership Discount
       ↓
GST Calculation
       ↓
Confirm Booking
       ↓
E-Ticket Email
```

## ✨ Features

### 👤 User Management

* User registration
* Login and logout
* Forgot-password functionality
* User profile
* Session-based authentication
* Email OTP generation during registration
* Duplicate email and username validation

The registration module stores user details in the `login` table and uses PHPMailer for OTP email delivery.

### 🎥 Movie Booking

Users can select a movie and proceed to the booking process.

The booking module allows users to select:

* Movie
* Date
* Show time
* Seats

The current booking interface provides two show timings:

* 4:30 PM
* 7:30 PM

and supports selectable booking dates configured in the application.

### 💺 Seat Selection

The system provides an interactive seat-selection interface.

Seats are represented using a row-and-column layout and have three states:

* 🟢 Selected
* ⚪ Available
* 🔴 Booked

The system checks the corresponding MySQL table to determine whether a seat has already been booked.

Each show/movie combination maintains seat information in the database.

### 🍿 Food & Beverages

Users can select food and beverage items after choosing their movie seats.

The selected food items are stored in the session and included in the final bill.

### ⭐ Membership

The application supports membership levels:

* **Gold**
* **Silver**
* **Non-member**

Membership discounts are applied during bill calculation:

| Membership |    Discount |
| ---------- | ----------: |
| Gold       |         15% |
| Silver     |          8% |
| Non-member | No discount |

### 💳 Billing

The final bill calculates:

```text
Movie Tickets
+ Food & Beverages
- Membership Discount
+ GST
----------------
Total Amount
```

The application currently calculates the ticket price at **₹200 per ticket** and applies **18% GST** in the billing flow.

A unique bill number is also generated for each booking.

### 📧 Email Confirmation

After successful booking, the system uses **PHPMailer** and SMTP to send an e-ticket/booking confirmation to the user's registered email address.

The email contains information such as:

* Movie name
* Date
* Show time
* Selected seats
* Membership information

## 🛠️ Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript
* Font Awesome
* Google Fonts

### Backend

* PHP
* PHP Sessions
* MySQLi

### Database

* MySQL

### Email

* PHPMailer
* SMTP

### Development Environment

* XAMPP
* Apache
* MySQL
* VS Code

## 🏗️ Project Structure

```text
MOVIE-TICKET-BOOKING-
│
├── aboutus/
│   └── aboutus.php
│
├── book/
│   ├── book.php
│   ├── seat.php
│   ├── food.php
│   ├── final.php
│   └── temp.php
│
├── css/
│   ├── style.css
│   ├── loginstyle.css
│   └── ...
│
├── dining/
│   └── dining.php
│
├── forgot/
│   └── ...
│
├── img/
│   └── ...
│
├── index/
│   └── index.php
│
├── js/
│   └── ...
│
├── loader/
│   └── loader.html
│
├── membership/
│   └── membership.php
│
├── movies/
│   └── ...
│
├── payment/
│   └── payment.php
│
├── phpmailer/
│   └── ...
│
├── profile/
│   └── profile.php
│
├── user/
│   ├── create_user.php
│   ├── otp.php
│   └── ...
│
├── PHPMailerAutoload.php
├── dreamworld.sql
├── login.php
└── logout.php
```

The repository contains dedicated modules for booking, dining, membership, user management, payment, profile, movies, and supporting frontend assets.

## 🗄️ Database

The project uses a MySQL database named:

```text
dreamworld
```

The database structure is provided in:

```text
dreamworld.sql
```

The SQL dump contains the database schema and booking/seat data. Seat tables maintain fields such as:

```text
seat
booked
name
paid
```

The booking process updates these records as users select and confirm seats.

Example:

```text
booked = not
```

indicates an available seat, while:

```text
booked = booked
```

indicates that the seat has been reserved.

The `paid` field is updated after booking confirmation.

## ⚙️ How the Booking System Works

### Step 1 — Registration

A new user provides:

```text
Name
Gender
Phone Number
Email
City
Username
Password
```

The application checks whether the email or username already exists before creating the account.

An OTP is generated and sent through email for profile creation.

### Step 2 — Login

The user enters:

```text
Username
Password
```

After successful authentication, user information is stored in PHP sessions.

The application uses these session values throughout the booking process.

### Step 3 — Movie Selection

The selected movie and its movie code are stored in the session.

The booking module then displays the selected movie and allows the user to choose the date and show time.

### Step 4 — Seat Selection

The system dynamically checks the database for each seat.

Available seats can be selected, while already-booked seats are displayed differently.

After clicking **Continue**, the selected seats are updated in the database.

### Step 5 — Food Selection

Users can optionally select food and beverages.

The selected items are added to the booking information.

### Step 6 — Bill Generation

The final page calculates:

```text
Ticket Cost
+
Food Cost
-
Membership Discount
+
GST
=
Final Amount
```

For example:

```text
Ticket price = ₹200 × number of tickets
```

Gold members receive a 15% discount and Silver members receive an 8% discount.

### Step 7 — Booking Confirmation

After clicking **Confirm Booking**, the selected seats are marked as paid and the system displays a booking-success message.

The application then attempts to send the booking details through email.

## 🔐 Session Management

PHP sessions are used to maintain user and booking information between pages.

Examples of session data include:

```text
$_SESSION["name"]
$_SESSION["email"]
$_SESSION["movie"]
$_SESSION["moviecode"]
$_SESSION["date"]
$_SESSION["time"]
$_SESSION["member"]
$_SESSION["food"]
```

This allows information selected on one page to be used on subsequent booking pages.

## 📊 Main Modules

| Module     | Purpose                                  |
| ---------- | ---------------------------------------- |
| User       | Registration and account creation        |
| Login      | User authentication                      |
| Movies     | Movie browsing and selection             |
| Booking    | Date and show-time selection             |
| Seat       | Seat availability and selection          |
| Food       | Food and beverage selection              |
| Membership | Membership information and benefits      |
| Payment    | Payment interface                        |
| Final      | Bill generation and booking confirmation |
| Profile    | User profile information                 |
| Dining     | Dining information                       |
| About Us   | Cinema information                       |

## 🚀 Installation & Setup

### Prerequisites

Install the following:

* XAMPP
* Apache
* MySQL
* PHP
* Web browser

### 1. Clone the Repository

```bash
git clone https://github.com/Gunalm232/MOVIE-TICKET-BOOKING-.git
```

### 2. Move the Project

Copy the project into the XAMPP `htdocs` directory.

Example:

```text
C:\xampp\htdocs\MOVIE-TICKET-BOOKING-
```

### 3. Start XAMPP

Open XAMPP Control Panel and start:

```text
Apache
MySQL
```

### 4. Create the Database

Open:

```text
http://localhost/phpmyadmin
```

Create a database named:

```text
dreamworld
```

### 5. Import the SQL File

Import:

```text
dreamworld.sql
```

into the `dreamworld` database.

The SQL dump included in the repository is intended to initialize the database and its booking/seat data.

### 6. Configure Email

The project uses PHPMailer with Gmail SMTP for OTP and booking emails.

Before using email functionality, configure your SMTP credentials in the relevant PHP files.

**Do not commit real Gmail passwords, SMTP credentials, API keys, or other secrets to GitHub.**

### 7. Run the Application

Open:

```text
http://localhost/MOVIE-TICKET-BOOKING-/
```

or open the application's login page through the appropriate PHP path.

## 🧪 Example User Flow

```text
Create Account
      ↓
Verify OTP
      ↓
Login
      ↓
Choose Movie
      ↓
Choose Date
      ↓
Choose Show Time
      ↓
Choose Seats
      ↓
Choose Food
      ↓
View Bill
      ↓
Apply Membership Discount
      ↓
Calculate GST
      ↓
Confirm Booking
      ↓
Receive Booking Email
```

## 💡 Concepts Demonstrated

This project demonstrates practical concepts including:

* Client-server web application development
* PHP server-side programming
* MySQL database integration
* CRUD-style database operations
* Session management
* Form handling
* Input validation
* Dynamic seat allocation
* Database-driven booking
* Email integration
* Billing and calculation logic
* Membership-based discounts
* Responsive web design
* Frontend and backend integration

## 🔮 Future Improvements

The following improvements could make the project more production-ready:

* Use prepared statements instead of directly concatenating SQL input
* Hash passwords using `password_hash()`
* Move SMTP credentials to environment variables
* Add stronger server-side input validation
* Implement proper payment-gateway integration
* Add transaction handling for concurrent seat bookings
* Improve database normalization instead of maintaining separate seat tables for individual shows
* Add an admin dashboard
* Add movie search and filtering
* Add booking cancellation and refund functionality
* Add QR-code based e-tickets
* Add automated testing
* Improve mobile responsiveness
* Add HTTPS and production security configuration

## ⚠️ Security Note

This project is an educational/demo application and should **not be deployed to production without security improvements**.

For example, the current code contains direct SQL construction and SMTP credentials/configuration in PHP files. These should be replaced with secure practices such as prepared statements, password hashing, environment variables, and proper secret management before deployment.

## 👨‍💻 Author

**M Gunal**

Computer Science & Engineering

### GitHub

[Gunalm232](https://github.com/Gunalm232)

### Project Repository

[Movie Ticket Booking System](https://github.com/Gunalm232/MOVIE-TICKET-BOOKING-)

---

⭐ If you find this project useful, consider giving the repository a star.

## 📄 License

This project is intended for educational and academic purposes.
