> NOTE: `ps-cfk-infra/environments/rbac_ingress_initial/...`  only needs to be applied once. If one decides to take down a cfk-infra environment and deploy a different one, do not destroy resources created from this prereq module. 


# dev (env)




## with_prometheus

```
cd ps-cfk-infra

alias k=kubectl

export PSCFK=/path/to/root/ps-cfk

date; kustomize build --enable-helm environments/rbac_ingress_init/with_observability/prometheus | k create -f -; sleep 120; kustomize build environments/gke/0_dev/with_prometheus/ | k apply -f -; sleep 60; kustomize build $PSCFK/ps-cfk-app/environments/0_dev/cfrbs | k apply -f -; ./output_hosts.sh dev gke;  date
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

alias k=kubectl

export PSCFK=/path/to/root/ps-cfk

date; kustomize build --enable-helm environments/rbac_ingress_init/with_observability/prometheus | k create -f -; sleep 120; kustomize build environments/gke/1_test/with_prometheus/ | k apply -f -; sleep 60; kustomize build $PSCFK/ps-cfk-app/environments/1_test/cfrbs | k apply -f -; ./output_hosts.sh test gke;  date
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

alias k=kubectl

export PSCFK=/path/to/root/ps-cfk

date; kustomize build --enable-helm environments/rbac_ingress_init/with_observability/prometheus | k create -f -; sleep 120; kustomize build environments/gke/2_qa/with_prometheus/ | k apply -f -; sleep 60; kustomize build $PSCFK/ps-cfk-app/environments/2_qa/cfrbs | k apply -f -; ./output_hosts.sh qa gke;  date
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

alias k=kubectl

export PSCFK=/path/to/root/ps-cfk

date; kustomize build --enable-helm environments/rbac_ingress_init/with_observability/prometheus | k create -f -; sleep 120; kustomize build environments/gke/3_prod/with_prometheus/ | k apply -f -; sleep 60; kustomize build $PSCFK/ps-cfk-app/environments/3_prod/cfrbs | k apply -f -; ./output_hosts.sh prod gke;  date
```



## with_datadog


```
...in_progess...
```


## without_observability


```
...in_progess...
```

