# 🚀 Two-Tier Flask Application on Amazon EKS


A production-ready, containerized two-tier web application deployed on **Amazon EKS** using **Docker** and **Kubernetes**. This project demonstrates a complete cloud-native deployment workflow from local development to AWS.

---

## 🏗️ Architecture

```
           Users
             │
     ┌───────▼────────┐
     │ AWS LoadBalancer│
     └───────┬────────┘
             │
     ┌───────▼────────┐
     │   K8s Service  │
     └───────┬────────┘
             │
     ┌───────▼────────┐
     │  Flask App Pods│  (Application Layer)
     └───────┬────────┘
             │
     ┌───────▼────────┐
     │  MySQL Service │
     └───────┬────────┘
             │
     ┌───────▼────────┐
     │   MySQL Pod    │  (Database Layer)
     └────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Application | Python Flask |
| Database | MySQL |
| Containerization | Docker & Docker Compose |
| Orchestration | Kubernetes |
| Cloud Platform | Amazon EKS (AWS) |
| Exposure | AWS LoadBalancer |
| CLI Tools | kubectl, eksctl |

---

## 📂 Project Structure

```
.
├── Dockerfile                        # Production Dockerfile
├── Dockerfile-multistage             # Multi-stage optimized build
├── app.py                            # Flask application
├── docker-compose.yml                # Local development setup
├── requirements.txt                  # Python dependencies
├── message.sql                       # Database schema/seed
├── templates/
│   └── index.html                    # Frontend template
│
└── eks-manifests/
    ├── mysql-configmap.yml           # MySQL configuration
    ├── mysql-deployment.yml          # MySQL Deployment
    ├── mysql-secrets.yml             # MySQL credentials (base64)
    ├── mysql-svc.yml                 # MySQL ClusterIP Service
    ├── two-tier-app-deployment.yml   # Flask app Deployment
    └── two-tier-app-svc.yml          # Flask app LoadBalancer Service
```

---

## 🚀 Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) & Docker Compose
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [eksctl](https://eksctl.io/)
- AWS CLI configured with appropriate IAM permissions

---

### Local Setup with Docker Compose

**1. Clone the repository**

```bash
git clone https://github.com/sidhi6276/eks-two-tier-flask-app.git
cd eks-two-tier-flask-app
```

**2. Build the Docker image**

```bash
docker build -t flask-two-tier-app .
```

**3. Start the application**

```bash
docker compose up -d
```

The app will be available at `http://localhost:5000`

**4. Stop the application**

```bash
docker compose down
```

---

## 🐳 Docker Hub Image

The pre-built image is available on Docker Hub and can be pulled directly:

```bash
docker pull sidhigoel/flask-app:tagname
```

Or run it directly:

```bash
docker run -d -p 5000:5000 sidhigoel/flask-app:tagname
```

> 🔗 Docker Hub: [sidhigoel/flask-app](https://hub.docker.com/r/sidhigoel/flask-app)

To build and push your own version:

```bash
# Build
docker build -t flask-two-tier-app .

# Tag
docker tag flask-two-tier-app sidhigoel/flask-app:tagname

# Push
docker push sidhigoel/flask-app:tagname
```

---

## ☁️ AWS EKS Deployment

### Step 1: Create the EKS Cluster

```bash
eksctl create cluster \
  --name tws-cluster \
  --region ap-south-1 \
  --nodegroup-name linux-nodes \
  --node-type t3.small \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 3 \
  --managed
```

### Step 2: Verify the Cluster

```bash
kubectl get nodes
```

### Step 3: Apply Kubernetes Manifests

```bash
kubectl apply -f eks-manifests/
```

### Step 4: Verify Deployment

```bash
# Check all pods are running
kubectl get pods

# Check services (look for the LoadBalancer EXTERNAL-IP)
kubectl get svc
```

### Step 5: Access the Application

Once the LoadBalancer is provisioned (may take 2–3 minutes), copy the `EXTERNAL-IP` and open it in your browser:


## ☸️ Kubernetes Resources

| Resource | Description |
|----------|-------------|
| `Deployment` | Manages Flask app & MySQL pods with desired replica state |
| `Service (LoadBalancer)` | Exposes Flask app publicly via AWS ELB |
| `Service (ClusterIP)` | Internal MySQL communication within the cluster |
| `ConfigMap` | Non-sensitive MySQL configuration (DB name, host) |
| `Secret` | Base64-encoded MySQL credentials |
---

---

## 👩‍💻 Author

**Sidhi Goel**
⭐ If you found this project helpful, give it a star on GitHub!
