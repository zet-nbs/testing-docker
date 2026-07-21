# Testing Docker

This repository contains Docker-based applications and CI/CD experiments developed as part of the KADA (Korea-ASEAN Digital Academy) training program.

## Repository Structure

```text
testing-docker/
│
├── lab-docker/
│   └── catatan-app/
│       ├── Dockerfile
│       ├── docker-compose.yml
│       ├── package.json
│       ├── server.js
│       └── ...
│
└── Jenkinsfile
```

## Catatan App

`catatan-app` is a simple Node.js application that provides an API for managing notes. The application is containerized using Docker and uses MongoDB as its database.

### Features

- Create notes via REST API
- MongoDB integration
- Dockerized application
- Docker Compose support
- Jenkins CI/CD pipeline
- GitHub webhook integration using ngrok

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Docker
- Docker Compose
- Jenkins
- GitHub
- ngrok

## Prerequisites

Before running the project, ensure the following are installed:

- Docker Desktop
- Git
- Jenkins
- ngrok (optional, for GitHub webhooks)

## Running the Application

Navigate to the application directory:

```bash
cd lab-docker/catatan-app
```

Build and run the containers:

```bash
docker compose up -d --build
```

Check running containers:

```bash
docker ps
```

Stop the application:

```bash
docker compose down
```

## API Endpoints

### Create Note

```http
POST /notes
```

Example using PowerShell:

```powershell
Invoke-RestMethod `
-Uri "http://localhost:8080/notes" `
-Method Post `
-Headers @{"Content-Type"="application/json"} `
-Body '{"text":"Hello from Docker"}'
```

Example Response:

```json
{
    "id": 1,
    "text": "Hello from Docker"
}
```

## Jenkins CI/CD Pipeline

This repository uses Jenkins for Continuous Integration and Deployment.

### Pipeline Stages

1. Checkout source code from GitHub
2. Build Docker image
3. Deploy containers using Docker Compose

Example Jenkinsfile:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git(
                    branch: 'main',
                    url: 'https://github.com/zet-nbs/testing-docker.git'
                )
            }
        }

        stage('Build') {
            steps {
                dir('lab-docker/catatan-app') {
                    bat 'docker compose build'
                }
            }
        }

        stage('Deploy') {
            steps {
                dir('lab-docker/catatan-app') {
                    bat 'docker compose up -d'
                }
            }
        }
    }
}
```

## GitHub Webhook with ngrok

Expose Jenkins locally:

```bash
ngrok http 8080
```

Example output:

```text
https://your-ngrok-url.ngrok-free.dev
```

Configure GitHub Webhook:

```text
Settings
→ Webhooks
→ Add webhook
```

Payload URL:

```text
https://your-ngrok-url.ngrok-free.dev/github-webhook/
```

Content Type:

```text
application/json
```

Event:

```text
Just the push event
```

## Development Workflow

```text
Developer
   ↓
git push
   ↓
GitHub
   ↓
Webhook
   ↓
Jenkins
   ↓
Docker Compose
   ↓
Application Deployment
```

## Contributors

- Oki Banaf
- KADA 2026 Team

## License

This project is intended for educational and training purposes.
