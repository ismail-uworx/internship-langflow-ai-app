# Internship Langflow AI App

## Overview

This project demonstrates how to deploy **Langflow** using **Docker Compose** and connect it to the **Groq Cloud API** through an **OpenAI-compatible endpoint**.

The application runs entirely inside Docker containers, making it easy for anyone to clone the repository, configure environment variables, and start the project without installing Langflow directly on their operating system.

---

## Objectives

- Deploy Langflow using Docker Compose
- Use PostgreSQL as the application database
- Connect Langflow to the Groq Cloud API
- Build AI conversation flows visually
- Secure sensitive information using environment variables
- Follow basic OWASP secure coding practices

---

## Features

- Dockerized Langflow deployment
- PostgreSQL 16 database
- Groq Cloud integration
- OpenAI-compatible API support
- Persistent Docker volumes
- Environment variable configuration

---

## Tech Stack

- Langflow
- Docker
- Docker Compose
- PostgreSQL 16
- Groq Cloud API
- Git & GitHub
- WSL 2 (Windows)

---

## Project Structure

```text
.
├── docs/
│   ├── architecture.md
│   ├── provider-research.md
│   ├── security.md
│   └── setup.md
├── scripts/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

---

## Prerequisites

Install the following software before running the project:

- Docker Desktop
- WSL 2 (Windows)
- Git

---

## Getting Started

### Clone the repository

```bash
git clone <repository-url>
cd internship-langflow-ai-app
```

### Configure Environment Variables

Copy:

```
.env.example
```

to

```
.env
```

Update the following variables:

```env
POSTGRES_PASSWORD=your_secure_password
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_groq_api_key
```

---

### Start the application

```bash
docker compose up
```

or

```bash
docker compose up -d
```

---

### Verify the containers

```bash
docker ps
```

Expected containers:

- langflow-app
- langflow-postgres

---

### Open Langflow

Visit:

```
http://localhost:7860
```

---

## Docker Services

| Service | Purpose |
|----------|---------|
| PostgreSQL | Stores Langflow data |
| Langflow | Visual AI workflow builder |

Docker volumes are used to persist database and application data.

---

## Security

- Store secrets in `.env`
- Never commit `.env`
- Commit only `.env.example`
- Use strong passwords instead of placeholder values
- Follow OWASP secure coding practices

---

## Documentation

Additional documentation is available in the `docs` directory:

- Architecture
- Setup Guide
- Provider Research
- Security Notes

---

## Contributors

(Ismail Rana, Basim Irfan, Momina Shahid)