# 4_replicaset_set_based_selector.md

# 🧩 Set-Based Selector in Kubernetes (ReplicaSet)

ReplicaSets can select Pods to manage using advanced label matching with `matchExpressions`.

---

## Main Operators in Set-Based Selectors

| Operator       | Purpose                                             | Example                               |
|----------------|-----------------------------------------------------|----------------------------------------|
| In             | Matches Pods with label in value list               | app In (frontend, backend)             |
| NotIn          | Matches Pods with label not in value list           | env NotIn (dev, test)                  |
| Exists         | Matches Pods if label key exists (any value)        | tier Exists                            |
| DoesNotExist   | Matches Pods with missing label key                 | demo DoesNotExist                      |

---

## Syntax

selector:
matchExpressions:
- key: <label-key>
operator: <In|NotIn|Exists|DoesNotExist>
values: # (Only for In/NotIn)
- value1
- value2

 

---

## Example Use Cases

- **In:** Only manage Pods where app is frontend or backend
- **NotIn:** Exclude Pods with env=dev or env=test
- **Exists:** Any Pod that has the key 'tier', value irrelevant
- **DoesNotExist:** Only Pods that do NOT have demo label

---

**Set-based selectors = advanced filtering of Pods for management/operations**