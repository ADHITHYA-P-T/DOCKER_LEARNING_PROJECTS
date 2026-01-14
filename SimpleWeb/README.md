# 🚀 SimpleWeb – Node.js Web Application Dockerization

> **Project Summary:**  
> This project demonstrates the development of a lightweight Node.js web application, containerized using Docker, and deployed for local testing. It emphasizes best practices in dependency management, Docker optimization, port mapping, and troubleshooting.

---

## 📖 Table of Contents

1. [Project Overview](#project-overview)  
2. [Project Objectives](#project-objectives)  
3. [Technologies Used](#technologies-used)  
4. [Project Steps](#project-steps)  
5. [How Node.js Works](#how-nodejs-works)  
6. [Project Setup](#project-setup)  
7. [Dockerization Process](#dockerization-process)  
8. [Running the Application](#running-the-application)  
9. [Docker Best Practices Implemented](#docker-best-practices-implemented)  
10. [Future Enhancements](#future-enhancements)  
11. [Learning Outcomes](#learning-outcomes)  
12. [Author](#author)  

---

## 📝 Project Overview

The goal of this project is to **create a lightweight web application using Node.js** and **deploy it in a Docker container**, ensuring consistent execution across environments. This project demonstrates containerization concepts, workflow optimization, and real-world problem-solving during Docker builds.

**Project Overview Diagram:**  
![Project Overview](diagrams/project-overview.png)

---

## 🎯 Project Objectives

- Build a simple Node.js web application using **Express.js**  
- Containerize the application using **Docker** for consistent deployment  
- Implement **port mapping** for browser access  
- Optimize Docker builds using **layer caching** and structured file layout  
- Document workflow and containerization steps  

**Project Steps Diagram:**  
![Project Steps](diagrams/project-steps.png)

---

## 🛠️ Technologies Used

- **Node.js:** Runtime environment for server-side JavaScript  
- **Express.js:** Lightweight framework for HTTP servers  
- **Docker:** Containerization platform for isolated environments  
- **VSCode:** Code editor for development  
- **PowerShell / Terminal:** Command-line interface for operations  

---

## ⚙️ How Node.js Works

The following diagram illustrates how a Node.js application works, from installing dependencies to handling browser requests:

![Node.js Application Workflow](diagrams/node-app-workflow.png)

**Workflow Explanation:**

1. **Node.js Application:** Application code (`index.js`) written in Node.js + Express.js  
2. **Install Dependencies:** Run `npm install` to install required packages  
3. **Start Server:** Run `npm start` to execute `index.js`  
4. **Server Listens:** Server listens on the configured port (default 8080)  
5. **Browser Request:** Browser sends request → Server responds with defined output (e.g., `"Hi there"`)  

---

## 🏗️ Project Setup

### Step 1: Create Project Folder

```bash
mkdir simpleweb
cd simpleweb
code .
```

### Step 2: Initialize Node.js Application

**package.json**

```json
{
  "dependencies": {
    "express": "*"
  },
  "scripts": {
    "start": "node index.js"
  }
}
```

**index.js**

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hi there');
});

app.listen(8080, () => {
  console.log('Listening on port 8080');
});
```

**Explanation:**  
- `/` endpoint responds with `"Hi there"`  
- Server listens on port **8080**  
- `npm start` executes `index.js`

---

## 🐳 Dockerization Process

### Step 1: Select Base Image

Initial attempts using `alpine` failed (npm missing).  
✅ **Solution:** Use Node.js lightweight image:

```dockerfile
FROM node:alpine
```

* Node.js and npm pre-installed  
* Small footprint, ideal for production

---

### Step 2: Organize Project Files

```dockerfile
WORKDIR /usr/app
COPY ./package.json ./ 
RUN npm install
COPY ./ ./ 
CMD ["npm", "start"]
```

**Explanation:**  

- `WORKDIR /usr/app` → Container working directory  
- `COPY ./package.json ./` → Install dependencies first for caching  
- `RUN npm install` → Installs dependencies  
- `COPY ./ ./` → Copies remaining project files  
- `CMD ["npm", "start"]` → Starts the server  

**Benefits:**  
- Clean container file structure  
- Optimized Docker build with caching  
- Faster rebuilds when code changes  

---

### Step 3: Build Docker Image

```bash
docker build -t stephengrinder/simpleweb .
```

* Builds the image locally and tags it  
* Uses container layers for performance  

---

### Step 4: Run Docker Container

```bash
docker run -p 8080:8080 stephengrinder/simpleweb
```

* Maps **host port 8080 → container port 8080**  
* Access via `http://localhost:8080`

**Alternate Port Example:**

```bash
docker run -p 5000:8080 stephengrinder/simpleweb
```

* Container port 8080 → host port 5000  
* Access via `http://localhost:5000`

---

## ▶️ Running the Application

1. Build image:

```bash
docker build -t stephengrinder/simpleweb .
```

2. Run container:

```bash
docker run -p 8080:8080 stephengrinder/simpleweb
```

* Terminal shows: `Listening on port 8080`  
* Browser displays: `"Hi there"`

---

## ✅ Docker Best Practices Implemented

- Lightweight Node.js image (`node:alpine`)  
- Defined `WORKDIR` for clean container structure  
- Separate `COPY package.json` for layer caching  
- Optimized rebuilds to avoid reinstalling dependencies  
- Explicit port mapping for host-container communication  

---

## 🌟 Future Enhancements

- Add `.dockerignore` to reduce build context  
- Configure environment variables for flexibility  
- Use **Docker Compose** for multi-container setups  
- Implement container health checks  
- Deploy to cloud platforms (AWS, GCP, Docker Hub)  

---

## 📚 Learning Outcomes

- Node.js application development with Express routing  
- Docker containerization, image building, and optimization  
- Dependency management using npm  
- Troubleshooting containerized environments  
- Mapping containerized apps to host ports  

---

## 👤 Author

**Adhithya PT** – Node.js & Docker Enthusiast  


