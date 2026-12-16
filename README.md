
 # 🚀 CI/CD Pipeline using GitHub Actions, Docker, Docker Hub, and AWS EC2 (Nginx) - 10

## 📌 Project Overview

This project demonstrates an automated CI/CD (Continuous Integration and Continuous Deployment) pipeline using GitHub Actions, Docker, Docker Hub, and AWS EC2.

Whenever a developer pushes new code to the GitHub repository, GitHub Actions automatically triggers the pipeline, builds a Docker image, pushes it to Docker Hub, and deploys the updated application on an AWS EC2 instance.

The application is hosted using the Nginx web server inside a Docker container.

## 🏗️ Architecture

```text
Developer
    |
    | Push Code
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    | Build Docker Image
    v
Docker Image
    |
    | Push Image
    v
Docker Hub
    |
    | Pull Image via SSH
    v
AWS EC2 Instance
    |
    | Run Docker Container
    v
Nginx Web Server
    |
    v
Live Website
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Git & GitHub | Source code management |
| GitHub Actions | CI/CD automation |
| Docker | Application containerization |
| Docker Hub | Docker image registry |
| AWS EC2 | Cloud hosting |
| Ubuntu | Operating system |
| Nginx | Web server |
| SSH | Secure remote connection |

## 📂 Project Structure

```text
github-docker-ec2-cicd/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── Dockerfile
│
└── index.html
```

## ⚙️ Implementation Steps

### 1. Create an AWS EC2 Instance

- Launch an Ubuntu Server EC2 instance.
- Configure the security group.
- Allow SSH (Port 22) and HTTP (Port 80).
- Connect to the instance using SSH or EC2 Instance Connect.

### 2. Install Docker on EC2

Update the package repository:

```bash
sudo apt update
```

Install Docker:

```bash
sudo apt install docker.io -y
```

Start and enable Docker:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

Add the Ubuntu user to the Docker group:

```bash
sudo usermod -aG docker ubuntu
```

Verify Docker:

```bash
docker --version
docker ps
```

Reconnect to activate Docker group permissions.

### 3. Create a Dockerfile

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

This Dockerfile uses the lightweight Nginx Alpine image and copies the website into the Nginx default document directory.

### 4. Create a Docker Hub Repository

- Create an account on Docker Hub.
- Create a repository named `cicd-nginx-website`.
- Generate a Docker Hub access token with Read & Write permissions.

### 5. Configure GitHub Secrets

Navigate to:

GitHub Repository → Settings → Secrets and variables → Actions.

Create the following repository secrets:

| Secret Name | Description |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `EC2_HOST` | EC2 public IPv4 address |
| `EC2_USER` | ubuntu |
| `EC2_SSH_KEY` | EC2 private SSH key content |

Never expose credentials or private SSH keys in your GitHub repository.

### 6. Create GitHub Actions Workflow

Create the file:

`.github/workflows/deploy.yml`

```yaml
name: Docker CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Docker Hub Login
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and Push Docker Image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/cicd-nginx-website:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/cicd-nginx-website:${{ github.sha }}

      - name: Deploy on EC2
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            docker pull ${{ secrets.DOCKERHUB_USERNAME }}/cicd-nginx-website:${{ github.sha }}

            docker rm -f nginx-website || true

            docker run -d \
              --name nginx-website \
              --restart unless-stopped \
              -p 80:80 \
              ${{ secrets.DOCKERHUB_USERNAME }}/cicd-nginx-website:${{ github.sha }}

            docker ps
```

### 7. Push Code to GitHub

Add and commit the project files:

```bash
git add .
git commit -m "Initial CI/CD pipeline setup"
git push origin main
```

### 8. Verify GitHub Actions

- Open the GitHub repository.
- Navigate to the Actions tab.
- Open Docker CI/CD Pipeline.
- Verify that all workflow steps complete successfully.

### 9. Verify Docker Hub

Open your Docker Hub repository and verify that the image has been successfully pushed.

The repository will contain:

```text
cicd-nginx-website
    |
    |-- latest
    |
    |-- <Git commit SHA>
```

### 10. Verify Deployment on AWS EC2

Connect to EC2 and check running containers:

```bash
docker ps
```

Check container logs:

```bash
docker logs nginx-website
```

Test the website:

```bash
curl http://localhost
```

Open the following URL in your browser:

```text
http://YOUR_EC2_PUBLIC_IP
```

## 🔄 CI/CD Workflow

The pipeline automatically performs the following operations:

1. Developer pushes updated code to GitHub.
2. GitHub Actions detects the push event.
3. GitHub Actions checks out the source code.
4. Docker authenticates with Docker Hub.
5. A Docker image is built using the Dockerfile.
6. The image is pushed to Docker Hub with `latest` and Git commit SHA tags.
7. GitHub Actions connects to AWS EC2 using SSH.
8. EC2 pulls the new Docker image.
9. The previous Docker container is removed.
10. A new container is started with the updated application.

## 🧪 Testing Automatic Deployment

To verify the CI/CD pipeline:

1. Open `index.html` in GitHub.
2. Modify the website heading or content.
3. Commit the changes to the main branch.
4. Open the GitHub Actions tab.
5. Verify that a new workflow execution starts.
6. Wait for successful deployment.
7. Refresh the EC2 public IP in your browser.

The updated website should appear automatically without manually deploying the application.

## 🔍 Useful Docker Commands

| Command | Description |
|---|---|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker images` | List Docker images |
| `docker pull IMAGE` | Download an image |
| `docker logs nginx-website` | View container logs |
| `docker stop nginx-website` | Stop container |
| `docker rm -f nginx-website` | Remove container |
| `docker restart nginx-website` | Restart container |

## ⚠️ Troubleshooting

| Issue | Solution |
|---|---|
| SSH connection failed | Verify EC2 host, SSH key and security group |
| Docker permission denied | Reconnect after adding the user to the Docker group |
| Docker Hub login failed | Verify username and access token |
| Website not accessible | Check EC2 security group HTTP port 80 |
| Container not running | Check Docker container logs |
| GitHub Actions failed | Inspect the failed workflow step |

**Security Note:** GitHub-hosted runners do not have a fixed personal IP address. Do not assume that allowing only your computer's IP on EC2 SSH port 22 will allow GitHub Actions to connect. Use a restricted deployment network, self-hosted runner, or AWS Systems Manager for a more secure setup.

## 🎯 Learning Outcomes

Through this project, I learned:

- How to create automated CI/CD pipelines using GitHub Actions.
- How to build custom Docker images using Dockerfiles.
- How to push and pull images from Docker Hub.
- How to configure AWS EC2 for Docker-based application deployment.
- How to establish SSH connectivity between GitHub Actions and EC2.
- How to automate application deployment.
- How to verify and troubleshoot Docker containers.

## 🚀 Future Improvements

- Implement Docker health checks.
- Add automated deployment rollback.
- Implement blue-green deployment.
- Integrate Prometheus and Grafana for monitoring.
- Configure HTTPS using SSL certificates.
- Improve SSH and deployment security.

## 👨‍💻 Author

**Achyut Hadavani**

- GitHub: [@achyut777](https://github.com/achyut777)

---

⭐ If you find this project useful, feel free to explore and learn from it.

**Project:** Automated CI/CD Pipeline using GitHub Actions, Docker, Docker Hub, and AWS EC2.

