Laravel DevOps Assessment

This repository contains a complete DevOps implementation of a Laravel application using Docker, Kubernetes, and Helm.

The goal of this project is to demonstrate containerization, orchestration, and infrastructure-as-code practices by deploying a Laravel web application with a queue worker, MySQL database, and Redis cache.

Project Components

The application consists of:
- Laravel web application
- Laravel queue worker
- MySQL database
- Redis cache

All components are containerized and deployed using both Docker and Kubernetes with Helm.

Repository Structure

docker/                 -> Dockerfile and startup scripts
docker-compose.yml     -> Local multi-container setup
infra/laravel/         -> Helm chart for Kubernetes deployment
screenshots/           -> Execution and validation screenshots
README.md              -> Project documentation

Part 1: Docker Setup

Build the image:
docker build -t laravel-app -f docker/Dockerfile .

Run the stack:
docker compose up -d

Access the application:
http://localhost:8080

Part 2: Kubernetes & Helm Deployment

All Kubernetes configuration is located in:
infra/laravel/

Install using Helm:
cd infra/laravel
helm install laravel .

Verify deployment:
kubectl get pods
kubectl get services

Access the application:
minikube service laravel-service

Configuration

All deployment settings are configurable from:
infra/laravel/values.yaml

This includes:
- Image name and tag
- Resource limits
- Environment variables
- Database and Redis configuration
- Service type and ports

Validation

The screenshots folder contains proof of:
- Docker deployment running
- Kubernetes pods and services
- Helm release installation
- Laravel application accessible in the browser

Technologies Used

Docker
Docker Compose
Kubernetes (Minikube)
Helm
Laravel
MySQL
Redis

