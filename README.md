# Student Survey Platform — GMU Campus Visit Feedback System

## 🎥 Demo Video

[Click here to watch the demo](https://drive.google.com/file/d/1QFzyWA0aKvHS_-tgzTckFyOZXurJZfCS/view?usp=sharing)

A Spring Boot microservice for collecting and processing post-visit feedback from prospective students visiting George Mason University.  
Includes CI/CD pipelines built with Jenkins and deployed on AWS EC2.


## Features
- REST API for survey submission
- Validates form fields (name, email, satisfaction rating, etc.)
- Collects feedback on campus experience and student interests
- Persists survey responses in MySQL via Spring Data JPA
- Accessible via public endpoint hosted on AWS EC2
- Jenkins pipeline for automated build, test, and deployment

## Tech Stack
| Category      | Tools/Technologies            |
|---------------|-------------------------------|
| Language      | Java 17                       |
| Framework     | Spring Boot                   |
| Build Tool    | Maven                         |
| DevOps        | Jenkins, GitHub, Docker       |
| Cloud Hosting | AWS EC2 (Ubuntu instance)     |
| CI/CD         | Jenkins Pipeline + GitHub Webhooks |
| Deployment    | JAR via SCP or Docker (optional) |

---

## Database configuration

The service persists surveys with Spring Data JPA and MySQL. Set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` in the runtime environment before starting the application.

## Run the local demo

With JDK 17 or 21 installed, run `bash ./mvnw spring-boot:run -Dspring-boot.run.profiles=demo`. Open `http://localhost:8080/api/surveys`. The demo profile uses an in-memory H2 database and starts with an empty survey list.

```sh
curl -X POST http://localhost:8080/api/surveys -H 'Content-Type: application/json' -d '{"firstName":"Demo","lastName":"Visitor"}'
```
