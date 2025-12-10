## Exercise 7: Deploy REST API & Dependent Services on Kubernetes

##  Objective
Deploy the **Student REST API**, its **database**, and dependent services (**Vault**, **External Secrets Operator**) on the 3-node Kubernetes cluster created in Exercise 6.

This includes:
- Kubernetes manifests for application, database, Vault, ESO 
- Init container for DB migrations 
- ConfigMaps + ExternalSecret for configuration 
- Secret injection through Vault → ESO → Kubernetes Secret 
- Node scheduling using labels 
- API exposed through a Kubernetes Service 
- All API endpoints returning **200 OK** in Postman 

---

## 1. Start the 3-Node Kubernetes Cluster
```bash
minikube start -p branch-k8s --nodes=3 --driver=docker
```

Apply node labels:
```bash
kubectl label node branch-k8s       type=application --overwrite
kubectl label node branch-k8s-m02   type=database --overwrite
kubectl label node branch-k8s-m03   type=dependent_services --overwrite
```

---

##  2. Apply Namespaces
```bash
kubectl apply -f k8s/namespaces.yaml
kubectl get ns
```

---

##  3. Deploy Vault (dev mode)
```bash
kubectl apply -f k8s/vault/vault.yaml
kubectl get pods -n vault
```

Port-forward Vault:
```bash
kubectl port-forward -n vault svc/vault 8200:8200
export VAULT_ADDR=http://127.0.0.1:8200
export VAULT_TOKEN=root
```

Store DB credentials in Vault:
```bash
vault kv put secret/student-api-db \
  username="student_user" \
  password="student_password" \
  database="student_db" \
  host="student-db.student-api.svc.cluster.local"
```

---

##  4. Install External Secrets Operator (ESO)
```bash
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

helm install external-secrets external-secrets/external-secrets \
  -n external-secrets \
  --set installCRDs=true
```

Apply ESO configuration:
```bash
kubectl apply -f k8s/external-secrets/external-secrets.yaml
kubectl get secrets -n student-api
```

Expected → `db-credentials` is created automatically.

---

##  5. Deploy Database
```bash
kubectl apply -f k8s/db/database.yaml
kubectl get pods -n student-api -o wide
```

Database should run on the node labeled:
```
type=database
```

---

## 6. Deploy Application (with Init Container)
```bash
kubectl apply -f k8s/app/application.yaml
kubectl get pods -n student-api -o wide
```

What happens:
- Init container runs DB migrations 
- App container starts after migrations succeed 
- App runs on the `type=application` node 

---

##  7. Access the REST API
Get the service URL:
```bash
minikube service student-api-service -n student-api --url
```

Use the URL in Postman to test endpoints:
- `GET /students`
- `POST /students`
- `GET /students/{id}`

Expected → **200 OK**

---

##  Milestone Completed
This deployment demonstrates:
- Secure secret handling with Vault → ESO 
- Automated DB initialization using init containers 
- Proper node scheduling for app, DB, and dependent services 
- Fully functional Student API exposed through Kubernetes Service 

All components of the stack are successfully deployed on Kubernetes.
