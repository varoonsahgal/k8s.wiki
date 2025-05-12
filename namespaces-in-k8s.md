
## 🧪 Exercise: Exploring Namespaces in Kubernetes

### 🎯 Goal:

Understand how Kubernetes namespaces isolate resources and how to interact with them using `kubectl`.

---

### ✅ Step-by-step Instructions

1. **List all namespaces**

   ```bash
   kubectl get namespaces
   ```

2. **Create a new namespace**

   ```bash
   kubectl create namespace dev
   ```

3. **Run a pod in the new namespace**

   ```bash
   kubectl run nginx --image=nginx --namespace=dev
   ```

4. **Check the pod status in the `dev` namespace**

   ```bash
   kubectl get pods -n dev
   ```

5. **Try getting pods without specifying the namespace (should not show the new pod)**

   ```bash
   kubectl get pods
   ```

6. **Set the current namespace context (optional but helpful)**

   ```bash
   kubectl config set-context --current --namespace=dev
   kubectl get pods   # Now defaults to dev namespace
   ```

7. **Delete the namespace**

   ```bash
   kubectl delete namespace dev
   ```

---

### 💡 Bonus Challenge

Create two namespaces (`dev` and `prod`) and deploy the same app (e.g., nginx) into both. Then:

* Compare the resource names
* Try accessing one from the other (they can’t by default)
* Observe how isolation works

---

