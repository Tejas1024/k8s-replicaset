# 5_replicaset_set_based_full_demo.md

# 🧠 Full ReplicaSet Demo — Set-Based Selector

---

## YAML Example with Set-Based Selector

Filename: set-based.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
name: rs1
spec:
replicas: 5
selector:
matchExpressions:
- key: app
operator: In
values:
- frontend
- backend
template:
metadata:
name: dbpod
labels:
app: frontend
spec:
containers:
- name: nginx-container
image: nginx:latest
ports:
- containerPort: 80

text 

---

## How It Works:
- This ReplicaSet will manage all Pods with app=frontend or app=backend.
- Will always keep 5 pods running with those labels.

---

## Key kubectl Commands

| Command                                 | Description                                |
|------------------------------------------|--------------------------------------------|
| kubectl apply -f set-based.yaml          | Create RS and matching Pods                |
| kubectl get rs                           | See list of ReplicaSets                    |
| kubectl get pods                         | Check running Pod replicas                 |
| kubectl scale rs rs1 --replicas=3        | Scale RS down to 3                         |
| kubectl delete pod <name>                | Delete Pod, RS auto-replaces it            |
| kubectl delete rs rs1                    | Delete both ReplicaSet and Pods            |

---

## Summary Table of Operators

| Operator      | When It Matches                  | YAML Example                |
|---------------|----------------------------------|-----------------------------|
| In            | Value in a list                  | app In (frontend, backend)  |
| NotIn         | Value not in a list              | env NotIn (dev, test)       |
| Exists        | Label key exists (any value)     | app Exists                  |
| DoesNotExist  | Label key is missing             | demo DoesNotExist           |

---

**ReplicaSet with set-based selectors = Advanced Pod management & auto-scaling for groups of resources**