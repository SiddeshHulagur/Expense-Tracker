# Expense Tracker

A Spring Boot, MongoDB, and vanilla JavaScript expense tracker. The app is public and does not require login or registration.

## Run locally

1. Install Java 21 and ensure MongoDB is running locally, or set `SPRING_DATA_MONGODB_URI` to a hosted MongoDB instance.
2. From the project directory, run:

   ```powershell
   $env:JAVA_HOME = "C:\Program Files\Java\jdk-21"
   $env:Path = "$env:JAVA_HOME\bin;$env:Path"
   .\mvnw.cmd spring-boot:run
   ```

3. Open http://localhost:8090.

## Configuration

- `SPRING_DATA_MONGODB_URI`: MongoDB connection string (defaults to `mongodb://localhost:27017`).
- `SPRING_DATA_MONGODB_DATABASE`: Database name (defaults to `expense_tracker`).
- `SERVER_PORT` or `PORT`: HTTP port (defaults to `8090`).

## Build

```powershell
.\mvnw.cmd clean package
```
