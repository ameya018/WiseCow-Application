Wisecow Application – Kubernetes Deployment

Project Overview
This project containerizes the Wisecow application using Docker and deploys it to Kubernetes on an AWS EC2 instance using k3s.

GitHub Actions automates building and pushing the Docker image to Docker Hub and deploying the updated application to Kubernetes.
Technologies Used
- AWS EC2 and Ubuntu
- Docker and Docker Hub
- Kubernetes (k3s)
- GitHub and GitHub Actions
- Traefik Ingress
- OpenSSL and TLS

Architecture
GitHub
  |
  v
GitHub Actions
  |
  +--> Build Docker image
  |
  +--> Push image to Docker Hub
  |
  +--> SSH to EC2 and update Kubernetes
                 |
                 v
              k3s Cluster
                 |
          Wisecow Pods (2)
                 |
          Kubernetes Service
                 |
           Traefik Ingress
                 |
              HTTPS


Deployment
Build the Docker image:
docker build -t ameya318/wisecow:latest .
Apply the Kubernetes manifests:
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/ingress.yaml
Check the deployment:
kubectl get pods
kubectl get svc
kubectl get ingress

CI/CD
The GitHub Actions workflow:
1. Builds the Docker image.
2. Pushes the image to Docker Hub.
3. Connects to the EC2 instance using SSH.
4. Updates the Kubernetes Deployment.
Docker Hub credentials and EC2 SSH details are stored in GitHub Actions Secrets.
TLS
Traefik handles HTTPS traffic and forwards requests to the Wisecow Service.

A self-signed TLS certificate is used. HTTPS traffic is encrypted, but browsers show a certificate warning because the certificate is not issued by a publicly trusted authority.

Application URL:
https://15.252.96.44

Screenshots
Docker Hub – Published Images

GitHub Actions – Successful Pipeline

Kubernetes – Pods, Service and Ingress

Repository Links
- Source project: https://github.com/nyrahul/wisecow
- Project repository: https://github.com/ameya018/WiseCow-Application
- Docker Hub: https://hub.docker.com/r/ameya318/wisecow
