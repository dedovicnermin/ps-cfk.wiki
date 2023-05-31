# Overview 

1. deploy Oracle 19.3.0 with setup/startup init scripts inspired by [kafka-docker-playground](https://github.com/vdesabou/kafka-docker-playground). 
2. deploy CDC Source connector 
3. deploy sql datagen pod and script taken from [kafka-docker-playground:oracle_datagen](https://github.com/vdesabou/kafka-docker-playground/tree/master/connect/connect-cdc-oracle19-source/oracle-datagen)

## Deploy Oracle 19.3.0

### terraform update 
To deploy the database infra, bump `node_count_ora` in `terraform.tfvars` to `1`




### Build and Apply : Oracle19 K8 Deployment 

```
cd ps-cfk-infra
kustomize build bases/00_external/oracle19c | kubectl apply -f -
```

> NOTE: [oracle-startup-scripts.yml](https://github.com/dedovicnermin/ps-cfk/blob/master/ps-cfk-infra/bases/00_external/oracle19c/ora-startup-scripts-pdb-table/oracle-startup-scripts.yml) contains the scripts that will be run (ordered by prefix) after database setup is complete (this can take a while / around 15-20 min). To extend, ensure this manifest and potentially  [oracle-setup-scripts.yml](https://github.com/dedovicnermin/ps-cfk/blob/master/ps-cfk-infra/bases/00_external/oracle19c/ora-setup-scripts-pdb-table/oracle-setup-scripts.yml) are updated to reflect respective changes. 

### validation

1. Modify the following to reflect the UID of oracle19 deployment-pod : `kubectl exec -it oracle19-<> -n oracle -- sh`
2. Open session with database via sqlplus: `sqlplus C\#\#MYUSER/mypassword@//localhost:1521/ORCLPDB1`
3. List subset of tables owned by user : `select table_name from all_tables where owner='C##MYUSER';`
```
TABLE_NAME
--------------------------------------------------------------------------------
CUSTOMERS
REGIONS
COUNTRIES
```

> NOTE: port-forward deployment to 1521 and access oracle DB via driver. ex. using DataGrip for IDE-based verification 


## Build and Deploy CDC Connector (key/value avro converter (akv))

```
cd ps-cfk-app
kustomize build environments/0_dev/connectors/oracle_cdc/avro_keyvalue/ | kubectl apply -f -
<<  connector.platform.confluent.io/oracdc-akv001 created
```

### validate 
`kubectl get connector -n dev`


## Deploy and Run sql datagen
1. `cd ps-cfk-infra/bases/00_external/oracle19c/oracle_datagen`
2. `kubectl apply -f datagen.yml`
3. `k exec datagen -n oracle -- java -jar sqldatagen.jar --host oracle-svc --username C##MYUSER --password mypassword --sidOrServerName service_name --sidOrServerNameVal ORCLPDB1 --maxPoolSize 10 --durationTimeMin 5`

4. A lot of data gets generated / piped into the DB. `ctrl-c` out when appropriate. 



