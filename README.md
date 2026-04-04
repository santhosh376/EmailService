# EmailService

A Spring Boot service that consumes email jobs from **Apache Kafka** and delivers them over **SMTP**. It is wired for [Mailtrap](https://mailtrap.io/) sandbox SMTP so you can test sends safely without delivering to real inboxes.

## What it does

1. Listens to the Kafka topic `user_signedIn` (consumer group `EmailService`).
2. Deserializes each message as JSON into `EmailDto` (`to`, `from`, `subject`, `body`).
3. Opens an authenticated SMTP session and sends the message via `EmailUtil.sendEmail`.

The main flow lives in `SendEmailConsumer` and `EmailUtil`.

## Producer and how this fits in

This repository contains **only the consumer** (and SMTP sending). The **Kafka producer** that publishes sign-in email jobs lives in a separate codebase.

The **userService** microservice is the **Kafka producer**: it publishes JSON payloads to **`user_signedIn`** using the same shape as `EmailDto` (see example below). To run the full flow you need Kafka, a running userService (or any producer that matches this contract), and this EmailService consumer.
userService microservice link:
[User Service Authorization](https://github.com/santhosh376/userServiceAuthorization)


## Stack

| Piece | Technology |
| --- | --- |
| Runtime | Java 21 |
| Framework | Spring Boot 3.3.2 |
| Messaging | Spring Kafka |
| Mail | JavaMail (`javax.mail`) over SMTP (TLS) |

## Prerequisites

- **JDK 21** and **Maven** (or use the included `./mvnw`).
- A running **Kafka** broker and the topic **`user_signedIn`** (create it if your broker does not auto-create topics).
- A **Mailtrap** account (or another SMTP server); the project is configured for Mailtrap’s sandbox host `sandbox.smtp.mailtrap.io` on port **2525**.

## Configuration

- Application name is set in `src/main/resources/application.properties`.
- **Kafka:** `spring.kafka.bootstrap-servers` is not set in this repo’s `application.properties`. Spring Boot uses **`localhost:9092`** by default, which is enough for many local setups. Override it (and add TLS/SASL if needed) when Kafka is not local, for example:

  ```properties
  spring.kafka.bootstrap-servers=localhost:9092
  ```

- **SMTP** host, port, and credentials are currently set in `SendEmailConsumer`. For production or shared repos, move username and password to environment variables or Spring configuration and **do not commit secrets**.

- **Payload vs. envelope:** The Kafka **message value** must be a **JSON string** matching `EmailDto`. The `from` field exists on the DTO but the visible **From** address in the email is set in `EmailUtil` (Mailtrap sandbox), not from `EmailDto.from`, unless you change that code.

## Run the application

```bash
./mvnw spring-boot:run
```

Or build and run the JAR:

```bash
./mvnw -q package -DskipTests
java -jar target/EmailService-0.0.1-SNAPSHOT.jar
```

Ensure Kafka is reachable and produce a test message whose **value** is JSON matching `EmailDto`:

```json
{
  "to": "recipient@example.com",
  "from": "sender@example.com",
  "subject": "Welcome to Phonepay",
  "body": "Have a pleasant payment experience"
}
```

After the consumer processes the message, you should see the email in your Mailtrap sandbox inbox (if credentials and SMTP settings match your Mailtrap inbox).

**Test without userService** (Kafka CLI), sending the JSON as a single line for the record value:

```bash
kafka-console-producer --bootstrap-server localhost:9092 --topic user_signedIn
```

Paste one line of JSON (no line breaks), then Enter.

This app includes `spring-boot-starter-web` but defines **no REST controllers**; it only reacts to Kafka messages (the default HTTP port is still **8080** unless you change it).

## Tests

```bash
./mvnw test
```

## Screenshot

Successful end-to-end test: a **Welcome to Phonepay** message captured in the Mailtrap sandbox (Kafka consumer → SMTP → Mailtrap).

![Kafka Email Consumer Mailtrap](images/kafka-email-consumer-mailtrap.png)

## Project layout

```
src/main/java/org/example/emailservice/
├── EmailServiceApplication.java    # Spring Boot entry point
├── consumer/
│   └── SendEmailConsumer.java      # @KafkaListener → JSON → SMTP send
├── dto/
│   └── EmailDto.java               # Payload shape for Kafka messages
└── utils/
    └── EmailUtil.java              # MimeMessage build + Transport.send
```

## License

No license is specified in this repository; add one if you intend to distribute the code.
