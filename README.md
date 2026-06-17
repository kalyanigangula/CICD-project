# CI/CD Pipeline with Jenkins and Docker

## Project Overview

This project demonstrates a complete CI/CD pipeline using Jenkins, Maven, Docker, and GitHub.

## Technologies Used

* Java 21
* Maven
* Docker
* Jenkins
* Git
* GitHub

## Project Workflow

1. Developer pushes code to GitHub.
2. Jenkins triggers the pipeline.
3. Maven builds the application.
4. Docker creates the image.
5. Container is deployed automatically.

## Commands

Build Project:
mvn clean package

Build Docker Image:
docker build -t devops-cicd-app .

Run Container:
docker run --name devops-container devops-cicd-app

## Output

DevOps CI/CD Project Running Successfully!
