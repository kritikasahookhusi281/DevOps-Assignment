# DevOps Demo App

## Project Overview
This project is a simple Python Flask application.
It demonstrates Git, GitHub, Docker and basic container management.

## Technologies Used
- Python
- Flask
- Git and GitHub
- Docker

## Project Structure
- app.py - Main Flask application
- requirements.txt - Python dependencies
- Dockerfile - Instructions to build the Docker image
- templates/index.html - Homepage
- .gitignore - Files ignored by Git

## Run Locally

Install dependencies:

    python -m pip install -r requirements.txt

Start the application:

    python app.py

Open in your browser:

    http://localhost:5000

Health check:

    http://localhost:5000/health

## Git Commands

    git init
    git add .
    git commit -m "Initial commit"
    git branch -M main
    git remote add origin <repository-url>
    git push -u origin main

## Docker Commands

Build the image:

    docker build -t devops-demo-app .

Run the container:

    docker run -d -p 5000:5000 --name devops-demo-container devops-demo-app

List running containers:

    docker ps

View all containers:

    docker ps -a

View logs:

    docker logs devops-demo-container

Stop the container:

    docker stop devops-demo-container

Restart the container:

    docker start devops-demo-container

Remove the container:

    docker rm devops-demo-container

## Testing
The homepage is available at http://localhost:5000.

The health endpoint is available at http://localhost:5000/health.