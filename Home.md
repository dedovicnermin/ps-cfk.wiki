**Welcome to the ps-cfk wiki!**

The intent of this repository is to serve as a Confluent PS re-usable asset for CFK enablement. The meat/bones of this project is to deploy a secure/rbac-enabled/obersability-capable CFK cluster across 4 respective environments (`dev`, `test`, `qa`, `prod`). 

`ps-cfk` relies heavily on [kustomize.io](https://kustomize.io). The `-infra` / `-app` directories have been set up to use a `environment->overlay->base` strategy that works well with the k8-native tool. 


* Using this directory structure, we are able to modularize manifests into smaller chunks (artifacts / modules) in the `bases` directory and reuse these chunks across all environments.
* We define areas that require change (or `patching`) in the `overlays` directory (for ex. CFK-dependency endpoints).
* The `environments` directory ties/builds all desired manifests (specified in respective `kustomization.yml`) together into one yaml manifest output 


Use the `environments` directory to manage new deployments (like deploying applications) aimed at a particular environment, or for testing new changes with `patches` before they're confirmed into an `overlay` module. 

## Features
1. Terraform
    1. Configurable GKE cluster
    2. Configurable EKS cluster (TBD)
2. CFK
    1. Security
        1. Authentication
            1. Internal MTLS
            2. External SASL_SSL/PLAIN 
            3. Restful-components: Basic 
        2. Authorization
            1. `ConfluentServerAuthorizer` (RBAC / ACLs)
        3. TLS
            1. HTTPs  (Restful endpoints)
            2. Per-component and per-client certs/keystore/truststore (self-signed) with 5-year expiry
            3. SANs config allows TLS resources to be used across all environments 
    2. Observability Options
        1. Prometheus/Grafana
        2. Datadog
        3. None
    3. Network / Connectivity
        1. 4 LB's deployed per `ps-cfk-infra` environment (3 broker / 1 broker bootstrap)
        2. 1 LB deployed with operator (ingress-nginx) enabling restful cfk-component external access

