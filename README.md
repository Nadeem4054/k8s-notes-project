# Simple Notes App on Kubernetes

A simple notes app built with React and Django, deployed on a kubeadm cluster (1 master, 2 workers) on AWS EC2.

Based on [django-notes-app](https://github.com/LondheShubham153/django-notes-app) by LondheShubham153.

## Requirements
- Python 3.9
- Node.js and React
- Docker
- Kubernetes cluster

## Run with Docker
```bash
git clone https://github.com/Nadeem4054/k8s-notes-project.git
cd k8s-notes-project
docker build -t notes-app .
docker run -d -p 8000:8000 notes-app:latest
```

## Deploy on Kubernetes
The deployment uses the image `nadeem599/notes-app:v1`.

```bash
kubectl apply -f kubernetes/name-space.yaml
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml
kubectl get all -n notes-app
```

Allow TCP port 30080 in the worker's security group, then open `http://<worker-public-IP>:30080`.

Note: SQLite data is stored inside the pod and is lost if the pod is replaced.

## Nginx (optional)
Install Nginx to use it as a reverse proxy:
```bash
sudo apt-get update
sudo apt install nginx
```
