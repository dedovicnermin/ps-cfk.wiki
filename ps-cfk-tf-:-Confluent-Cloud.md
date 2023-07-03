# Overview
- Directory to be used in workflows involving migration/DR from CFK to Confluent Cloud
- How to use 
- Commands / Scripts

# When to use

`terraform apply -auto-approve` within an environment in `ps-cfk/ps-cfk-tf/cc/environments` when experimenting:
- Migration using `Replicator` + `SchemaExporter`
- DR using `Replicator` + `SchemaExporter`
- Migration using `ClusterLink` + `SchemaExporter`
- DR using `ClusterLink` + `SchemaExporter`

> NOTE: Limitation with CP->CCloud ClusterLinks - requires dedicated cluster (`2_qa` environment)

# How to use

- Create/Edit `ps-cfk/ps-cfk-tf/cc/environments/*/terraform.tfvars` with the appropriate values. For example:

## For Dedicated (2_qa/terraform.tfvars)
```
environment_display_name = "qa-pscfk"
kafka_cluster_display_name = "qa-pscfk-kafka-cluster"
kafka_cluster_availability = "SINGLE_ZONE"
kafka_cluster_cloud_provider = "AWS"
aws_region = "us-west-2"
kafka_cluster_cku = 1
access_key = "key-for-terraform-service-account"
secret_key = "secret-for-terraform-service-account"
```

## For Basic (0_dev/terraform.tfvars)
```
environment_display_name = "dev-pscfk"
kafka_cluster_display_name = "dev-pscfk-kafka-cluster"
kafka_cluster_availability = "SINGLE_ZONE"
kafka_cluster_cloud_provider = "AWS"
aws_region = "us-west-2"
access_key = "key-for-terraform-service-account"
secret_key = "secret-for-terraform-service-account"
```

## Once Modified...

- Within selected environment directory: `terraform init`


- Within selected environment directory: `terraform plan`


- Within selected environment directory: `terraform apply -auto-approve`


# Post TF 

## Output applicable config (helpful for migration/DR)
- Within selected environment directory

```
terraform output -json | jq -c ' . | {"id": .cluster_id.value, "bootstrap": .bootstrap_endpoint.value, "rest_ep": .rest_endpoint.value, "creds": .env_manager_creds.value, "sr_ep": .sr_rest_endpoint.value, "sr_creds":  .sr_em_creds.value}' | jq
```


## Configure Confluent CLI Context

- Example assumes `2_qa` environment provisioned. Edit to appropriate environment name / replace `qa` with `dev`
```
confluent login

confluent environment use $(confluent environment list -o json | jq -c -r '.[] | select(.name | contains("qa")) | .id')

confluent kafka cluster use $(confluent kafka cluster list -o json | jq -c -r '.[] | .id')
```

## Generate `ccloud.properties`
- Within selected environment directory 
```
./generate_ccloud_config.sh <kafka_api_key> <kafka_api_secret> <sr_api_key> <sr_api_secret>
# ccloud.properties should now be present in working dir
```



## Promote mirrors (ClusterLink)
```
for mr in $(confluent kafka mirror list -o json | jq -r '.[].mirror_topic_name'); do confluent \
kafka mirror promote $mr --link cfkcl; done
```

## Failover mirrors (ClusterLink)
```
for mr in $(confluent kafka mirror list -o json | jq -r '.[].mirror_topic_name'); do confluent \
kafka mirror failover $mr --link cfkcl; done
```