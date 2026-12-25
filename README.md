# 🔐 Secure Login System

**A Python-based web authentication application designed to demonstrate secure user registration, authentication, session management, and protection against common login vulnerabilities.**

## 📌 Project Overview

The Secure Login System is a web-based authentication application developed using **Python, Flask, and SQLite**. It focuses on implementing essential security practices to protect user accounts and manage authentication safely.

The application incorporates password hashing, input validation, CSRF protection, session security, and persistent login-attempt tracking to strengthen the authentication process.

## ✨ Key Features

- **Secure User Registration** – Validates user details and prevents duplicate usernames and email addresses.
- **Password Hashing** – Uses Werkzeug's Scrypt-based password hashing to avoid storing plaintext passwords.
- **Password Validation** – Enforces password requirements, including uppercase, lowercase, numeric, and special characters.
- **Secure Authentication** – Verifies user credentials and provides generic error messages for failed login attempts.
- **SQL Injection Protection** – Uses parameterized SQL queries to prevent SQL injection through user inputs.
- **Brute-Force Protection** – Temporarily locks accounts after five consecutive failed login attempts.
- **Persistent Login Tracking** – Stores failed login-attempt information in SQLite.
- **Session Management** – Uses secure session configuration and protected dashboard access.
- **CSRF Protection** – Implements Flask-WTF CSRF protection for form submissions.
- **Secure Logout** – Clears the active session when the user logs out.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | Web application framework |
| SQLite | User and login-attempt database |
| Werkzeug | Password hashing and verification |
| Flask-WTF | CSRF protection |
| HTML & CSS | User interface |

## 🏗️ Application Architecture

```text
                 User
                  |
                  v
          Registration / Login
                  |
                  v
           Input Validation
                  |
                  v
          Authentication Logic
                  |
          +-------+-------+
          |               |
          v               v
     Password         Login Attempt
      Hashing           Tracking
          |               |
          +-------+-------+
                  |
                  v
             SQLite DB
                  |
                  v
          Session Management
                  |
                  v
              Dashboard
                  |
                  v
                Logout
```

## 🔒 Security Implementation

| Security Mechanism | Implementation |
|---|---|
| Password Storage | Scrypt password hashing |
| SQL Injection | Parameterized queries |
| CSRF Attacks | Flask-WTF protection |
| Brute-Force Attempts | Five-attempt account lockout |
| Session Security | HttpOnly, SameSite and Secure cookie settings |
| Unauthorized Access | Protected dashboard route |
| Password Policy | Length and character validation |

## 🧪 Testing & Validation

The application was tested against the following scenarios:

- Successful user registration.
- Successful login and dashboard access.
- Rejection of invalid credentials.
- Account lockout after five failed login attempts.
- Automatic account unlock after the lockout period.
- SQL injection payload rejection.
- Password hash verification.
- Duplicate username and email prevention.
- Session termination after logout.
- Unauthorized dashboard access prevention.

## 📂 Project Structure

```text
Secure-Login-System/
│
├── Secure_Login_System.ipynb
├── README.md
├── requirements.txt
│
└── screenshots/
    ├── registration.png
    ├── dashboard.png
    ├── invalid_login.png
    ├── account_lockout.png
    ├── sql_injection_protection.png
    └── password_hashing.png
```

## ⚙️ Installation & Execution

### 1. Clone the repository

```bash
git clone https://github.com/abishekr19/Secure-Login-System.git
```

### 2. Navigate to the project directory

```bash
cd Secure-Login-System
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

Open `Secure_Login_System.ipynb` in Google Colab or Jupyter Notebook and execute the notebook cells in sequence.

## 🎯 Learning Outcomes

This project demonstrates practical implementation of:

- Secure authentication workflows.
- Password hashing and verification.
- Database security and parameterized queries.
- Session-based access control.
- CSRF protection.
- Brute-force attack mitigation.
- Secure web application development practices.

## 🚀 Future Enhancements

- Two-Factor Authentication (2FA).
- Password reset and recovery functionality.
- Email-based account verification.
- Enhanced security logging and monitoring.
- Production deployment with HTTPS and hardened configuration.

## ⚠️ Security Note

This project is intended for educational and demonstration purposes. Additional security reviews, production-grade configuration, and deployment hardening are required before using it to protect real user accounts.

## 👨‍💻 Author

**Abishek R**

---

**Build Secure. Authenticate Safely. Protect Every Session.**
