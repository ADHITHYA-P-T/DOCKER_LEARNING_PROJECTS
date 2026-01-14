
# 🚀 Dockerized Visit Tracker – Node.js & Redis Multi-Container Application

> **Project Summary:**  
> Dockerized Visit Tracker is a **real-time web application** that tracks the number of visits to a page using **Node.js** and **Redis**, all running inside **Docker containers** orchestrated with **Docker Compose**.  
> It focuses on **multi-container architecture**, **state management**, **container networking**, and **real-world Docker orchestration**, making it an excellent portfolio project for DevOps, Backend, and Full-Stack roles.

---

## 📖 Table of Contents

1. [Project Overview](#project-overview)  
2. [Project Objectives](#project-objectives)  
3. [Technologies Used](#technologies-used)  
4. [Architecture & Design](#architecture--design)  
5. [Scaling Considerations](#scaling-considerations)  
6. [Application Output](#application-output)  
7. [Project Structure](#project-structure)  
8. [Application Code](#application-code)  
9. [Docker Configuration](#docker-configuration)  
10. [Docker Compose Explained](#docker-compose-explained)  
11. [Container Networking](#container-networking)  
12. [Running the Application](#running-the-application)  
13. [Key Learnings](#key-learnings)  
14. [Future Enhancements](#future-enhancements)  
15. [Author](#author)  

---

## 📝 Project Overview

**Dockerized Visit Tracker** demonstrates how to create a **real-time web application** using Node.js, with visit counts stored in **Redis** for centralized state management.  

Each browser refresh:
- Reads the visit count from Redis  
- Displays it in the browser  
- Increments and stores it back in Redis  

This mirrors **real-world backend systems**, separating **application logic** from **data storage**.

**Project Overview Diagram:**  
![Project Overview](diagrams/Project_overview1.png)

---

## 🎯 Project Objectives

- Build a Node.js web application using **Express.js**  
- Track visit counts in **Redis**  
- Run multiple services using **Docker Compose**  
- Understand **container networking and service discovery**  
- Demonstrate **scaling challenges and solutions**  
- Create recruiter-ready technical documentation  

---

## 🛠️ Technologies Used

- **Node.js** – JavaScript runtime for backend services  
- **Express.js** – Lightweight HTTP server framework  
- **Redis** – In-memory key-value data store  
- **Docker** – Containerization platform  
- **Docker Compose** – Multi-container orchestration  
- **VS Code** – Development environment  

---

## 🧱 Architecture & Design

The application consists of **two independent services**:

### 1️⃣ Node.js Application Container
- Handles HTTP requests  
- Connects to Redis to read/write visit count  
- Exposes the application to the browser  

### 2️⃣ Redis Container
- Stores visit counter in memory  
- Acts as a shared state across requests  

📌 **Why separate services?**  
This follows the **single-responsibility principle** and allows **independent scaling.

---

## 📈 Scaling Considerations

### ⚠️ Scaling Problem

If each Node.js container runs its **own Redis instance**:
- Each container maintains a separate counter  
- Visit data becomes inconsistent  

![Scaling Issue](diagrams/Scaling_issue.png)

### ✅ Scaling Solution

- Use **one shared Redis container**  
- Allow multiple Node.js containers to connect to it  

📈 Result:
- Centralized state  
- Consistent visit counts  
- Horizontal scalability  

![Scaling Solution](diagrams/Scaling_solution.png)

---

## 🖼️ Application Output

The application is accessible at:

```

[http://localhost:4001](http://localhost:4001)

````

**Expected Behavior:**

- **First visit:** Redis initializes the counter and returns `Number of visits is 0`.  
  ![First Visit Output](diagrams/First_output.png)  

- **On subsequent page refreshes:** The visit count increments by 1 each time, e.g., `Number of visits is 1`, `Number of visits is 2`, etc.  
  ![On Refresh Output](diagrams/output_on_refresh.png)  

- The counter persists even if the Node.js container is restarted, as long as the Redis container is running.  

> This output confirms that the **application state is centralized in Redis** and multiple requests are correctly tracked.

---

## 📁 Project Structure

```text
visits/
│
├── diagrams/
│   ├── project_overview.png
│   ├── Scaling_issue.png
│   ├── Scaling_solution.png
│   ├── First_output.png
│   └── output_on_refresh.png
│
├── Dockerfile
├── docker-compose.yml
├── index.js
├── package.json
└── README.md
````

---

## ⚙️ Application Code

### index.js

```js
const express = require('express');
const redis = require('redis');

const app = express();

const client = redis.createClient({
  socket: {
    host: 'redis-server',
    port: 6379
  }
});

client.connect();
client.set('visits', 0);

app.get('/', async (req, res) => {
  const visits = await client.get('visits');
  res.send('Number of visits is ' + visits);
  await client.set('visits', parseInt(visits) + 1);
});

app.listen(8081, () => {
  console.log('Listening on port 8081');
});
```

---

### package.json

```json
{
  "name": "dockerized-visit-tracker",
  "version": "1.0.0",
  "description": "Node.js app with Redis using Docker Compose",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "redis": "^4.6.13"
  }
}
```

---

## 🐳 Docker Configuration

### Dockerfile

```dockerfile
FROM node:alpine

WORKDIR /

COPY package.json .
RUN npm install

COPY . .

CMD ["npm", "start"]
```

---

### docker-compose.yml

```yaml
version: '3'
services:
  redis-server:
    image: redis

  node-app:
    build: .
    ports:
      - "4001:8081"
```

---

## 🌐 Container Networking

Docker Compose automatically:

* Creates a private bridge network
* Enables service-to-service communication using **service names**

Example:

```js
host: 'redis-server'
```

instead of `localhost`.

---

## ▶️ Running the Application

Build and start containers:

```bash
docker-compose up --build
```

Run in detached mode:

```bash
docker-compose up -d
```

Stop containers:

```bash
docker-compose down
```

Open in browser:

```
http://localhost:4001
```

---

## 📚 Key Learnings

* Multi-container application design
* Service discovery via Docker networks
* Centralized state management using Redis
* Docker Compose orchestration
* Debugging containerized Node.js applications
* Writing professional technical documentation

---

## 🚀 Future Enhancements

* Persist Redis data using volumes
* Add health checks for services
* Scale Node.js service horizontally
* Introduce environment variables for flexibility
* Add Nginx as a reverse proxy

---

## 👤 Author

**Adhithya PT**
Aspiring Software & DevOps Engineer


⭐ **This project demonstrates real-world Docker concepts and is suitable for portfolios, interviews, and DevOps learning.**

```
