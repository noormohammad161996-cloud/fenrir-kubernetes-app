# 🚀 Fenrir Kubernetes App (Flask + Docker + Kubernetes)

## 📌 Overview

This project demonstrates an **end-to-end Kubernetes workflow** by deploying a Flask-based application inside a Kubernetes cluster using Minikube.

It includes:

* Application development (Flask)
* Containerization (Docker)
* Deployment (Kubernetes)
* Service exposure (NodePort & Port Forward)
* Environment variable handling

---

## 🧱 Architecture

```
User (Browser)
     ↓
Kubernetes Service
     ↓
Pods (Flask App Containers)
     ↓
Docker Image (Fenrir App)
```

---

## 📁 Project Structure

```
fenrir-project/
├── app.py
├── Dockerfile
├── requirements.txt
├── templates/
│   └── index.html
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
└── venv/
```

---

## ⚙️ Technologies Used

* Python (Flask)
* Docker
* Kubernetes
* Minikube
* kubectl

---

## 🐍 Application Details

The app:

* Displays environment variables
* Runs on configurable PORT
* Uses Jinja2 templating

---

## 📦 Docker Commands Used

### Build Docker Image

```
docker build -t fenrir-app .
```

### Run Container

```
docker run -p 8000:8000 fenrir-app
```

### Tag Image

```
docker tag fenrir-app noormohammad07/fenrir:v1
```

### Push to Docker Hub

```
docker push noormohammad07/fenrir:v1
```

---

## ☸️ Kubernetes Setup

### Start Minikube

```
minikube start
```

### Create Namespace

```
kubectl create namespace fenrir
```

---

## 🚀 Deployment

### Apply Deployment

```
kubectl apply -f k8s/deployment.yaml
```

### Check Pods

```
kubectl get pods -n fenrir
```

### Describe Pod (Debugging)

```
kubectl describe pod <pod-name> -n fenrir
```

---

## 🌐 Service (Expose Application)

### Apply Service

```
kubectl apply -f k8s/service.yaml
```

### Check Service

```
kubectl get svc -n fenrir
```

---

## 🔗 Access Application

### Method 1: Port Forward (Recommended)

```
kubectl port-forward svc/fenrir-service 8000:8000 -n fenrir
```

👉 Open in browser:

```
http://127.0.0.1:8000
```

---

### Method 2: Minikube Service

```
minikube service fenrir-service -n fenrir --url
```

👉 Example URL:

```
http://127.0.0.1:XXXXX
```

---

### Method 3: NodePort (Optional)

```
minikube ip
```

👉 Example:

```
http://192.168.49.2:<NodePort>
```

---

## 📊 Kubernetes Dashboard

### Open Dashboard

```
minikube dashboard --url
```

👉 Example:

```
http://127.0.0.1:XXXXX/api/v1/namespaces/kubernetes-dashboard/services/http:kubernetes-dashboard:/proxy/
```

---

## 🔍 Important Commands Used

### Cluster Info

```
kubectl get nodes
```

### Get All Resources

```
kubectl get all -n fenrir
```

### Logs

```
kubectl logs <pod-name> -n fenrir
```

### Delete Resources

```
kubectl delete deployment fenrir -n fenrir
kubectl delete service fenrir-service -n fenrir
```

---

## 🌱 Environment Variables

Defined in Deployment:

```
env:
  - name: PORT
    value: "8000"
```

Automatically injected by Kubernetes:

* KUBERNETES_SERVICE_HOST
* KUBERNETES_SERVICE_PORT
* HOSTNAME

---

## 🐞 Issues Faced & Fixes

### ❌ TemplateNotFound

✔ Fixed by using `templates/` folder

### ❌ Docker build failed

✔ Missing `requirements.txt`

### ❌ Service not accessible

✔ Used port-forward / NodePort

### ❌ WSL browser issue

✔ Used `explorer.exe` or manual URL

### ❌ NodePort already allocated

✔ Removed nodePort or changed port

### ❌ Folder corruption (/mnt/g)

✔ Moved project to Linux home (`~/`)

---

## 🎯 Key Learnings

* Kubernetes Deployment & Service concepts
* Difference between ClusterIP, NodePort, Port-forward
* Docker image creation & pushing
* Debugging real DevOps issues
* Environment variable usage in Kubernetes

---

## 🚀 Future Improvements

* Add Ingress (custom domain)
* Add CI/CD pipeline (GitHub Actions)
* Deploy on AWS EKS
* Add database (MongoDB/PostgreSQL)

---

## 👨‍💻 Author

**Noor Mohammad**

GitHub:
https://github.com/noormohammad161996-cloud

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
