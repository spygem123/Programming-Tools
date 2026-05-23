# Programming Tools Project

A basic Java/Maven ordering application built as a hands-on exploration of modern development tooling and infrastructure. The app itself is intentionally simple — it creates, validates, and manages JSON-based orders — because the real focus of this project was the surrounding ecosystem.

## What it does

- Creates and validates JSON order objects
- Basic order management logic (create, verify, process)
- Unit tested with JUnit
- Sends email notifications via [angus-mail](https://eclipse-ee4j.github.io/angus-mail/)
- Emits telemetry data via [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)

## Tech Stack

| Area | Technology |
|---|---|
| Language | Java |
| Build tool | Maven |
| Containerisation | Docker |
| Version control & CI/CD | GitLab |
| Testing | JUnit |
| Mailing | angus-mail |
| Telemetry | OpenTelemetry Collector |

## Architecture Overview

The project runs across multiple Docker containers:

- **GitLab container** — self-hosted GitLab instance for version control and CI/CD pipelines
- **App container** — the Java/Maven ordering application
- **OpenTelemetry Collector container** — collects and exports telemetry from the app

The GitLab CI/CD pipeline automatically builds the project and runs the JUnit test suite on every push.

## What I learned

This project was primarily about getting comfortable with the tooling used in real-world software development:

- Setting up and managing a **self-hosted GitLab** instance in Docker
- Writing a **CI/CD pipeline** that builds and tests automatically
- **Containerising** a Java application with Docker
- Integrating **telemetry** from scratch using OpenTelemetry
- Writing proper **unit tests** with JUnit
- Hooking up a **transactional mailing service** with angus-mail

## Notes

This project is self-hosted on a private GitLab/Gitea instance and does not have a public repository URL.
