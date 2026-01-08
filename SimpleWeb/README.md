# SimpleWeb – Node.js Web Application Dockerization

> **Project Summary:**  
> A hands-on project demonstrating the development of a Node.js web application, its containerization using Docker, and deployment for local testing. This project emphasizes best practices in dependency management, Docker optimization, port mapping, and troubleshooting.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Objectives](#project-objectives)
3. [Technologies Used](#technologies-used)
4. [Project Setup](#project-setup)
5. [Dockerization Process](#dockerization-process)
6. [Running the Application](#running-the-application)
7. [Key Challenges & Solutions](#key-challenges--solutions)
8. [Docker Best Practices Implemented](#docker-best-practices-implemented)
9. [Author](#author)

---

## Project Overview

The purpose of this project is to **create a lightweight web application using Node.js** and **deploy it in a Docker container**. This setup allows the application to be run consistently across any environment, while showcasing the practical application of containerization concepts.

**Diagram: Project Overview**  

![Project Overview](./diagrams/project-overview.png)

---

## Project Objectives

- Develop a simple Node.js web application using Express.js
- Containerize the application using Docker for consistent environment deployment
- Implement port mapping to make the application accessible via a web browser
- Optimize Docker builds using layer caching and organized file structure
- Document common issues, errors, and their solutions for reproducibility

**Diagram: Project Steps**  

![Project Steps](./diagrams/project-steps.png)

---

## Technologies Used

- **Node.js:** Runtime environment for executing JavaScript server-side
- **Express.js:** Lightweight web framework for building HTTP servers
- **Docker:** Containerization platform for isolated and reproducible environments
- **VSCode:** Integrated development environment for writing code
- **PowerShell / Terminal:** Command-line interface for project operations

---

## Project Setup

### Step 1: Create Project Folder

```bash
mkdir simpleweb
cd simpleweb
code .

Step 2: Initialize Node.js Application

package.json

{
  "dependencies": {
    "express": "*"
  },
  "scripts": {
    "start": "node index.js"
  }
}


index.js

const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hi there');
});

app.listen(8080, () => {
  console.log('Listening on port 8080');
});


The / endpoint responds with "Hi there"

Server listens on port 8080

npm start executes index.js to start the server

Dockerization Process
Step 1: Select a Base Image

Initial attempt using alpine failed because npm was missing.

✅ Solution: Use a Node.js-specific lightweight image:

FROM node:alpine


Node.js and npm are pre-installed

Small footprint (ideal for production deployment)

Step 2: Organize Project Files
WORKDIR /usr/app
COPY ./package.json ./ 
RUN npm install
COPY ./ ./ 
CMD ["npm", "start"]


Diagram: Initial Dockerfile Commands

Explanation of Each Command:

WORKDIR /usr/app: Establishes a working directory inside the container

COPY ./package.json ./: Copies only dependency definition first for caching

RUN npm install: Installs all dependencies inside container

COPY ./ ./: Copies remaining project files without reinstalling dependencies

CMD ["npm", "start"]: Default command to start the server

Benefits:

Clean file structure inside container

Optimized Docker build using caching

Faster rebuilds when only application code changes

Step 3: Build Docker Image
docker build -t stephengrinder/simpleweb .


Builds the image locally

Tags image as stephengrinder/simpleweb

Creates container layers for caching and performance

Step 4: Run Docker Container
docker run -p 8080:8080 stephengrinder/simpleweb


Maps host port 8080 to container port 8080

Access the app via http://localhost:8080

Alternate Host Port Example:

docker run -p 5000:8080 stephengrinder/simpleweb


Maps container port 8080 to host port 5000

Access via http://localhost:5000

Running the Application

Build image:

docker build -t stephengrinder/simpleweb .


Run container:

docker run -p 8080:8080 stephengrinder/simpleweb


Terminal output confirms: Listening on port 8080

Browser displays the response: Hi there

Key Challenges & Solutions
Error	Cause	Solution
npm: not found	Base image lacked Node.js/npm	Use FROM node:alpine
no such file or directory: package.json	package.json not copied into container	COPY package.json separately
npm error Tracker "idealTree" already exists	npm install executed in wrong directory	Set WORKDIR /usr/app
Docker Best Practices Implemented

Use of lightweight Node.js image (node:alpine)

Defined WORKDIR to maintain container structure

Separate COPY for package.json to enable layer caching

Optimized rebuilds to avoid reinstalling dependencies unnecessarily

Explicit port mapping for container-host communication

Future Enhancements

Introduce .dockerignore to reduce build context

Configure environment variables for flexibility

Use Docker Compose for multi-container setups

Implement container health checks for robustness

Deploy the application to cloud platforms (AWS/GCP/Docker Hub)

Learning Outcomes

By completing this project, I gained expertise in:

Node.js application development and routing with Express

Docker containerization, image builds, and optimization

Efficient dependency management using npm

Debugging and troubleshooting containerized environments

Mapping containerized applications to host ports for accessibility

Author

Adhithya PT – Node.js & Docker Enthusiast


