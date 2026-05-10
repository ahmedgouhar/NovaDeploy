# NovaDeploy 🚀

A full-stack containerized web application built with React, Node.js, PostgreSQL, and Docker Compose.

---

# 📦 Tech Stack

## Frontend

* React
* Nginx

## Backend

* Node.js
* Express

## Database

* PostgreSQL

## DevOps / Infrastructure

* Docker
* Docker Compose
* GitHub Actions (CI/CD)

---

# 🏗️ Architecture

```text
                User
                  |
                  v
        localhost:3000
                  |
          React Frontend
             (Nginx)
                  |
                  v
        localhost:5001
                  |
           Node.js API
                  |
                  v
           PostgreSQL DB
```

---

# 📁 Project Structure

```text
NovaDeploy/
│
├── .github/
│   └── workflows/
│       └── docker-ci.yml
│
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── public/
│   └── src/
│
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── index.js
│
├── docker-compose.yml
├── .env
└── README.md
```

---

# ⚙️ Environment Variables

Create a `.env` file in the project root.

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=mydb

DB_HOST=db
DB_PORT=5432
```

---

# 🐳 Docker Setup

## Build and Run

```bash
docker compose up --build
```

---

# 🌐 Application URLs

## Frontend

```text
http://localhost:3000
```

## Backend

```text
http://localhost:5001
```

---

# 🧹 Stop Containers

```bash
docker compose down
```

---

# 🗑️ Remove Containers + Volumes

```bash
docker compose down -v
```

---

# 🔄 CI/CD Pipeline

This project uses GitHub Actions for Continuous Integration.

## Pipeline Features

* Build frontend Docker image
* Build backend Docker image
* Run Docker Compose services
* Verify running containers

Workflow file:

```text
.github/workflows/docker-ci.yml
```

---

# 🧠 Key Concepts Learned

* Docker Images
* Docker Containers
* Docker Compose
* Multi-stage Docker Builds
* React + Nginx Deployment
* Node.js API Containerization
* PostgreSQL Container
* Environment Variables
* CI/CD with GitHub Actions

---

# 🚀 Future Improvements

* Connect React frontend with backend API
* Add authentication system
* Add CRUD operations
* Configure Nginx Reverse Proxy
* Deploy on AWS EC2 or ECS
* Add Kubernetes support

---

# 👨‍💻 Author

Ahmed Wael

---

# 📜 License

This project is open-source and available for learning purposes.
