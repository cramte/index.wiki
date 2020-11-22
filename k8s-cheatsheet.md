# kubectl useful commands

https://v1-16.docs.kubernetes.io/docs/reference/kubectl/conventions/

`kubectl get all`

`kubectl get all --all-namespaces`

`kubectl -n namespace get pods`

`kubectl get pods -o wide`

`kubectl scale --replicas 5 replicaset new-replica-set`

`kubectl create service`

`kubectl expose`: creates service

`kubectl get pods --selector somelabel=somevalue,otherlabel=othervalue`: lists only pods matching a label

# kubectl run
`kubectl run --generator=run-pod/v1 nginx --image=nginx --dry-run -o yaml`

`kubectl run --generator=deployment/v1beta1 nginx --image=nginx --dry-run --replicas=4 -o yaml`

### JSONPath
Pod names separated with newlines:
`kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}'`

# Pods

## Initcontainers

Are run sequentially at the start of the pod and every such container has to finish successfully (exit 0), or the whole pod is restarted.

```
apiVersion: v1
kind: Pod
metadata: ...
spec:
  containers:
  - name: myapp-container ...
  initContainers:
  - name: init-myservice
    image: busybox
    command: ['sh', '-c', 'git clone foo']
```

## post start hook
## liveness probe
## readiness probe
## pre stop hook

## initContainers

https://kubernetes.io/docs/concepts/workloads/pods/init-containers/

# Deployments



# ReplicaSets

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

# DaemonSets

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

# Services

Types:
* ClusterIP: internal cluster virtual IP
* NodePort: exposed on the same port on all cluster nodes

Params:
* Port: this port can be used by other pods in the cluster to reach the service
* targetPort: this is the actual port the app is listening on
* nodePort: (if svc type is NodePort) the port bound on nodes, accessible to external clients


`NodePort`:
```
apiVersion: v1
kind: Service
metadata:
  name: mysql
  labels:
    name: mysql
spec:
  type: NodePort
  ports:
    - port: 3036
      targetPort: 3306
      nodePort: 30036
      name: http
  selector:
    name: mysql
```

# Ingress

## Defining `Ingress` object

```
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: simple-fanout-example
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: foo.bar.com
    http:
      paths:
      - path: /foo
        backend:
          serviceName: service1
          servicePort: 4200
      - path: /bar
        backend:
          serviceName: service2
          servicePort: 8080
```

## Ingress controller installation

Create namespace, create role and clusterRole, create serviceAccount and match them using rolebindings.

```
kubectl create namespace ingress-space
kubectl create configmap nginx-configuration --namespace ingress-space
kubectl create serviceaccount ingress-serviceaccount --namespace ingress-space

```

Create ingress `Deployment`:
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ingress-controller
  namespace: ingress-space
spec:
  replicas: 1
  selector:
    matchLabels:
      name: nginx-ingress
  template:
    metadata:
      labels:
        name: nginx-ingress
    spec:
      serviceAccountName: ingress-serviceaccount
      containers:
        - name: nginx-ingress-controller
          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.21.0
          args:
            - /nginx-ingress-controller
            - --configmap=$(POD_NAMESPACE)/nginx-configuration
            - --default-backend-service=app-space/default-http-backend
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
          ports:
            - name: http
              containerPort: 80
            - name: https
              containerPort: 443
```

Create ingress `Service`:
```
apiVersion: v1
kind: Service
metadata:
  name: ingress
  labels:
    name: ingress
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
      name: http
  selector:
    name: nginx-ingress
```

## Multiple ingress controllers

Matching Ingress objects to ingress controllers is done via `kubernetes.io/ingress.class` annotation: https://kubernetes.github.io/ingress-nginx/user-guide/multiple-ingress/

# Namespaces

`kubectl create namespace app-space`

# DNS

Internal cluster DNS entries, namespace-scoped: `<service-name>.<namespace>.svc.cluster.local`

Pod addresses:
`<ip, dash-separated>.<namespace>.pod.cluster-local`

# Scheduling

Scheduler service runs as pod on the controller node.

There can be multiple schedulers running in a cluster. An example is to run a second instance of the default scheduler with a different `--scheduler-name` argument.

Specifying the scheduler in pod definition:
```
spec:
  containers: [...]
  schedulerName: my-scheduler
```
Scheduler logs can be viewed by printing the scheduler pod logs 
Scheduling events can be viewed with `kubectl get events`.

## Manual scheduling

Target node can be specified during Pod creation:
```
spec:
  nodeName: node01
```
This can be set only at creation, changes made using `kubectl edit` will result in errors. To change the Pod node assignment during runtime, you need to create a Binding object. This is not supported by `kubectl`, so you need to use raw REST calls:
```
binding.json:
{
   "apiVersion":"v1",
   "kind":"Binding",
   "metadata": {
      "name":"nginx"
   },
   "target": {
      "apiVersion":"v1",
      "kind":"Node",
      "name":"node1"
   }
}

curl -X POST http://127.0.0.1:8080/api/v1/namespaces/default/pods/nginx/binding \
  -H "Content-Type: application/json" \
  -d @binding.json

```

# Nodes

`kubectl label node01 color=blue`

# Taints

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

Remove taint: `kubectl taint node node01 taintkey-`

# Affinity

In Pod spec:
```
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: kubernetes.io/e2e-az-name
            operator: In
            values:
            - e2e-az1
            - e2e-az2
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: another-node-label-key
            operator: Exists
            values:
            - another-node-label-value
```

# Static pods

Managed by kubectl from manifest files on disk. Mirror objects created in kube-api.

Pods names end with `-master`.

# Multi container pods
3 patterns: sidecar, ambassador and adapter



# Node maintenance

`kubectl drain <node>` removes all pods from the node, starts them elsewhere and makes the node unschedulable (cordons)

`kubectl cordon <node>` makes the node unschedulable, but does not evict already running pods from it

`kubectl uncordon <node>` reverts the cordon mode

# k8s versions and upgrades

Kube-apiserver has to be the component with the highest k8s version in the cluster.
The upgrade procedure is to upgrade the apiserver first and then the rest of the components (in terms of nodes: the master first and then the workers). K8s project supports 3 latest minor versions.

# Security

Authn
 * Files:
  *  Username+token
  * Username+password
 * Client cert
 * External (LDAP)
 * Service accounts

Authz
 * RBAC
 * Attribute-BAC (ABAC)
 * Node authz
 * webhook mode

Users are not managed by k8s, but by external providers. Service accounts are managed by k8s API. 

`--basic-auth-file`: apiserver param, points to CSV with users and passwords