# 3_replicaset_basic_commands.md

# ⚙️ Basic ReplicaSet kubectl Commands

Control and observe ReplicaSets with these standard commands.

---

## Common kubectl commands:

| Command                                             | Description                                                  |
|-----------------------------------------------------|--------------------------------------------------------------|
| kubectl apply -f replicaset.yaml                    | Create RS and Pods from YAML                                 |
| kubectl get rs                                      | List all ReplicaSets                                         |
| kubectl describe rs <replicaset-name>               | See detailed status/events of a specific RS                  |
| kubectl scale rs <replicaset-name> --replicas=5     | Scale RS up/down (changes desired Pod count)                 |
| kubectl delete rs <replicaset-name> --cascade=orphan| Delete RS only; keeps Pods running                           |
| kubectl delete rs <replicaset-name>                 | Delete RS and all its Pods                                   |
| kubectl get pods                                    | Lists all Pods across current namespace                      |
| kubectl delete pod <pod-name>                       | Deletes one Pod; RS will recreate to maintain replica count  |

---

## Quick Understanding Table

| Operation                            | Command/Effect                           |
|---------------------------------------|------------------------------------------|
| Scale Up (to 5)                       | kubectl scale rs rsi --replicas=5        |
| Scale Down (to 2)                     | kubectl scale rs rsi --replicas=2        |
| Delete RS (keep Pods)                 | kubectl delete rs rsi --cascade=orphan   |
| Delete RS (delete Pods)               | kubectl delete rs rsi                    |
| Delete a specific Pod                 | kubectl delete pod rsi-xxxxx             |
