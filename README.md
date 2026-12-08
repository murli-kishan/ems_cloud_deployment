# GitHub Actions – AWS Deployment

Forked an existing MERN-based Employee Management System and implemented AWS deployment, Docker Compose orchestration, GitHub Actions CI/CD, and infrastructure monitoring using Prometheus and Grafana.

### Tech Stack
- **Cloud:** AWS EC2, VPC, Security Groups
- **Containers:** Docker, Docker Compose
- **CI/CD:** GitHub Actions
- **Registry:** Docker Hub
- **Web Server:** Nginx
- **Monitoring:** Prometheus, Grafana, Node Exporter, cAdvisor
- **Database:** MongoDB

### Architecture
- Single EC2 instance hosting the application and monitoring stack.
- Docker Compose manages frontend, backend and MongoDB.
- Nginx routes API requests to the backend.
- Prometheus collects host and container metrics.
- Grafana visualizes infrastructure performance.

### CI/CD Pipeline

![GitHub Actions successful deployment](screenshots/github-actions-success.png)

GitHub Actions automates:
1. Cloning application source code.
2. Building frontend and backend Docker images.
3. Pushing images to Docker Hub.
4. Deploying updated images to EC2 through SSH and Docker Compose.

### Monitoring

![Grafana monitoring dashboard](screenshots/grafana-dashboard.png)

![Prometheus targets showing all services UP](screenshots/prometheus-targets.png)

Grafana dashboards visualize:
- EC2 CPU, memory and disk usage.
- Docker container memory usage.

### Additional Screenshots

**Application**

![EMS Application](screenshots/application-running.png)

**Docker Containers**

![Docker Containers](screenshots/Docker-containers.png)

**AWS Infrastructure**

![AWS VPC](screenshots/vpc-setup.png)

### Original Application Credit
Based on the original Employee Management System by [ShivankK26](https://github.com/ShivankK26).

See [DECISIONS.md](DECISIONS.md) for architecture decisions and implementation challenges.


