**Welcome to the ps-cfk wiki!**

The intent of this repository is to serve as a Confluent PS re-usable asset for CFK enablement. The meat/bones of this project is to deploy a secure/rbac-enabled/obersability-capable CFK cluster across 4 respective environments (`dev`, `test`, `qa`, `prod`). 

`ps-cfk` relies heavily on [kustomize.io](https://kustomize.io). The `-infra` / `-app` directories have been set up to use a `environment->overlay->base` strategy that works well with the k8-native tool. 


* Using this directory structure, we are able to modularize manifests into smaller chunks (artifacts / modules) in the `bases` directory and reuse these chunks across all environments.
* We define areas that require change (or `patching`) in the `overlays` directory (for ex. CFK-dependency endpoints).
* The `environments` directory ties/builds all desired manifests (specified in respective `kustomization.yml`) together into one yaml manifest output 


Use the `environments` directory to manage new deployments (like deploying applications) aimed at a particular environment, or for testing new changes with `patches` before they're confirmed into an `overlay` module. 


