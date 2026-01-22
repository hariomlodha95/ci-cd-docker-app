# 🚀 CI/CD Pipeline with GitHub Actions & Docker (No Cloud)

## 📌 Project Overview

This project demonstrates a **complete CI/CD pipeline** using **GitHub Actions and Docker** without using any cloud provider. The pipeline automatically tests the application, builds a Docker image, pushes it to Docker Hub, and deploys it locally.

This project is ideal for **DevOps beginners** and for showcasing **CI/CD skills in interviews and resumes**.

---

## 🎯 Objectives

* Automate testing using GitHub Actions
* Build Docker image automatically
* Push Docker image to Docker Hub
* Deploy and run the application locally
* Implement CI/CD without any cloud service

---

## 🛠 Tools & Technologies

* **GitHub** – Source code management
* **GitHub Actions** – CI/CD automation
* **Docker & Docker Compose** – Containerization
* **Docker Hub** – Image repository
* **Python (Flask)** – Sample application
* **Minikube / Local Docker** – Local deployment

---

## 📂 Project Structure

```
ci-cd-docker-app/
│
├── app.py
├── requirements.txt
├── test_app.py
├── Dockerfile
├── docker-compose.yml
├── .github/
│   └── workflows/
│       └── ci-cd.yml
└── README.md
```

---

## ⚙️ CI/CD Pipeline Workflow

The CI/CD pipeline is triggered on every push to the `main` branch.

### Pipeline Steps:

1. Checkout source code
2. Set up Python environment
3. Install dependencies
4. Run automated tests
5. Build Docker image
6. Authenticate with Docker Hub
7. Push Docker image to Docker Hub

---

## 🐳 Docker Image

* **Docker Hub Repository:**
  `https://hub.docker.com/r/hariomlodha95/ci-cd-docker-app`

* **Image Tag:** `latest`

---

## ▶️ Run Application Locally

### Using Docker

```bash
docker pull hariomlodha95/ci-cd-docker-app:latest
docker run -p 5000:5000 hariomlodha95/ci-cd-docker-app
```

Open browser:

```
http://localhost:5000
```

---

### Using Docker Compose

```bash
docker-compose up --build
```

---

### Using Minikube (Optional)

```bash
minikube start
kubectl create deployment flask-app --image=hariomlodha95/ci-cd-docker-app
kubectl expose deployment flask-app --type=NodePort --port=5000
minikube service flask-app
```

---

## 📸 CI/CD Evidence

* GitHub Actions successful workflow run
* Docker Hub image pushed successfully
* Application running locally in browser

(Screenshots available for verification)

---

## 🧪 Automated Testing

Basic unit tests are implemented using **pytest** to verify application availability and HTTP response status.

---

## 🔐 Security & Secrets

Sensitive credentials are stored securely using **GitHub Actions Secrets**:

* `DOCKER_USERNAME`
* `DOCKER_PASSWORD`

---

## 📄 Resume Description

```
• Built an end-to-end CI/CD pipeline using GitHub Actions and Docker
• Automated testing, Docker image build, and push to Docker Hub
• Deployed containerized application locally using Docker and Minikube
```

---

## 👤 Author

**Hari Om Lodha**
📍 Guna, Madhya Pradesh, India

---

## ⭐ Conclusion

This project demonstrates a practical and industry-relevant implementation of CI/CD using modern DevOps tools without relying on cloud infrastructure. It highlights automation, containerization, and best practices in CI/CD.

---

✅ *Feel free to fork, clone, and use this project for learning or portfolio purposes.*
