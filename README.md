# 💰 Interest Calculator

## 🔎 Project Overview

Interest Calculator is a web application built with Spring Boot and MySQL for calculating day-wise and month-wise simple interest, and recurring deposit (RD) maturity values. It saves calculation history and can be installed on a phone or computer as a Progressive Web App (PWA).

## ✨ Features

### 🧮 Calculator

- 📅 Day-wise simple interest, with automatic day counting between two dates
- 🗓️ Month-wise simple interest
- 🏦 RD maturity projection based on monthly deposit, rate, tenure and start date
- 📋 Results card with principal or deposit, rate, period, interest and total or maturity value
- ✅ Client-side and server-side validation with inline error messages

### 🕘 History

- Saves every calculation, with the most recent first
- Reloads a past calculation with one click
- Deletes single entries or clears the history for one calculator type
- History is shared by all users of the same deployment

### 📲 Installable App

- Web app manifest, icons and service worker
- Offline caching of the app interface (calculations and history need a server connection)

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| 🌐 HTML, 🎨 CSS, ⚡ JavaScript | Frontend |
| ☕ Java 17 | Programming language |
| 🍃 Spring Boot 3 | Backend and REST API |
| 🐬 MySQL 8+ | Database |
| 📦 Maven | Build tool |
| 📲 PWA | Installable app support |
| ☁️ Railway | Deployment |

## 📁 Project Structure

```text
Interest_Calculator/
├── screenshots/                          # Application screenshots
├── src/
│   ├── main/
│   │   ├── java/com/yourcompany/interestcalc/
│   │   │   ├── InterestCalculatorApplication.java
│   │   │   ├── controller/
│   │   │   │   └── InterestController.java
│   │   │   ├── service/
│   │   │   │   └── InterestService.java
│   │   │   ├── model/
│   │   │   │   ├── DaywiseInterest.java
│   │   │   │   ├── MonthwiseInterest.java
│   │   │   │   └── RecurringDepositInterest.java
│   │   │   ├── repository/
│   │   │   │   ├── DaywiseInterestRepository.java
│   │   │   │   ├── MonthwiseInterestRepository.java
│   │   │   │   └── RecurringDepositRepository.java
│   │   │   ├── dto/
│   │   │   │   ├── DaywiseRequest.java
│   │   │   │   ├── MonthwiseRequest.java
│   │   │   │   ├── InterestResponse.java
│   │   │   │   ├── RecurringDepositRequest.java
│   │   │   │   ├── RecurringDepositResponse.java
│   │   │   │   └── RecurringDepositRow.java
│   │   │   └── exception/
│   │   │       ├── GlobalExceptionHandler.java
│   │   │       └── InvalidDateRangeException.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   │           ├── index.html
│   │           ├── manifest.json
│   │           ├── service-worker.js
│   │           ├── css/style.css
│   │           ├── js/app.js
│   │           └── icons/
│   └── test/java/.../InterestCalculatorApplicationTests.java
├── pom.xml
└── README.md
```

## 💻 Installation and Setup

### Requirements

- Java 17 or later
- Maven 3.8 or later
- MySQL 8 or later
- Git

### Steps

1. Clone the repository:

```bash
git clone https://github.com/sanikadshinde264/Interest_Calculator.git
cd Interest_Calculator
```

2. Create the database:

```sql
CREATE DATABASE interest_calc;
```

3. Set your MySQL credentials in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/interest_calc?createDatabaseIfNotExist=true
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password
```

## ▶️ How to Run the Project

Start the application:

```bash
mvn spring-boot:run
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

## 📸 Screenshots

### Day-wise Calculator

![Day-wise interest calculator](screenshots/daywise.png)

### Month-wise Calculator

![Month-wise interest calculator](screenshots/monthwise.png)

### RD Projection

![Recurring deposit projection](screenshots/rd.png)

## 🚀 Live Demo

[View Interest Calculator](https://interestcalculator-production-05d8.up.railway.app/) (deployed on Railway)

## 🔮 Future Enhancements

- Add compound interest calculations
- Add user accounts with private history
- Export history to CSV or PDF
- Add interest growth charts
- Add dark mode

## 👩‍💻 Author

**Sanika Shinde**

- 📧 **Email:** [sanikadeepakshinde@gmail.com](mailto:sanikadeepakshinde@gmail.com)
- 💼 **LinkedIn:** [linkedin.com/in/sanikadshinde264](https://www.linkedin.com/in/sanikadshinde264)
- 🐙 **GitHub:** [github.com/sanikadshinde264](https://github.com/sanikadshinde264)

  ---
 
⭐ Thank you for visiting my repository!
