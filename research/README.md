
# KuzaDev Day 7 – Docker Hub and Image Deployment

## Project Overview
This project demonstrates how to publish Docker images to Docker Hub and deploy an application using a cloud-hosted image.

The practical uses the Flask and MySQL application developed in Day 5.

## Technologies Used
- Docker
- Docker Hub
- Docker Compose
- Python Flask
- MySQL
- Ubuntu on WSL 2

## Learning Objectives
- Understand Docker Hub and container registries.
- Authenticate with Docker Hub.
- Build and publish custom Docker images.
- Pull images from Docker Hub.
- Understand image tags and versioning.
- Deploy a published image using Docker Compose.

## Published Docker Image

**Docker Hub repository:**  
https://hub.docker.com/r/eronoh/my-python-app

Image tags:
- `eronoh/my-python-app:latest`
- `eronoh/my-python-app:v1.0`

## Deployment

The Flask application was deployed using Docker Compose with the published Docker Hub image and a MySQL database service.

Application URL: `http://localhost:5000`

## Repository Structure

```text
KuzaDev-Day-7-Docker-Hub/
├── README.md
├── .gitignore
├── research/
│   └── Day7-Research.html
└── screenshots/
```

## Screenshots

Practical screenshots are available in the `screenshots` folder.

## Author
Edith Ronoh
