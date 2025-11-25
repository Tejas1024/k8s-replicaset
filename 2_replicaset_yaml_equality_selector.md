# 2_replicaset_yaml_equality_selector.md

# 🧠 ReplicaSet: YAML Example (Equality-Based Selector)

To keep Pods running and automatically replace failed ones, use a ReplicaSet with a matching label selector.

---

## Example YAML

Filename: replicaset.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
name: rsi
spec:
replicas: 3 # Number of Pods desired
selector:
matchLabels:
app: my-app # This must match the Pod's label
template:
metadata:
name: kattappa
labels:
app: my-app
spec:
containers:
- name: rajasankha
image: sanjutha17/static-app
ports:
- containerPort: 80

 

---

## Explanation Table

| Field            | Meaning                                               |
|------------------|------------------------------------------------------|
| apiVersion       | Uses apps/v1 for ReplicaSets                         |
| kind             | ReplicaSet is being created                          |
| metadata.name    | Name of the ReplicaSet                               |
| spec.replicas    | How many Pods to run                                 |
| selector         | How RS finds Pods to manage (matchLabels)            |
| template         | Pod "template" RS will use if it needs to make new   |
| metadata.labels  | Labels that the selector will match                  |
| containers       | Each Pod's container specs                           |
| image            | The Docker image to use                              |
| containerPort    | What port to expose inside container                 |

---

## Key Points
- `matchLabels` in selector must match labels inside template.
- If you change the label, the RS won't control/replace those Pods.
- Most ReplicaSets use equality-based selectors for simplicity.