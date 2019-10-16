### kubectl useful commands
`kubectl get all`

`kubectl get all --all-namespaces`

`kubectl -n namespace get pods`

`kubectl get pods -o wide`

### kubectl run
`kubectl run --generator=run-pod/v1 nginx --image=nginx --dry-run -o yaml`

`kubectl run --generator=deployment/v1beta1 nginx --image=nginx --dry-run --replicas=4 -o yaml`

### Pods

### Deployments

### ReplicaSets
```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-daemonset
spec:
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: frontend
          image: nginx
```

### DaemonSets
```
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: my-daemonset
spec:
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: frontend
          image: nginx
```

### Scheduling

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

### Static pods
Managed by kubectl from manifest files on disk. Mirror objects created in kube-api.

Pods names end with `-master`.