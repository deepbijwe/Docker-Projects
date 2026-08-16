# 🐳 3-Tier Application Deployment on Docker

> **Stack:** React + Vite (Frontend) · Spring Boot Java 17 (Backend) · MariaDB (Database)
> **Platform:** AWS EC2 t3.micro · Ubuntu 24.04 LTS · N. Virginia (us-east-1)

---

## 🏗️ Architecture

![Docker 3-Tier Application Architecture on AWS EC2](screenshots/architecture.png)

> **Flow:** Browser → HTTP :80 → `frontend-cont` (React + Apache2) → HTTP :8080 → `backend-cont` (Spring Boot JAR) → JDBC :3306 → `database` (MariaDB · `student_db`)
>
> All 3 containers run on the **Docker Bridge Network (172.17.0.0/16)** inside a single EC2 instance. Container IPs: `frontend-cont` → `172.17.0.3` · `backend-cont` → `172.17.0.4` · `database` → `172.17.0.2`

---

## 📋 Table of Contents

- [Step 1 — Launch EC2 Instance](#step-1--launch-ec2-instance)
- [Step 2 — Install Docker & Setup MariaDB](#step-2--install-docker--setup-mariadb)
- [Step 3 — Clone Repo & Configure Backend](#step-3--clone-repo--configure-backend)
- [Step 4 — Build Backend Docker Image](#step-4--build-backend-docker-image)
- [Step 5 — Verify Images & Run Backend Container](#step-5--verify-images--run-backend-container)
- [Step 6 — Configure Frontend](#step-6--configure-frontend)
- [Step 7 — Build & Run Frontend Container](#step-7--build--run-frontend-container)
- [Result — App Live in Browser](#-result--app-live-in-browser)
- [Errors Debugged](#-errors-debugged)

---

## Step 1 — Launch EC2 Instance

Configure and launch an EC2 instance with the following settings:

| Setting | Value |
|---------|-------|
| Name | `3-Tier-docker` |
| AMI | Ubuntu 24.04 LTS |
| Instance Type | t3.micro |
| Key Pair | n.virginia.pem |
| Region | us-east-1 (N. Virginia) |
| Public IP | 54.198.31.71 |

**Security Group Inbound Rules:**

| Port | Protocol | Purpose |
|------|----------|---------|
| 22 | TCP | SSH |
| 80 | TCP | HTTP — Frontend |
| 8080 | TCP | Spring Boot Backend |
| 3306 | TCP | MariaDB |

![EC2 Instance Running](screenshots/step1-ec2-instance.png)
> EC2 instance `docker-3-tier` in **Running** state — Instance ID: `i-06fd44fca32d2caca`, Public IP: `54.198.31.71`, Type: `t3.micro`

---

## Step 2 — Install Docker & Setup MariaDB

### SSH into the instance
```bash
ssh -i n.virginia.pem ubuntu@54.198.31.71
```

### Install Docker
```bash
apt update && apt install docker.io -y
docker --version
# Docker version 29.1.3-0ubuntu4.1
```

![Docker Installation Complete](screenshots/step2-docker-install.png)
> Docker `29.1.3` installed successfully — systemd symlinks created for `docker.service` and `docker.socket`

---

### Run the MariaDB Container
```bash
docker run -d -it --name database -p 3306:3306 mariadb
```

### Verify the container is running
```bash
docker ps -a
```

### Access the MariaDB shell inside the container
```bash
docker exec -it database mariadb -pdeep123
```

### Create the application database
```sql
create database student_db;
show databases;
```

![MariaDB Setup & Database Created](screenshots/step2-mariadb-setup.png)
> MariaDB container running (Up 19 seconds, port 3306 mapped). `student_db` created and confirmed with `show databases` — 5 databases listed including `student_db`

---

## Step 3 — Clone Repo & Configure Backend

### Clone the EASY_CRUD repository
```bash
git clone https://github.com/abhilashmwaghmare/EASY_CRUD.git
cd EASY_CRUD/backend
ls
```

### Get the MariaDB container's internal IP
```bash
docker inspect <container-id> | grep "IP"
# IPAddress: 172.17.0.2
```

![Git Clone & Docker Inspect](screenshots/step3-git-clone-inspect.png)
> EASY_CRUD cloned (272 objects, 1.04 MiB). `docker inspect` reveals the MariaDB container's bridge IP: `172.17.0.2`

---

### Configure `application.properties`
```bash
vim application.properties
```

```properties
server.port=8080
spring.datasource.url=jdbc:mariadb://172.17.0.2:3306/student_db
spring.datasource.username=root
spring.datasource.password=deep123
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

```
Esc → :wq → Enter
```

![application.properties configured](screenshots/step3-application-properties.png)
> `application.properties` configured with JDBC URL pointing to the MariaDB container at `172.17.0.2:3306/student_db`

---

## Step 4 — Build Backend Docker Image

### Review the Backend Dockerfile
```bash
vim Dockerfile
```

```dockerfile
FROM maven:3.8.3-openjdk-17

COPY . /opt/
WORKDIR /opt

RUN rm -rf src/main/resources/application.properties
RUN cp -f application.properties src/main/resources/application.properties

RUN mvn clean package -DskipTests

WORKDIR /opt/target/
EXPOSE 8080

CMD ["java", "-jar", "student-registration-backend-0.0.1-SNAPSHOT.jar"]
```

![Backend Dockerfile](screenshots/step4-backend-dockerfile.png)
> Backend Dockerfile — uses `maven:3.8.3-openjdk-17`, injects custom `application.properties`, builds the Spring Boot JAR with `mvn clean package -DskipTests`, exposes port 8080

---

### Build the backend image
```bash
docker build -t backend:latest .
```

![Backend Image Build](screenshots/step4-backend-build.png)
> Docker pulling `maven:3.8.3-openjdk-17` base image, executing 9 build steps — COPY → WORKDIR → replace config → `mvn clean package`

---

## Step 5 — Verify Images & Run Backend Container

### Check images
```bash
docker images
```

Expected output:
```
IMAGE                    SIZE
backend:latest           1.52 GB
mariadb:latest           467 MB
maven:3.8.3-openjdk-17  1.24 GB
```

### Run the backend container
```bash
docker run -d -it --name backend-cont -p 8080:8080 backend:latest
```

### Verify both containers are running
```bash
docker ps -a
```

![Docker Images & Backend Running](screenshots/step5-docker-images-backend-run.png)
> `docker images` shows `backend:latest` (1.52 GB). `docker ps -a` confirms both `backend-cont` (Up 3 seconds, :8080) and `database` (Up 48 min, :3306) are running. Frontend directory navigation begins.

---

## Step 6 — Configure Frontend

### Navigate to frontend directory
```bash
cd EASY_CRUD/frontend
ls -a
# Shows: .env  Dockerfile  src  public  package.json  ...
```

### Update the `.env` file with EC2 public IP
```bash
vim .env
```

```env
VITE_API_URL = "http://54.198.31.71:8080/api"
```

```
Esc → :wq → Enter
```

![.env file configured](screenshots/step7-env-file.png)
> `.env` file with `VITE_API_URL` pointing to the EC2 public IP and backend port 8080 — tells the React app where to reach the Spring Boot API

---

### Review the Frontend Dockerfile
```bash
vim Dockerfile
```

```dockerfile
FROM node:24-alpine

COPY . /opt/
WORKDIR /opt

RUN npm install && npm run build

RUN apk update && apk add apache2

RUN rm -f /var/www/localhost/htdocs/*
RUN cp -rf dist/* /var/www/localhost/htdocs/

EXPOSE 80
CMD ["httpd", "-D", "FOREGROUND"]
```

![Frontend Dockerfile](screenshots/step7-frontend-dockerfile.png)
> Frontend Dockerfile — `node:24-alpine` base, runs `npm install && npm run build` (Vite), installs Apache2, copies `dist/` to Apache web root, serves on port 80

---

## Step 7 — Build & Run Frontend Container

### Build the frontend image
```bash
docker build -t frontend:latest .
```

![Frontend Build — Pulling Base Image](screenshots/step8-frontend-build-start.png)
> Docker pulling `node:24-alpine`, executing build steps: COPY → WORKDIR → `npm install && npm run build` → `apk add apache2`

![Frontend Build — Complete](screenshots/step8-frontend-build-complete.png)
> Vite build completes — `dist/assets/bgimg.png` (783 KB), `index.css` (2.6 KB), `index.js` (199 KB). Apache2 installed (6 packages). Final output: `Successfully tagged frontend:latest` ✅

---

### Verify the frontend image
```bash
docker images
```

### Run the frontend container
```bash
docker run -dit --name frontend-cont -p 80:80 frontend:latest
```

### Final check — all 3 containers running
```bash
docker ps -a
```

```
CONTAINER       IMAGE             STATUS    PORT
frontend-cont   frontend:latest   Up        0.0.0.0:80->80/tcp      ✅
backend-cont    backend:latest    Up        0.0.0.0:8080->8080/tcp  ✅
database        mariadb           Up        0.0.0.0:3306->3306/tcp  ✅
```

---

## 🎉 Result — App Live in Browser

Open browser and visit:
```
http://54.198.31.71
```

![CLOUDBLITZ Student Registration App Live](screenshots/step8-app-live.png)
> **CLOUDBLITZ Student Registration** portal live at `http://54.198.31.71` — student **Deep Bijwe** (CDEC · BE · ENTC · 73%) successfully registered and saved to MariaDB. Full 3-tier data flow confirmed ✅

---

## ⚠️ Errors Debugged

| # | Error | Cause | Fix |
|---|-------|-------|-----|
| 1 | `Access denied for user 'root'@'localhost' (using password: NO)` | Ran `docker exec -it database mariadb` without password flag | Use `mariadb -pdeep123` — no space between `-p` and password |
| 2 | `unknown shorthand flag: 'a' in -a` | Typo — typed `docker pa -a` | Correct command: `docker ps -a` |
| 3 | `unknown shorthand flag: 't' in -t` | Typo — typed `docker built -t` | Correct command: `docker build -t` |
| 4 | `ERROR 1064: SQL syntax error near 'datbases'` | Mistyped `show datbases` | Correct: `show databases;` |

---

## 📊 Container & Image Summary

| Tier | Container | Image | Port | Technology |
|------|-----------|-------|------|------------|
| 1 — Frontend | `frontend-cont` | `frontend:latest` | 80 | React + Vite + Apache2 |
| 2 — Backend | `backend-cont` | `backend:latest` | 8080 | Spring Boot · Java 17 |
| 3 — Database | `database` | `mariadb:latest` | 3306 | MariaDB 12.2.2 |

---

## 🔍 Useful Docker Commands

```bash
docker ps -a                          # List all containers
docker images                         # List all images
docker logs <container>               # View container logs
docker exec -it <container> bash      # Shell into container
docker inspect <id> | grep "IP"       # Get container internal IP
docker stop <container>               # Stop container
docker rm <container>                 # Remove container
docker rmi <image>                    # Remove image
```

---

## 🛠️ Tech Stack

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat&logo=amazonaws&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_24.04-E95420?style=flat&logo=ubuntu&logoColor=white)

---

*Deployed by [Deep Bijwe](https://www.linkedin.com/in/deep-bijwe) · [deepbijwe.in](https://deepbijwe.in) · [GitHub](https://github.com/deepbijwe)*