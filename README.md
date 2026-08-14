# Example Voting App

A distributed voting application built with multiple technology stacks, demonstrating containerized microservices with Docker and docker-compose.

## Overview

This project is a multi-tier voting application where users can cast votes, which are processed through a message queue and displayed in real-time results. It showcases multiple implementation options (.NET, Python, Java) for different components.

## Architecture

The application consists of three main components:

### 1. **Vote Service**
- User-facing interface for casting votes
- Available in multiple implementations:
  - **Python**: Flask-based web application
  - **.NET**: ASP.NET Core application
- Handles vote submissions and message queue integration

### 2. **Worker Service**
- Processes votes from the message queue
- Persists votes to the database
- Available in multiple implementations:
  - **Java**: Maven-based worker
  - **.NET**: .NET Core worker service
- Runs as a background service

### 3. **Result Service**
- Displays real-time vote results
- Updates using SignalR (real-time communication)
- Available in multiple implementations:
  - **Node.js**: Express-based service
  - **.NET**: ASP.NET Core with SignalR
- Retrieves data from the database

## Prerequisites

- Docker and Docker Compose
- (Optional) Python 3.x, .NET SDK, Java JDK for local development

## Quick Start

To run the entire application stack:

```bash
docker-compose up -d
```

This will start all services:
- Vote application: http://localhost:5000
- Result application: http://localhost:5001
- PostgreSQL/MySQL database
- Message queue (Redis/RabbitMQ)

To stop the services:

```bash
docker-compose down
```

## Project Structure

```
.
├── vote/                    # Voting application
│   ├── app.py              # Python Flask app
│   ├── requirements.txt     # Python dependencies
│   ├── Dockerfile          # Python Docker image
│   ├── dotnet/             # .NET implementation
│   ├── static/             # Static assets
│   └── templates/          # HTML templates
│
├── worker/                 # Vote processing worker
│   ├── Dockerfile          # Java Docker image
│   ├── pom.xml            # Maven configuration
│   ├── src/               # Java source code
│   ├── dotnet/            # .NET implementation
│   └── target/            # Build output
│
├── result/                # Results display service
│   ├── server.js          # Node.js Express server
│   ├── package.json       # Node.js dependencies
│   ├── Dockerfile         # Node.js Docker image
│   ├── dotnet/            # .NET implementation
│   ├── views/             # Frontend views
│   └── wwwroot/           # Static files (for .NET)
│
├── docker-compose.yml      # Orchestration configuration
└── ExampleVotingApp.sln   # Visual Studio solution file
```

## Technology Stack

### Frontend
- HTML5
- CSS
- JavaScript (jQuery, Angular, Socket.io)

### Backend Options
- **Python**: Flask
- **.NET**: ASP.NET Core
- **Java**: Spring Boot (or custom implementation)
- **Node.js**: Express

### Data & Messaging
- PostgreSQL / MySQL (persistent storage)
- Redis / RabbitMQ (message queue)

### Real-time Communication
- SignalR (.NET)
- Socket.io (Node.js)

### Containerization
- Docker
- Docker Compose

## Development

### Running Individual Services

**Vote (Python)**:
```bash
cd vote
pip install -r requirements.txt
python app.py
```

**Vote (.NET)**:
```bash
cd vote/dotnet/Vote
dotnet run
```

**Worker (Java)**:
```bash
cd worker
mvn clean package
java -jar target/worker.jar
```

**Result (Node.js)**:
```bash
cd result
npm install
npm start
```

**Result (.NET)**:
```bash
cd result/dotnet/Result
dotnet run
```

## Configuration

Service configurations can be found in respective `appsettings.json`, `.env`, or configuration files:
- `vote/dotnet/Vote/appsettings.json`
- `worker/dotnet/Worker/appsettings.json`
- `result/dotnet/Result/appsettings.json`

Adjust database connections, message queue settings, and port numbers as needed.

## License

This is an example application for educational purposes.
