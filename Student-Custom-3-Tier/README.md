# 🐳3-Tier Student App Deployment on AWS EC2 with Docker Compose

**Project:** EduVault — Student Registry  
**Stack:** MariaDB → Spring Boot (Java) → React (Vite) + Apache  
**Deployment target:** AWS EC2 `t3.micro` — Ubuntu 26.04 LTS — ap-south-1 (Mumbai)

---

## Architecture overview

```
                        ┌─────────────────────────────────────────────────┐
                        │           EC2 Instance (t3.micro)               │
                        │         Ubuntu 26.04 — ap-south-1a              │
                        │                                                 │
  Browser               │  Docker Compose Network: student-app_app-network│
  (Port 80)  ─────────► │   ┌─────────────┐   API calls   ┌─────────────┐ │
                        │  │  Frontend   │ ─────────────► │   Backend   │ │
                        │  │  (Apache)   │  :8080/api     │ (Spring Boot│ │
  API calls             │  │  Port 80    │                │  Port 8080  │ │
  (Port 8080)──────────►│  └─────────────┘                └──────┬──────┘ │
                        │   student_frontend                      │       │
                        │                                   JDBC  │       │
                        │                                                 │
                        │                                ┌─────────────┐  │
                        │                                │  Database   │  │
                        │                                │  (MariaDB)  │  │
                        │                                │  Port 3306  │  │
                        │                                └─────────────┘  │
                        │                                 student_db      │
                        └─────────────────────────────────────────────────┘

  Security Group Inbound Rules:
  ┌──────────┬──────────┬───────────┐
  │ Port 22  │ Port 80  │ Port 8080 │
  │   SSH    │  HTTP    │   Java    │
  └──────────┴──────────┴───────────┘
```

---

## Step 1 — Launch EC2 Instance

Launch a new EC2 instance in the AWS Console with the following settings:

| Field | Value |
|---|---|
| Name | `custom-student-3-tier` |
| AMI | Ubuntu (26.04 LTS or latest) |
| Instance type | `t3.micro` |
| Key pair | `my-mumbai.pem` |
| Network | Default VPC |
| Security group inbound | SSH (22), HTTP (80), Custom TCP (3306), Custom TCP (8080) |

Once launched, wait for the instance status to show **Running** with **3/3 checks passed**.

---

## Step 2 — SSH into the Instance

```bash
ssh -i my-mumbai.pem ubuntu@<your-public-ip>
```

Accept the fingerprint prompt, then switch to root:

```bash
sudo -i
```

---

## Step 3 — Install Docker and Docker Compose

Update packages and install Docker:

```bash
apt update && apt install docker.io -y
```

Install the Docker Compose plugin:

```bash
mkdir -p ~/.docker/cli-plugins/

curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 \
  -o ~/.docker/cli-plugins/docker-compose

chmod +x ~/.docker/cli-plugins/docker-compose
```

Verify both installations:

```bash
docker --version
docker compose version
```

Expected output for Compose: `Docker Compose version v2.x.x`

---

## Step 4 — Clone the Project

```bash
git clone https://github.com/deepbijwe/3-Tier-Projects.git
ls
cd 3-Tier-Projects/student-app
ls
```

You should see the following files:

```
DEPLOYMENT.md   QUICKSTART.md   README.md   UI_COMPARISON.md
backend/        docker-compose.yml          frontend/    init.sql
```

---

## Step 5 — Review the docker-compose.yml

Before proceeding, read the Compose file to understand what services are declared, what networks and volumes are defined, and what environment variables are expected.

```bash
vim docker-compose.yml
```

Key things to note: the service names (`db`, `backend`, `frontend`), the shared network name (`student-app_app-network`), and the named volume (`student-app_db_data`).

---

## Step 6 — Configure the Backend

Navigate to the backend directory and open `application.properties`:

```bash
cd backend/
vim application.properties
```

The file should contain:

```properties
server.port=8080
spring.datasource.url=jdbc:mariadb://db:3306/student_db
spring.datasource.username=root
spring.datasource.password=redhat
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

> **Important:** The hostname `db` in the datasource URL is the Docker Compose service name — not an IP address. Docker automatically registers each service name as an internal DNS hostname within the shared network. This is why you can reference `db:3306` before the database container has even been created.

If your `docker-compose.yml` uses a different service name or a different database password, update this file accordingly.

Save and exit: `ESC` then `:wq`

---

## Step 7 — Configure the Frontend

Navigate to the frontend directory:

```bash
cd ..
cd frontend/
ls -a
```

You will see a `.env` file among the hidden files. Open it:

```bash
vim .env
```

Update the API URL to point to your EC2 instance's public IP:

```env
VITE_API_URL=http://<your-public-ip>:8080/api
```

Example:

```env
VITE_API_URL=http://15.206.79.221:8080/api
```

Save and exit: `ESC` then `:wq`

Also review the Dockerfile in this directory to understand the multi-stage build (Node.js build → Apache serve):

```bash
vim Dockerfile
```

---

## Step 8 — Build and Start All Containers

Navigate back to the `student-app` directory (where `docker-compose.yml` lives) and run:

```bash
cd ..
docker compose up -d
```

Docker will:
1. Pull the `mariadb:10.6` image
2. Build the `student-app-backend` image (Maven build inside Docker)
3. Build the `student-app-frontend` image (Vite build → Apache)
4. Create the shared network and named volume
5. Start all three containers in dependency order

A successful run ends with output similar to:

```
✔ Image mariadb:10.6             Pulled         8.8s
✔ Image student-app-backend      Built         152.7s
✔ Image student-app-frontend     Built          70.1s
✔ Network student-app_app-network  Created       0.1s
✔ Volume student-app_db_data       Created       0.0s
✔ Container student_db             Healthy      11.0s
✔ Container student_backend        Started      11.1s
✔ Container student_frontend       Started      11.3s
```

Verify all containers are running:

```bash
docker compose ps -a
```

Expected output:

```
NAME              IMAGE                   STATUS           PORTS
student_backend   student-app-backend     Up 10 minutes    0.0.0.0:8080->8080/tcp
student_db        mariadb:10.6            Up 10 minutes (healthy)   3306/tcp
student_frontend  student-app-frontend    Up 10 minutes    0.0.0.0:80->80/tcp
```

---

## Step 9 — Open the Security Group Ports

In the AWS Console, go to **EC2 → Security Groups**, select the security group attached to your instance, and edit the inbound rules to add:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | Your IP (or 0.0.0.0/0 for open) |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| Custom TCP | TCP | 8080 | 0.0.0.0/0 |

Save the rules.

---

## Step 10 — Access the Application

Open your browser and navigate to:

```
http://<your-public-ip>
```

The EduVault Student Registry dashboard should load. You can register a student using the form on the left side and see the entry appear in the Student Records table immediately.

---

## Step 11 — Verify Database Entries

Connect to the MariaDB container to confirm data is being persisted:

```bash
docker exec -it student_db mariadb -predhat
```

Inside the MariaDB shell:

```sql
show databases;
use student_db;
show tables;
SELECT * FROM user;
```

You should see the student records you registered through the UI — confirming the full 3-tier flow: browser → Apache frontend → Spring Boot backend → MariaDB database.

---

## Troubleshooting

**Containers not starting:** Run `docker compose logs` to see per-service output. Check that `application.properties` uses `db` as the hostname (not `localhost` or an IP).

**Frontend not loading:** Confirm port 80 is open in the security group inbound rules.

**API calls failing:** Confirm port 8080 is open, and that `VITE_API_URL` in `.env` matches the instance's current public IP (this changes if you stop and restart the instance without an Elastic IP).

**Data not persisting between restarts:** Ensure you run `docker compose down` (not `docker compose down -v`) to preserve the named volume `student-app_db_data`.

---
ls
## Quick Reference

| Component | Technology | Port |
|---|---|---|
| Database | MariaDB 10.6 | 3306 (internal) |
| Backend | Spring Boot (Java 21) | 8080 |
| Frontend | React + Vite + Apache | 80 |
| Build tool (backend) | Maven Wrapper (`mvnw`) | — |
| Build tool (frontend) | Vite | — |
| Compose version | Docker Compose v2.5.1+ | — |