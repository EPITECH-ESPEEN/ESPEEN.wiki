# Espeen Project

## Overview

**Espeen** is a versatile project designed around the concept of **action and reaction** areas. Users can define specific actions, which then trigger a corresponding set of reactions. This allows for flexible automation and interaction across a variety of use cases, whether it’s in workflow automation, real-time notifications, or other dynamic processes.

The goal of Espeen is to provide a system that simplifies task automation, enabling users to connect actions and their results in an intuitive way.

### Key Features
- **Action-Driven**: Users define actions which trigger automatic reactions.
- **Modular and Extensible**: The system is designed to be extended with new types of actions and reactions.
- **User-Friendly Interface**: Clear and intuitive user interface for setting up and managing areas.

## Project Links
Here are the links to the specific documentation for each part of the project:
- [Espeen Front-End Web](https://github.com/EPITECH-ESPEEN/ESPEEN-Frontend/wiki)
- [Espeen Front-End Mobile](https://github.com/EPITECH-ESPEEN/ESPEEN-Frontend-mobile/wiki)
- [Espeen Back-End](https://github.com/EPITECH-ESPEEN/ESPEEN-Backend/wiki)

---

## TL;DR

To quickly run the project, please run the following:

```bash
export ENV_PASSWORD=[paste the environment password here]
./configure -m dev -n
[sudo] docker compose up --no-attach db
```

## Containerized Development

### Overview

For this project, we use Docker and Docker Compose to create a development environment.
This helps keep everything consistent, so we don’t have to worry about "it works on my machine" scenarios.
Using containers makes it easier to share the project with others and ensures the code runs the same everywhere.

### Development / Production

We decided to have two docker-compose.yaml files to separate development and production environments.
The key difference between them is that in development mode, code directories are mounted as volumes inside the containers.
This helps, with the use of tools like watchdogs, to automatically reload the code on changes.
In production mode, the code is copied inside the containers to avoid altering the original code.

### Docker Environments

Each development and production docker-compose file includes five containers:

- `db`: MongoDB database using a volume to the host "./data/db/" directory, to save the database even if the container closes.
- `server`: This is the backend of the ESPEEN project. It listens on port 8080 on the host machine.
- `client_mobile`: APK mobile app of ESPEEN; this container runs on port 8082 of the host machine.
- `client_web`: This container holds the web part of the project, which listens on port 8081 of the host machine.
- `admin_panel`: This Mongo Express web panel runs on port 8083 and serves as an administration panel for the database.

Each of the `server`, `client_mobile`, and `client_web` containers runs with its own NodeJS 22.9.0-based Dockerfile.

## Scripted Configuration

To correctly set up the project, we used a couple of custom bash scripts:

- `configure`: This is the main script used to set up the project as expected. It will correctly configure docker-compose, load the environment from the encrypted file, and clear any previously running instances of the project. Use ./configure -h to see more.
- `clear`: This script clears previous containers, images, networks, and volumes.

Usage:

```bash
export ENV_PASSWORD=[paste the environment password here]
./configure [-m dev|prod] [-n]
[sudo] docker compose up
```

## Secure Environment

Since this project involves handling some sensitive information (like API keys), we wanted to ensure that environment variables are stored securely.
To do this, we encrypted the environment using OpenSSL's aes-256-cbc.

This is integrated within the configure script.

To edit the environment, please run:

```bash
export ENV_PASSWORD=[paste the environment password here]
cd ./env/ && ./edit_env
```

## Security Tools

As part of the effort to develop in a secure environment, we used a tool called GitLeaks.

This tool analyzes commits and flags any forgotten API keys, hardcoded passwords, etc.

This tool has been integrated into our CI/CD pipeline.

## Continuous Integration / Continuous Deployment

For this project, we used a simple CI/CD pipeline with GitHub Actions.

The goal was to make sure everything worked before mirroring the project to the school repository.

In addition to GitLeaks, which we mentioned earlier, we used manual tests, running Python to execute functional tests.

If anything does not work as planned, the mirroring is canceled.

Once all tests are run, whether it worked or not, a Discord message is sent to inform us about what happened.

## Unit Testing

### Overview

Testing is another important part of the CI/CD pipeline. To test the code, we used Python with the following libraries:

- `Requests`: This library handles HTTP requests and sessions.
- `BeautifulSoup4`: This library provides an HTML parser, which lets you retrieve specific parts of your HTML documents.

### Example Unit Test (from 001-ping-test.py):

```python
from requests import get

def run():
    output = ""

    # Querying Backend
    try:
        response = get("http://localhost:8080/").status_code
        output += f"Backend page \"/\" HTTP code: {response}\n"
    except Exception as e:
        output += f"Could not query backend: {e}\n"
        return (False, output)

    # Querying Frontend
    try:
        response = get("http://localhost:8081/").status_code
        output += f"Frontend page \"/\" HTTP code: {response}\n"
    except Exception as e:
        output += f"Could not query frontend: {e}\n"
        return (False, output)

    return (True, output)
```