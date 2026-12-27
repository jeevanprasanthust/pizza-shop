# Pizza Shop API

A REST API for a pizza shop, built as an exercise for a Platzi Spring Boot course.

## Stack

- Java 17, Spring Boot 3.1 (Web, Data JPA, Security)
- JWT authentication with [java-jwt](https://github.com/auth0/java-jwt) (HS256)
- MySQL
- Gradle (wrapper included)

## Configuration

Secrets and connection settings come from environment variables. Nothing has a
committed default, so **the application fails to start if any of them is missing**.

| Variable      | Description                                    | Example                                  |
|---------------|------------------------------------------------|------------------------------------------|
| `DB_URL`      | JDBC URL of the MySQL database                 | `jdbc:mysql://localhost:3306/pizzeria`   |
| `DB_USERNAME` | Database user                                  | `change-me`                              |
| `DB_PASSWORD` | Database password                              | `change-me`                              |
| `JWT_SECRET`  | HMAC key used to sign and verify JWTs (HS256)  | output of `openssl rand -base64 48`      |

`JWT_SECRET` should be a random value of **at least 256 bits (32 bytes)**, the
minimum key length recommended for HS256. Changing it invalidates every token
already issued.

A template is in [`project-pizza/.env.example`](project-pizza/.env.example).
Copy it to `.env` (ignored by git) and fill in real values.

## Running

Requires JDK 17 (the bundled Gradle 7.6 wrapper does not run on JDK 21) and a
reachable MySQL database. `Insert Data Pizzeria.sql` contains sample data.

```bash
cd project-pizza
set -a; source .env; set +a
./gradlew bootRun
```

Or build a jar and run it:

```bash
./gradlew build -x test
java -jar build/libs/project-pizza-0.0.1-SNAPSHOT.jar
```
