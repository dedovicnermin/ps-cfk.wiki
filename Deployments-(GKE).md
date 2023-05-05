> NOTE: `ps-cfk-infra/environments/rbac_ingress_initial/...`  only needs to be applied once. If one decides to take down a cfk-infra environment and deploy a different one, do not destroy resources created from this prereq module. 


# dev (env)




## with_prometheus

```
cd ps-cfk-infra
kustomize build --enable-helm environments/rbac_ingress_init/with_observability/prometheus | kubectl create -f -
kustomize build environments/gke/0_dev/with_prometheus/ | kubectl apply -f -
cd ../ps-cfk-app
kustomize build environments/0_dev/cfrbs | kubectl apply -f -
```

## with_datadog


```
...in_progess...
```


## without_observability


```
...in_progess...
```



# test (env)

## with_prometheus

```
cd ps-cfk-infra
kustomize build --enable-helm environments/rbac_ingress_init/with_observability/prometheus | kubectl create -f -
kustomize build environments/gke/1_test/with_prometheus/ | kubectl apply -f -
cd ../ps-cfk-app
kustomize build environments/1_test/cfrbs | kubectl apply -f -
```

## with_datadog


```
...in_progess...
```



## without_observability


```
...in_progess...
```



# qa (env)

## with_prometheus

```
cd ps-cfk-infra
kustomize build --enable-helm environments/rbac_ingress_init/with_observability/prometheus | kubectl create -f -
kustomize build environments/gke/2_qa/with_prometheus/ | kubectl apply -f -
cd ../ps-cfk-app
kustomize build environments/2_qa/cfrbs | kubectl apply -f -
```



## with_datadog


```
...in_progess...
```



## without_observability


```
...in_progess...
```



# prod (env)

## with_prometheus


```
cd ps-cfk-infra
kustomize build --enable-helm environments/rbac_ingress_init/with_observability/prometheus | kubectl create -f -
kustomize build environments/gke/3_prod/with_prometheus/ | kubectl apply -f -
cd ../ps-cfk-app
kustomize build environments/3_prod/cfrbs | kubectl apply -f -
```



## with_datadog


```
...in_progess...
```


## without_observability


```
...in_progess...
```

