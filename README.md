# Registration & Login (Java + JDBC + MySQL)

A minimal, interview-ready console app that demonstrates secure user registration and login with password hashing.

## Tech Stack
- Java 17, Maven
- MySQL 8.x, JDBC
- SHA‑256 hashing (for interview demo)

> For production, prefer strong password hashing like bcrypt/Argon2 (e.g., Spring Security).

## Setup

### 1) Database
1. Start MySQL and create schema/table:
   ```sql
   -- mysql -u root -p
   SOURCE mysql.sql;
   ```

### 2) Configure DB connection
Edit `src/main/java/com/dev/auth/DBConnection.java` and set your MySQL user/password.

### 3) Build & Run
```bash
mvn -v          # ensure Maven is installed
mvn compile

# Register a user
mvn exec:java -Dexec.mainClass="com.dev.auth.Register"

# Login
mvn exec:java -Dexec.mainClass="com.dev.auth.Login"
```

> If `exec:java` is unavailable, you can run from your IDE or use:
> ```bash
> javac -cp target/classes:~/.m2/repository/mysql/mysql-connector-java/8.3.0/mysql-connector-java-8.3.0.jar -d target/classes src/main/java/com/dev/auth/*.java
> java -cp target/classes:~/.m2/repository/mysql/mysql-connector-java/8.3.0/mysql-connector-java-8.3.0.jar com.dev.auth.Register
> ```
