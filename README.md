# Lab 3: Storage Configuration

## Objective
This lab demonstrates how to configure storage in Kubernetes using **Persistent Volumes (PV), Persistent Volume Claims (PVC), and StorageClasses**. We will:
- Deploy an **NGINX** pod and create a file inside it.
- Observe file loss after pod deletion.
- Attach a **PVC** to ensure data persists across pod restarts.
- Compare **PV, PVC, and StorageClass**.

---

## 1. Create a Deployment

### **1.1. Define a Deployment YAML File**
Create `nginx-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```
Apply the deployment:
```bash
kubectl apply -f nginx-deployment.yaml
```

Verify the pod is running:
```bash
kubectl get pods
```

---

## 2. Create and Verify a File inside the Pod

### **2.1. Exec into the NGINX Pod and Create a File**
Find the pod name:
```bash
kubectl get pods -l app=nginx
```

Exec into the pod:
```bash
kubectl exec -it <nginx-pod-name> -- /bin/sh
```

Create a file inside the pod:
```sh
echo "hello, this is <your-name>" > /usr/share/nginx/html/hello.txt
```

Exit the pod and verify the file is served:
```bash
curl localhost/hello.txt
```

### **2.2. Delete the Pod and Observe File Loss**
```bash
kubectl delete pod <nginx-pod-name>
```
Wait for the deployment to recreate the pod:
```bash
kubectl get pods
```
Exec into the new pod and check if the file exists:
```bash
kubectl exec -it <new-nginx-pod-name> -- ls /usr/share/nginx/html/
```
**Observation:** The file is lost! This is because the container’s filesystem is ephemeral.

---

## 3. Attach Persistent Storage

### **3.1. Create a PVC**
Create `nginx-pvc.yaml`:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nginx-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```
Apply it:
```bash
kubectl apply -f nginx-pvc.yaml
```

### **3.2. Modify Deployment to Use PVC**
Update `nginx-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
        volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: nginx-storage
      volumes:
      - name: nginx-storage
        persistentVolumeClaim:
          claimName: nginx-pvc
```
Apply the updated deployment:
```bash
kubectl apply -f nginx-deployment.yaml
```

---

## 4. Verify File Persistence

### **4.1. Create a File Again**
Exec into the pod:
```bash
kubectl exec -it <nginx-pod-name> -- /bin/sh
```

Create a file inside the PVC-mounted directory:
```sh
echo "hello, this is <your-name>" > /usr/share/nginx/html/hello.txt
```
Exit the pod and verify:
```bash
curl localhost/hello.txt
```

### **4.2. Delete the Pod and Check File Persistence**
```bash
kubectl delete pod <nginx-pod-name>
```
Wait for the new pod to start, then verify the file exists:
```bash
kubectl exec -it <new-nginx-pod-name> -- ls /usr/share/nginx/html/
```
**Observation:** The file still exists because it is stored in the **PVC**.


---

**Congratulations!** You have successfully configured storage for an NGINX deployment in Kubernetes. 🎉

