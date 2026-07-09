# System Architecture

## Overview

The application consists of two Docker containers connected through a Docker network.

```
                    +----------------------+
                    |        User          |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    |       Browser        |
                    | localhost:7860       |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    |      Langflow        |
                    |   Docker Container   |
                    +----------+-----------+
                               |
               +---------------+---------------+
               |                               |
               v                               v
     +--------------------+        +----------------------+
     | PostgreSQL 16      |        |   Groq Cloud API     |
     | Docker Volume      |        | OpenAI-Compatible    |
     +--------------------+        +----------------------+
```

## Components

### Browser

Provides access to the Langflow user interface.

### Langflow

Runs inside a Docker container and allows users to create and execute AI workflows.

### PostgreSQL

Stores Langflow configuration and application data using a persistent Docker volume.

### Groq Cloud API

Processes prompts and returns AI-generated responses through an OpenAI-compatible API.

---

## Application Flow

1. User submits a prompt in Langflow.
2. Langflow processes the request.
3. The request is sent to the Groq API.
4. Groq returns the generated response.
5. Langflow displays the response to the user.

---

## Deployment

Docker Compose manages the Langflow and PostgreSQL containers, networking, and persistent storage.