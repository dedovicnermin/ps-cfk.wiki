# PSCFK - local k8s cluster

- with local prometheus/grafana 
- restricted to dev/test env (**todo** - test env.) 

## Requirements
1. docker (tested with 6cpu/12Gb mem)
2. kind cli ([details](https://kind.sigs.k8s.io/))

## Deployment Procedure

### 1. deploy k8 cluster
```
cd ps-cfk-tf/kind
kind create cluster --name pscfk --config kind-config.yml
./taint.sh
```
 

### 2. deploy external services / cfk-operator

```
cd ../../ps-cfk-infra
kustomize build --enable-helm environments/rbac_ingress_init/with_observability/prometheus/local | kubectl create -f -
```


### 3. deploy CP
```
kustomize build environments/local/0_dev/with_prometheus | kubectl apply -f -
```

# KPOD - workshop alternative

## Background
- KPOD was created to replicate a jumpbox with internal network access
- Scripts interacting with CFK ecosystem external to the k8 cluster have been converted for internal connectivity 
- Image prepacked with useful CLI tools like `kcctl / jq / kafka-* / vim`

> NOTE: KPOD has only been tested when PSCFK `0_dev` environment deployed. `1_test` environment support will be included in near future (**TODO**). No plans for including `2_qa`/ `3_prod` environment support.

## Usage

### Deploy
```
# deploy kpod in dev namespace
kubectl apply -f ps-cfk-app/workshop/kpod.yml
```

### Access / running scripts
```
kubectl exec -it kpod -n dev -- zsh
cd workshop/nermin
./../scripts/listtopics.sh dev
```

> NOTE: once in `/home/pscfk/workshop/nermin`, format to run script : `./../scripts/<script_or_path_to_script> dev <arg2> <argN>` 


#### Example (copy/paste from kpod output)
- `kubectl exec -it kpod -n dev -- zsh` 
```
➜  ~ cd workshop

➜  workshop ls
nermin  scripts

➜  workshop cd nermin

➜  nermin ./../scripts/listtopics.sh dev


Picked up JAVA_TOOL_OPTIONS: -Dcom.sun.management.jmxremote.ssl=false  -Dcom.sun.management.jmxremote.authenticate=false  -Dcom.sun.management.jmxremote.port=7203  -Dcom.sun.management.jmxremote.rmi.port=7203  -Dcom.sun.management.jmxremote.host=0.0.0.0  -Djava.rmi.server.hostname=kpod  -javaagent:/home/pscfk/exporter/jmx_prometheus_javaagent.jar=7778:/home/pscfk/exporter/kafka_client.yml
__consumer_offsets
__transaction_state
_confluent-command
_confluent-ksql-dev.ksql__command_topic
_confluent-metadata-auth
_confluent-metrics
_confluent-telemetry-metrics
_exporter_configs
_exporter_states
_schemas_sr_dev
confluent-audit-log-events
dev.connect-configs
dev.connect-offsets
dev.connect-status
dev.ksql_ksql_processing_log
```

# Port-forwarding

## Prometheus 
- To view prometheus UI on local web browser (http://localhost:9090)
```
kubectl port-forward deploy/prometheus-server -n monitoring 9090:9090
```


## Grafana
- To view grafana UI on local web browser (http://localhost:3000)
```
kubectl port-forward deploy/grafana -n monitoring 3000:3000
```

## C3
- To view C3 UI on local web browser (http://localhost:9021)
```
kubectl confluent dashboard c3 -n dev
```