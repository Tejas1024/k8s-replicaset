# 1_replicaset_scenarios.md

# 🧩 ReplicaSet Scenarios

A ReplicaSet keeps the desired number of Pod replicas running—replacing any failed or deleted Pods automatically.

---

## 🧠 Scenario 1: Desired State = Current State
Desired State: 3 Pods  
Current State: 3 Pods ✅  
`p1   p2   p3`  
If Pod p3 crashes or is deleted, ReplicaSet detects only 2 are running and creates a new Pod (p4):
Result:  
`p1   p2   p4`

---

## 🧠 Scenario 2: Scaling Up and Down

### Scale Up
- Increase desired Pod count to handle more traffic.
- Example: Set to 5, RS creates 2 more Pods:  
  `p1   p2   p3   p4   p5`

### Scale Down
- Reduce Pod count to save resources.
- Example: Set to 2, RS deletes extra Pods:  
  `p1   p2`

---

## How Does ReplicaSet Know Which Pods to Manage?
- **Labels:** Key-value pairs on objects (e.g. app: frontend, env: prod)
- **Selectors:** Queries to choose Pods based on labels

Example:
metadata:
labels:
app: frontend
env: production

text
Other objects like Services or ReplicaSets target these Pods using their labels.

---

## Selector Types

| Type                 | Description                  | YAML Example                    |
|----------------------|-----------------------------|----------------------------------|
| Equality-based       | Exact match (key = value)   | app: frontend                   |
| Set-based            | In/NotIn/Exists/DoesNotExist| app in (frontend, backend)      |

---

**In summary:**  
- ReplicaSet manages Pods based on labels and selectors.
- Scaling up/down is as simple as changing the desired replica count.