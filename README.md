# TechNova 2026 – National Technical Symposium Website

## 📌 Project Overview

TechNova 2026 is a responsive, multi-page website developed for a college-level National Technical Symposium. It provides information about technical events, speakers, schedules, registration, gallery, and contact details.

The project is built using HTML5, CSS3, and Vanilla JavaScript. It is also containerized using Docker and configured for deployment on Kubernetes with Jenkins CI/CD integration.

## 🛠️ Technologies Used

- **Frontend:** HTML5, CSS3, JavaScript
- **Containerization:** Docker
- **Web Server:** Nginx
- **CI/CD:** Jenkins
- **Orchestration:** Kubernetes
- **Version Control:** Git and GitHub

## 📂 Project Structure

```text
TechNova2026/
│
├── index.html
├── about.html
├── events.html
├── speakers.html
├── schedule.html
├── gallery.html
├── register.html
├── contact.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── images/
│
├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   └── kustomization.yaml
│
├── Dockerfile
├── nginx.conf
├── docker-compose.yml
├── Jenkinsfile
└── .dockerignore
```

## 🌟 Website Features

- Responsive and user-friendly interface.
- Home page with symposium information.
- About page describing the symposium.
- Events page displaying technical events.
- Speakers section.
- Schedule with a three-day event timeline.
- Gallery with photo grid and lightbox.
- Registration form with client-side validation.
- Contact form with validation.
- Consistent navigation across all pages.

## 🐳 Docker Implementation

The website is containerized using Docker and served through Nginx.

**Build Docker Image:**

```bash
docker build -t technova2026:1.0.0 .
```

**Run Docker Container:**

```bash
docker run -d -p 8080:8080 --name technova2026 technova2026:1.0.0
```

Access the website at:

```text
http://localhost:8080
```

**Using Docker Compose:**

```bash
docker compose up --build -d
```

## ⚙️ Jenkins CI/CD Pipeline

Jenkins is used to automate the build and deployment process.

The pipeline includes:

1. Source code checkout from GitHub.
2. Code sanity checks.
3. Docker image building.
4. Docker image pushing (optional).
5. Kubernetes deployment.
6. Smoke testing to verify application availability.

## ☸️ Kubernetes Deployment

Kubernetes is used to manage and deploy the application.

The project includes the following configurations:

- **Namespace:** Organizes project resources.
- **Deployment:** Manages application pods and replicas.
- **Service:** Provides stable access to the application.
- **Ingress:** Manages external access.
- **HPA:** Supports automatic scaling based on CPU utilization.
- **Kustomization:** Manages Kubernetes manifests.

**Deploy using:**

```bash
kubectl apply -k k8s/
```

**Check Pods and Services:**

```bash
kubectl get pods -n technova
kubectl get services -n technova
```

## 📊 Monitoring

Nagios is used for monitoring the website's availability and HTTP service status.

It helps identify service failures and monitor the application's health.

## 🚀 How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/lavanyaravi527/24BDS0323-DevOps-Project.git
```

2. Navigate to the project directory:

```bash
cd TechNova2026
```

3. Build the Docker image:

```bash
docker build -t technova2026 .
```

4. Run the container:

```bash
docker run -d -p 8080:8080 technova2026
```

5. Open the browser and visit:

```text
http://localhost:8080
```

## 🎯 Project Objective

The main objective of this project is to develop a responsive technical symposium website and demonstrate DevOps practices such as version control, containerization, continuous integration, continuous deployment, orchestration, and monitoring.

## 👩‍💻 Developed By

**Lavanya Ravi**

College DevOps Project – 2026

## 📜 License

This project is developed for educational and academic purposes.
