# Kubernetes Sidecar Lab: Shared IP & `localhost`

## Goal

Prove that **multiple containers in the same Pod share one IP address and can communicate over `localhost`**.

---

## What you will observe

* Both containers have the **same Pod IP**
* Containers talk via **`localhost`**
* Killing one container does **not** kill the Pod
* Recreating the Pod gives it a **new IP**

---

## Architecture

```
Pod
 ├── web-app (nginx)
 └── sidecar (curl loop)
```

The sidecar continuously calls the web app using `localhost`.

---

## Step 1: Create the Pod with a sidecar

Create a file called **`sidecar-pod.yaml`**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-demo
spec:
  containers:
  - name: web
    image: nginx
    ports:
      - containerPort: 80

  - name: sidecar
    image: curlimages/curl
    command: ["/bin/sh"]
    args:
      - -c
      - |
        while true; do
          echo "Sidecar calling web on localhost..."
          curl -s http://localhost
          sleep 5
        done
```

Apply it:

```bash
kubectl apply -f sidecar-pod.yaml
```

---

## Step 2: Verify the Pod IP

```bash
kubectl get pod sidecar-demo -o wide
```

You’ll see something like:

```
NAME           IP
sidecar-demo   10.244.1.7
```

This is the **single IP for BOTH containers**.

---

## Step 3: View sidecar logs (proof of localhost networking)

```bash
kubectl logs sidecar-demo -c sidecar
```

You should see HTML output from nginx:

```html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

✔️ This proves:

* Sidecar reaches web app via `localhost`
* No Service
* No DNS
* No pod IP used explicitly

---

## Step 4: Prove containers share the same IP

Exec into **both containers**:

```bash
kubectl exec -it sidecar-demo -c web -- sh
```

```bash
ip addr show eth0
```

Exit, then:

```bash
kubectl exec -it sidecar-demo -c sidecar -- sh
```

```bash
ip addr show eth0
```

➡️ You’ll see the **same IP address** in both containers.

---

## Step 5: Kill the sidecar (observe Pod behavior)

```bash
kubectl exec sidecar-demo -c sidecar -- pkill curl
```

Check pod status:

```bash
kubectl get pod sidecar-demo
```

* Pod still exists
* Kubernetes restarts only the **sidecar container**
* Web container keeps running

This reinforces:

> Containers are independently managed **inside the same Pod**

---

## Step 6: Delete & recreate the Pod (IP changes)

```bash
kubectl delete pod sidecar-demo
kubectl apply -f sidecar-pod.yaml
kubectl get pod sidecar-demo -o wide
```

➡️ **New Pod IP**, same behavior.

---

## Discussion prompts (useful for debrief)

* Why do sidecars use `localhost` instead of Services?
* Why can’t two containers bind to the same port?
* Why are Pod IPs not stable?
* How would this look with **Envoy / Istio**?

---

## Optional extensions (advanced)

* Add a **shared volume** and have sidecar write logs
* Replace curl loop with a **metrics exporter**
* Add a **Service** and show that it’s unnecessary inside a Pod
* Compare with **two separate pods** (requires Service)

---

## Key takeaway (one sentence)

**A sidecar works because all containers in a Pod share the same network namespace, IP address, and `localhost`.**

This lab usually “clicks” the concept immediately.
