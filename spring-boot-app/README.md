# Spring Boot on EKS with Argo CD, Jenkins, Prometheus & Grafana

A comprehensive guide to deploying a Spring Boot application on Amazon EKS using Argo CD for GitOps, Jenkins for CI/CD, SonarQube for code quality, and monitoring with Prometheus & Grafana.

## 🚀 Solution Overview

This project demonstrates:
- Building a Spring Boot application with Maven
- Containerizing with Docker
- Deploying on Amazon EKS cluster
- Automating deployment with Jenkins CI/CD pipeline
- Implementing GitOps with Argo CD
- Code quality analysis with SonarQube
- Monitoring cluster health with Prometheus & Grafana

## 📋 Prerequisites

- AWS Account with appropriate permissions
- Docker Hub account
- GitHub account
- Ubuntu/Linux environment

## 🛠️ Complete Step-by-Step Implementation

```bash
#############################################
# STEP 1: Install Java, Git, Jenkins, and Docker
#############################################

# Install Java
sudo apt-get update
sudo apt-get install -y openjdk-11-jdk

# Install Git
sudo apt-get install -y git

# Install Jenkins
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt-get update
sudo apt-get install -y jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins

# Install Docker
sudo apt-get install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins

#############################################
# STEP 2: Install AWS CLI, kubectl, and eksctl
#############################################

# Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client

# Install eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version

#############################################
# STEP 3: Install Helm
#############################################

sudo apt-get install curl gpg apt-transport-https --yes
curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/helm.gpg] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update && sudo apt-get install helm bash-completion
echo 'source <(helm completion bash)' >> ~/.bashrc
echo 'alias h=helm' >> ~/.bashrc
echo 'complete -F __start_helm h' >> ~/.bashrc
source ~/.bashrc

#############################################
# STEP 4: Install SonarQube
#############################################

# Pull and run SonarQube container
docker run -d --name sonarqube \
  -p 9000:9000 \
  -p 9092:9092 \
  -e SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true \
  sonarqube:latest

# Wait for SonarQube to start (about 2-3 minutes)
echo "Waiting for SonarQube to start..."
sleep 180

# Check if SonarQube is running
docker ps | grep sonarqube

# SonarQube will be available at: http://<your-server-ip>:9000
# Default credentials: admin/admin

# Access SonarQube UI and:
# 1. Login with admin/admin
# 2. Reset password
# 3. Generate a token (save it for Jenkins)
# 4. In Jenkins, add credentials:
#    - Type: Secret text
#    - ID: sonarqube
#    - Secret: Your SonarQube token

#############################################
# STEP 5: Configure Jenkins
#############################################

# Get Jenkins initial password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

# Access Jenkins at http://<your-server-ip>:8080
# Install suggested plugins
# Additionally install: SonarQube Scanner plugin

# Create admin user
# Add credentials in Jenkins:
#   - docker-cred: Docker Hub username and access token (Read/Write scope)
#   - github-cred: GitHub Personal Access Token (repo permissions)
#   - sonarqube: SonarQube authentication token (Secret text)

# Configure SonarQube in Jenkins:
# 1. Go to Manage Jenkins > Configure System
# 2. Find SonarQube servers section
# 3. Add SonarQube server
# 4. Name: sonarqube-server
# 5. Server URL: http://<your-server-ip>:9000
# 6. Server authentication token: Select sonarqube credential

#############################################
# STEP 6: Configure AWS CLI
#############################################

aws configure
# Provide:
# - Access Key ID
# - Secret Access Key
# - Region (e.g., ap-south-1)
# - Output format (json)

#############################################
# STEP 7: Create EKS Cluster and Nodegroup
#############################################

# Create EKS cluster without nodegroup
eksctl create cluster --name my-cluster --region ap-south-1 --version 1.33 --without-nodegroup

# Create nodegroup
eksctl create nodegroup --cluster my-cluster --name my-nodes-ng --nodes 3 --nodes-min 3 --nodes-max 6 --node-type t3.medium

# Update kubeconfig
aws eks update-kubeconfig --name my-cluster --region ap-south-1

# Associate IAM OIDC Provider
eksctl utils associate-iam-oidc-provider --cluster my-cluster --approve

# Create IAM Policy for AWS Load Balancer Controller
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.13.3/docs/install/iam_policy.json
aws iam create-policy --policy-name AWSLoadBalancerControllerIAMPolicy --policy-document file://iam_policy.json

# Create Service Account
eksctl create iamserviceaccount \
  --cluster=my-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --attach-policy-arn=arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --override-existing-serviceaccounts \
  --region ap-south-1 \
  --approve

# Install AWS Load Balancer Controller
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=my-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=ap-south-1 \
  --version 1.13.3

# Verify installation
kubectl get deployment -n kube-system aws-load-balancer-controller

#############################################
# STEP 8: Install Monitoring Stack (Prometheus & Grafana)
#############################################

# Add Prometheus Helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
kubectl create namespace prometheus
helm install stable prometheus-community/kube-prometheus-stack -n prometheus

# Check pods and services
kubectl get pods -n prometheus
kubectl get svc -n prometheus

# Get Grafana admin password
kubectl get secret -n prometheus stable-grafana -o jsonpath="{.data.admin-password}" | base64 --decode

# Grafana Login Credentials:
# Username: admin
# Password: (output from above command)

# Recommended Grafana Dashboards:
# - Kubernetes Monitoring Dashboard (12740)
# - Node Exporter (1860)
# - Kubernetes / Views / Namespace (15758)

#############################################
# STEP 9: Install Argo CD
#############################################

# Add Argo Helm repo
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
kubectl create namespace argocd

# Install Argo CD
helm install argocd argo/argo-cd --namespace argocd

# Check installation
kubectl get all -n argocd

# Patch service to LoadBalancer
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'

# Get Argo CD LoadBalancer URL
kubectl get svc argocd-server -n argocd -o json | jq --raw-output '.status.loadBalancer.ingress[0].hostname'

# Get Argo CD admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Argo CD Login Credentials:
# Username: admin
# Password: (output from above command)

#############################################
# STEP 10: Cleanup (Delete all resources)
#############################################

# Delete EKS cluster
eksctl delete cluster --name my-cluster --region ap-south-1

# Stop and remove SonarQube container
docker stop sonarqube
docker rm sonarqube
