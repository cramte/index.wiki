### kubectl useful commands

`kubectl get all`

`kubectl -n namespace get pods`

`kubectl get pods -o wide`

### Pods

### Deployments

### ReplicaSets

### DaemonSets

### Taints

`kubectl taint node node01 taintkey=taintvalue:effect`

Effects:
 * `NoSchedule`: new pods won't be scheduled here if they're not tolerant. Existing pods won't be evicted, even if they are intolerant
 * `NoExecute`: new pods won't be scheduled and existing pods will be evicted

```
spec:
  containers:
  tolerations:
    - key: taintkey
      operator: Equal
      value: taintvalue
      effect: effect
```

### Affinity
