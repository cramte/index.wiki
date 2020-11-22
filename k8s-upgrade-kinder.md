- Prerequisites
  - build toolbox image
  - bootstrap and test k8s cluster using kinder
- See what happens
  - intro: the plan
  - build upgrade image variant (15 to 16)
  - bootstrap v1.15 cluster using kinder
  - deploy some old api releases (2) using helm
  - upgrade cluster to v1.16
  - helm status and upgrade throw `no matches for kind "Deployment" in version "apps/v1beta1"`
- possible fixes
  - you can delete and recreate everything before the upgrade
    - 
  - you are already after the upgrade, but you don't need the helm release history
    - delete configmaps
    - `install --replace` twice
    - delete failed configmap
    - everything is working
  - you are already after the upgrade and you want to retain the helm release history


```
sudo docker run --rm -ti -v /usr/bin/docker:/usr/bin/docker -v /var/run/docker.sock:/var/run/docker.sock -v /tmp:/tmp kinder-cmd
```


```
kinder build node-image-variant --base-image kindest/node:v1.15.7 --image kindest/node:v15.to.16     --with-upgrade-artifacts v1.16.4 --loglevel trace
```

```
$ kinder create cluster --image kindest/node:v15.to.16 --control-plane-nodes 1 --worker-nodes 1
kinder do kubeadm-init
```

https://github.com/helm/helm/issues/6969