# StudySwap — CareerSwami Project 1

A full-stack study-session booking application built with Java 21, Spring Boot, Spring Data JPA, MySQL 8, HTML, CSS and JavaScript.

## 1. Requirements

- Java JDK 21
- Maven 3.9+
- MySQL Server 8.0+
- IntelliJ IDEA or VS Code (optional)

## 2. Create the database

Start MySQL, then run the SQL script:

```bash
mysql -u root -p < database/schema.sql
```

The script creates `studyswap`, the two tables and the three required sessions. The application also seeds missing sessions at startup.

## 3. Configure your MySQL credentials

The default local settings are username `root` and password `root`. Change them in `src/main/resources/application.properties`, or set environment variables:

Windows PowerShell:
```powershell
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_mysql_password"
```

macOS/Linux:
```bash
export DB_USERNAME=root
export DB_PASSWORD='your_mysql_password'
```

Never commit real passwords to a public repository.

## 4. Run the application

From the project root:

```bash
mvn clean test
mvn spring-boot:run
```

Open `http://localhost:8080` in your browser.

Health check:
```bash
curl http://localhost:8080/api/health
```

Expected:
```json
{"status":"UP","application":"StudySwap"}
```

## 5. API quick test

List sessions:
```bash
curl http://localhost:8080/api/sessions
```

Book a seat:
```bash
curl -i -X POST http://localhost:8080/api/bookings \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"S1","alias":"owl42"}'
```

List bookings for a session:
```bash
curl http://localhost:8080/api/sessions/S1/bookings
```

Cancel booking (replace 1 with the returned booking ID):
```bash
curl -i -X DELETE http://localhost:8080/api/bookings/1
```

## 6. Prove the capacity rule

For a clean test, use S1 (capacity 3) and three different fictional aliases. Book `owl42`, `fox17`, and `cat99` successfully. Then send a fourth request:

```bash
curl -i -X POST http://localhost:8080/api/bookings \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"S1","alias":"bear10"}'
```

Expected status: `409 Conflict`

Expected body:
```json
{"error":"session_full","message":"This session has no places left."}
```

The booking count must remain three. Cancel one of the successful bookings and repeat the fourth alias request; it should then succeed.

## 7. Persistence test

1. Create one or more bookings.
2. Stop the application with Ctrl+C.
3. Start it again using `mvn spring-boot:run`.
4. Call `GET /api/sessions/S1/bookings`.
5. Confirm the earlier bookings are still present.

## 8. Test suite

Run:
```bash
mvn test
```

The automated service tests cover capacity, rejection of the fourth booking, unknown sessions, duplicate aliases, and cancellation followed by rebooking. The test profile uses an in-memory H2 database for repeatable automated tests. The actual application uses MySQL.

## 9. Project structure

```text
StudySwap/
├── database/schema.sql
├── docs/API-CONTRACT.md
├── docs/ERD.md
├── src/main/java/in/studyswap/
│   ├── config/
│   ├── controller/
│   ├── dto/
│   ├── exception/
│   ├── model/
│   ├── repository/
│   └── service/
├── src/main/resources/
│   ├── static/
│   └── application.properties
├── src/test/
├── pom.xml
└── README.md
```

## 10. Design decisions

- Fictional aliases only; there are no accounts, passwords or payments.
- The same alias cannot book the same session twice.
- Cancellation deletes the booking row, returning the seat to the pool.
- Data is stored in MySQL, not an in-memory collection.
- A pessimistic write lock on the session row serializes concurrent booking attempts for that session.
- A foreign key prevents bookings for sessions that do not exist.
- A unique key on `(session_id, alias)` prevents duplicate bookings at database level.

## 11. Submission checklist

- [ ] Run the application successfully on your computer.
- [ ] Run `mvn test` and retain the actual test output.
- [ ] Capture the health endpoint response.
- [ ] Capture the three successful bookings.
- [ ] Capture the rejected fourth booking (HTTP 409).
- [ ] Capture cancellation and successful rebooking.
- [ ] Restart the server and capture persisted bookings.
- [ ] Review and personalize this README.
- [ ] Push the project to your GitHub repository.
- [ ] Set repository visibility to Public, or provide a viewable Drive link.
- [ ] Paste the repository/link into the CareerSwami dashboard.

## 12. AI assistance disclosure

This project starter was prepared with AI assistance. Review, run and understand the code yourself, verify the test results on your machine, and disclose the assistance in your submission as required by the CareerSwami brief. Do not claim tests passed unless you ran them and observed the results.
