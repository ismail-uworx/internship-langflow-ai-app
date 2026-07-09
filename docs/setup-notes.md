# Setup Guide

## Requirements

Install:

- Docker Desktop
- WSL 2 (Windows)
- Git

---

## Clone the Repository

```bash
git clone <repository-url>
cd internship-langflow-ai-app
```

---

## Configure Environment Variables

Copy:

```
.env.example
```

to

```
.env
```

Update the following values:

```env
POSTGRES_PASSWORD=your_secure_password
GROQ_API_KEY=your_groq_api_key
OPENAI_API_KEY=your_groq_api_key
```

---

## Start the Containers

```bash
docker compose up
```

or

```bash
docker compose up -d
```

---

## Verify the Containers

```bash
docker ps
```

Expected containers:

- langflow-app
- langflow-postgres

---

## Access the Application

Open:

```
http://localhost:7860
```

The Langflow dashboard should load successfully.

---

## Stop the Application

```bash
docker compose down
```