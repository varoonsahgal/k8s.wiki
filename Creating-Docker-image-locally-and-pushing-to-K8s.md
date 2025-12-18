This lab works cleanly with **Docker Desktop or Rancher Desktop** (local cluster).

---

# Lab: From Custom Docker Image → Kubernetes Pod

## Goal

Create **your own Docker image**, push it to a **local registry**, and run it in **Kubernetes**.

---

## What you will learn

* How your app becomes a container
* How Kubernetes pulls and runs *your* image
* How Pods expose ports
* How Kubernetes differs from `docker run`

---

## Step 0: Prerequisites

You should already have:

* Docker installed
* Kubernetes enabled (Docker Desktop or Rancher Desktop)
* `kubectl` working

Verify:

```bash
kubectl get nodes
```

---

## Step 1: Create a simple backend app

Create a new directory:

```bash
mkdir hello-k8s
cd hello-k8s
```

Create **`index.html`**:

```html
<!DOCTYPE html>
<html>
  <body>
    <h1>Hello from my OWN Docker image!</h1>
    <p>Running inside Kubernetes</p>
  </body>
</html>
```

---

## Step 2: Create a Dockerfile

Create **`Dockerfile`**:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

What this does:

* Uses nginx
* Replaces the default homepage with yours

---

## Step 3: Build your Docker image

```bash
docker build -t hello-k8s:v1 .
```

Verify it runs locally:

```bash
docker run -p 8080:80 hello-k8s:v1
```

Open browser:

```
http://localhost:8080
```

✔️ You’ve built a **real image**.

Stop container when done.

---

## Step 4: Make the image available to Kubernetes

### Option A (recommended for class): Use local images

If using **Docker Desktop or Rancher Desktop**, Kubernetes can already see local images.

Verify:

```bash
docker images | grep hello-k8s
```

No registry push needed.

---

## Step 5: Create a Kubernetes Pod

Create **`pod.yaml`**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello-pod
spec:
  containers:
  - name: web
    image: hello-k8s:v1
    ports:
      - containerPort: 80
```

Apply it:

```bash
kubectl apply -f pod.yaml
```

Check status:

```bash
kubectl get pods
```

---

## Step 6: Access the Pod

Use **port forwarding**:

```bash
kubectl port-forward pod/hello-pod 8081:80
```

Open browser:

```
http://localhost:8081
```

✔️ Your own Docker image is now running in Kubernetes.

---

## Step 7: Prove this is Kubernetes (not Docker)

```bash
kubectl describe pod hello-pod
```

Observe:

* Pod IP
* Container name
* Image name
* Node name

Delete the Pod:

```bash
kubectl delete pod hello-pod
```

➡️ Container is gone — Kubernetes was managing it.

---

## Step 8 (Optional): Convert Pod → Deployment

Create **`deployment.yaml`**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-deploy
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
      - name: web
        image: hello-k8s:v1
        ports:
          - containerPort: 80
```

Apply:

```bash
kubectl apply -f deployment.yaml
kubectl get pods
```

✔️ Two Pods, same image, different IPs.

---

## Discussion checkpoints (important)

Ask participants:

* Where did the image come from?
* What does Kubernetes do that Docker didn’t?
* Why don’t we expose ports directly like `docker run`?
* What happens if a Pod crashes?

---

## Key mental model (critical)

```
Source code
  ↓
Docker image
  ↓
Kubernetes Pod
  ↓
(Deployment / Service later)
```

Kubernetes **does not replace Docker** — it *orchestrates containers*.

---

## One-sentence takeaway

**If you can build a Docker image, you can run it in Kubernetes — Kubernetes just adds scheduling, health, and scale.**

If you want, next steps could include:

* Adding a sidecar to this Pod
* Pushing to Docker Hub instead of local
* Turning this into a Service
* Mapping this to a Spring Boot app
