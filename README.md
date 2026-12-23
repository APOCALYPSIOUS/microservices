# Course enrolment microservices

Students, courses and enrolments, each in its own Spring Boot service, with the infrastructure a distributed system needs around them.

**Stack:** Java 17 · Spring Boot 3 · Spring Cloud (Gateway, Eureka, Config, Bus, OpenFeign) · Kafka · MySQL · Zipkin · Docker Compose

## Architecture

```mermaid
flowchart TB
    C[Client] --> G[API Gateway :8085]
    G --> E[EtudiantService<br/>students :8081]
    G --> K[CoursService<br/>courses :8080]
    G --> I[InscriptionService<br/>enrolments :8082]
    I -->|OpenFeign / WebClient| E
    I -->|OpenFeign / WebClient| K
    R[Eureka :8761] -. discovery .- G
    F[Config Server :8088] -. config .- E & K & I
    F --- Q[(Git config repo)]
    E & K & I --> M[(MySQL)]
```

- **Gateway** routes `/etudiant/**`, `/cour/**` and `/inscription/**` to services found through Eureka.
- **Config Server** reads settings from the [ConfigServer](https://github.com/APOCALYPSIOUS/ConfigServer) repository. Spring Cloud Bus sends refresh events over Kafka.
- **InscriptionService** checks that the student and course exist before saving an enrolment, then combines data from both services when listing them.
- **Zipkin** collects traces at http://localhost:9411.

## Run it

```bash
docker compose up -d     # Kafka, Zipkin, MySQL
```

Create the `cour`, `etudiant` and `inscriptions` databases in MySQL. Database credentials come from the config repository, so to use your own, point `spring.cloud.config.server.git.uri` at a copy of it.

Then start each service with `./mvnw spring-boot:run` in its folder, in this order: `EurekaServer`, `ConfigServer`, `EtudiantService`, `CoursService`, `InscriptionService`, `ApiGateway`.

## Main endpoints (through the gateway)

| Method | Path | |
|---|---|---|
| GET | `/etudiant/getetud` | List students |
| POST | `/etudiant/addetud` | Add a student |
| GET | `/cour/getcour` | List courses |
| POST | `/cour/addcour` | Add a course |
| GET | `/inscription/getins` | List enrolments with student and course details |
| POST | `/inscription/addins` | Enrol a student: `{"etudiant": 1, "cour": 1}` |
| GET | `/inscription/getetudiantbyCourid/{id}` | Students on a course |
| GET | `/inscription/getCoursbyEtudid/{id}` | Courses of a student |
