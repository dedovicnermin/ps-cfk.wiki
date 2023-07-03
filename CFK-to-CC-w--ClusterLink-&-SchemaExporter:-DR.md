# Overview
Demonstrate DR on CFK (src) and CC (dest). 

Demo : [here](https://youtube.com/live/MgbQrtMbmg8)

# Prerequisites 
1. PSCFK infra deployed in DEV environment [(using these commands)](https://github.com/dedovicnermin/ps-cfk/wiki/Deployments-(GKE)#with_prometheus)
2. CCloud infra deployed without `migration.tf` [(details found here - follow instructions for dedicated cluster deployment)](https://github.com/dedovicnermin/ps-cfk/wiki/ps-cfk-tf-:-Confluent-Cloud#how-to-use)


# Deployment

## 1. Edit/Apply `migration.tf`
1. Navigate to `ps-cfk-tf/cc/environments/2_qa`
2. Execute `mv migration.tfbak migration.tf`
3. Edit `migration.tf` only within `confluent_cluster_link.cfkcl.source_kafka_cluster.id`. Use `kubectl get cfrb` to retrieve SRC clusterId
```
  source_kafka_cluster {
    id = "CHANGEME"
    bootstrap_endpoint = "mock:9092"
  }
```
4. `terraform apply -auto-approve`

### Validation 
```
confluent kafka link list

  Name  |     Source Cluster     | Destination Cluster | State  | Error | Error Message
--------+------------------------+---------------------+--------+-------+----------------
  cfkcl | value_used_in_step_#_3 |                     | ACTIVE |       |
```




## 2. Edit/Apply `ps-cfk-app/environments/0_dev/cfk_cc_clusterlink/step_0/kustomization.yml`

> NOTE: Use `terraform output` to assist with this step. 

1. Get CCloud endpoints / credentials. This must be done in `ps-cfk-tf/cc/environments/2_qa`
```
2_qa|master⚡ ⇒ terraform output -json | jq -c ' . | {"id": .cluster_id.value, "bootstrap": .bootstrap_endpoint.value, "rest_ep": .rest_endpoint.value, "creds": .env_manager_creds.value, "sr_ep": .sr_rest_endpoint.value, "sr_creds":  .sr_em_creds.value}' | jq | bat -
───────┬──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
       │ STDIN
───────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
   1   │ {
   2   │   "id": "lkc-3nwjyw",
   3   │   "bootstrap": "SASL_SSL://pkc-qvo1m.us-west-2.aws.confluent.cloud:9092",
   4   │   "rest_ep": "https://pkc-qvo1m.us-west-2.aws.confluent.cloud:443",
   5   │   "creds": "NGDARGEXO2Q6FF3I:JcvrZa63/uTYhUFouCzeCVp8fOgPlxP5B/9JAcVMeMTLhn+BvuWinWJslJe0jwXB",
   6   │   "sr_ep": "https://psrc-vn38j.us-east-2.aws.confluent.cloud",
   7   │   "sr_creds": "RHV23E5ZNOM6FUVF:mvNvmZhLJYufL18I7JPK0TKqKq2yTwL306Uv7IRwxxLOLO/klI5oCovSsPr9ZAow"
   8   │ }
───────┴────────────────────────────────────────────────────────────────────────────────────────────────────
```

2. Edit `ps-cfk-app/environments/0_dev/cfk_cc_clusterlink/step_0/kustomization.yml`
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: dev
resources:
  - ../../../../overlays/0_dev/cfk_cc_clusterlink

patches:
  - target:
      version: v1
      kind: Secret
      name: ccloud-jaasconfig
    patch: |-
      - op: replace
        path: /stringData/plain-jaas.conf
        value: |
          sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="NGDARGEXO2Q6FF3I" password="JcvrZa63/uTYhUFouCzeCVp8fOgPlxP5B/9JAcVMeMTLhn+BvuWinWJslJe0jwXB";
  - target:
      version: v1
      kind: Secret
      name: restclass-ccloud
    patch: |-
      - op: replace
        path: /stringData/basic.txt
        value: |
          username=NGDARGEXO2Q6FF3I
          password=JcvrZa63/uTYhUFouCzeCVp8fOgPlxP5B/9JAcVMeMTLhn+BvuWinWJslJe0jwXB

  - target:
      version: v1
      kind: Secret
      name: ccloud-sr-creds
    patch: |- 
      - op: replace
        path: /stringData/basic.txt
        value: |
          username=RHV23E5ZNOM6FUVF
          password=mvNvmZhLJYufL18I7JPK0TKqKq2yTwL306Uv7IRwxxLOLO/klI5oCovSsPr9ZAow
  - target:
      version: v1beta1
      group: platform.confluent.io
      kind: KafkaRestClass
      name: krc-cloud
    patch: |-
      - op: replace
        path: /spec/kafkaRest/endpoint
        value: https://pkc-qvo1m.us-west-2.aws.confluent.cloud:443
      - op: replace
        path: /spec/kafkaRest/kafkaClusterID
        value: lkc-3nmjyw
```


3. Apply `step_0`
```
# in ps-cfk-app
kustomize build environments/0_dev/cfk_cc_clusterlink/step_0 | kubectl apply -f -
```


## 3. Edit/Apply `ps-cfk-app/environments/0_dev/cfk_cc_clusterlink/step_1/kustomization.yml`
 
1. Edit `ps-cfk-app/environments/0_dev/cfk_cc_clusterlink/step_1/kustomization.yml`
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: dev
resources:
  - ../../../../overlays/0_dev/cfk_cc_clusterlink/exporters
  - ../../../../overlays/0_dev/cfk_cc_clusterlink/links

patches:
  - target:
      group: platform.confluent.io
      version: v1beta1
      kind: SchemaExporter
    patch: |-
      - op: replace
        path: /spec/destinationCluster/schemaRegistryRest/endpoint
        value: https://psrc-vn38j.us-east-2.aws.confluent.cloud
  - target:
      group: platform.confluent.io
      version: v1beta1
      kind: ClusterLink
      name: cfkcl-src
    patch: |-
      - op: replace
        path: /spec/destinationKafkaCluster/clusterID
        value: lkc-3nwjyw
      - op: replace
        path: /spec/destinationKafkaCluster/bootstrapEndpoint
        value: pkc-qvo1m.us-west-2.aws.confluent.cloud:9092
```


2. Apply `step_1`
```
kustomize build environments/0_dev/cfk_cc_clusterlink/step_1 | kubectl apply -f -
```



## 4. Failing Over
```
for mr in $(confluent kafka mirror list -o json | jq -r '.[].mirror_topic_name'); do confluent \
kafka mirror failover $mr --link cfkcl; done
```


```
for mr in $(confluent kafka mirror list -o json | jq -r '.[].mirror_topic_name'); do confluent \
kafka mirror failover $mr --link cfkcl; done
    Mirror Topic Name   | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
------------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.campaign.finance |         0 |                    0 |                      737 |               |
    Mirror Topic Name    | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
-------------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.clickstream.codes |         0 |                    0 |                      685 |               |
     Mirror Topic Name    | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
--------------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.clickstream.events |         0 |                    0 |                      757 |               |
    Mirror Topic Name    | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
-------------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.clickstream.users |         0 |                    0 |                      721 |               |
  Mirror Topic Name | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
--------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.creditcards  |         0 |                    0 |                      120 |               |
        Mirror Topic Name       | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
--------------------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.field.mngnt.descriptions |         0 |                    0 |                     7297 |               |
      Mirror Topic Name      | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
-----------------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.field.mngnt.locations |         0 |                    0 |                      717 |               |
     Mirror Topic Name     | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
---------------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.field.mngnt.sensors |         0 |                    0 |                     7241 |               |
  Mirror Topic Name | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
--------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.products     |         0 |                    0 |                      122 |               |
  Mirror Topic Name | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
--------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.shoe.clicks  |         0 |                    0 |                      121 |               |
   Mirror Topic Name  | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
----------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.shoe.customers |         0 |                    0 |                      119 |               |
  Mirror Topic Name | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
--------------------+-----------+----------------------+--------------------------+---------------+-------------
  avro.shoe.orders  |         0 |                    0 |                      116 |               |
   Mirror Topic Name  | Partition | Partition Mirror Lag | Last Source Fetch Offset |         Error Message          | Error Code
----------------------+-----------+----------------------+--------------------------+--------------------------------+-------------
  leaderboard.players |        -1 |                   -1 |                       -1 | Topic 'leaderboard.players'    |        400
                      |           |                      |                          | has already stopped its mirror |
                      |           |                      |                          | from 'cfkcl'                   |
   Mirror Topic Name   | Partition | Partition Mirror Lag | Last Source Fetch Offset |         Error Message          | Error Code
-----------------------+-----------+----------------------+--------------------------+--------------------------------+-------------
  leaderboard.products |        -1 |                   -1 |                       -1 | Topic 'leaderboard.products'   |        400
                       |           |                      |                          | has already stopped its mirror |
                       |           |                      |                          | from 'cfkcl'                   |
    Mirror Topic Name    | Partition | Partition Mirror Lag | Last Source Fetch Offset |         Error Message          | Error Code
-------------------------+-----------+----------------------+--------------------------+--------------------------------+-------------
  leaderboard.scorecards |        -1 |                   -1 |                       -1 | Topic 'leaderboard.scorecards' |        400
                         |           |                      |                          | has already stopped its mirror |
                         |           |                      |                          | from 'cfkcl'                   |
  Mirror Topic Name  | Partition | Partition Mirror Lag | Last Source Fetch Offset | Error Message | Error Code
---------------------+-----------+----------------------+--------------------------+---------------+-------------
  leaderboard.scores |         0 |                    0 |                      725 |               |
  leaderboard.scores |         1 |                    0 |                      736 |               |
  leaderboard.scores |         2 |                    0 |                      702 |               |
  leaderboard.scores |         3 |                    0 |                      672 |               |
  leaderboard.scores |         4 |                    0 |                      821 |               |
```
