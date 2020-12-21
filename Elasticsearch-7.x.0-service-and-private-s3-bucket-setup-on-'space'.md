### 1. Create ES 7.x.0 service instance (~15 minutes)
`cf create-service aws-elasticsearch <service_plan_name> <fec_instance_name>`
<br />on prod: `cf create-service aws-elasticsearch  es-medium fec-api-elasticsearch`
<br />on stage: `cf create-service aws-elasticsearch  es-medium fec-api-elasticsearch`
<br />on dev: `cf create-service aws-elasticsearch  es-dev fec-api-elasticsearch`
<br />
### 2. Setup private S3 bucket (one time setup)
Ref: [https://cloud.gov/docs/services/aws-elasticsearch/#managing-backups](https://cloud.gov/docs/services/aws-elasticsearch/#managing-backups)
1) Create private s3 bucket (It will store the ES snapshot files)
<br />`cf create-service s3 basic <s3_bucket_instance_name>`
<br />ex:  `cf create-service s3 basic fec-s3-snapshot`
<br /><br />
2) Get S3 bucket name
<br />a)Create a service key to access S3 credentials 
<br />`cf create-service-key <service_instance_name> <service_key_name>`
<br />ex:  `cf create-service-key fec-s3-snapshot fec-s3-snapshot-key`
<br /><br />b)Get s3 credentials
<br />`cf service-key <service_instance_name> <service_key_name>`
<br />ex:  `cf service-key fec-s3-snapshot fec-s3-snapshot-key`
<br /><br />c)Install jq(Lightweight command-line JSON processor) to get s3 bucket name (keep in same terminal)
<br />`brew list`
<br />`brew install jq`
<br /><br />`s3_credentials=$(cf service-key fec-s3-snapshot fec-s3-snapshot-key | tail -n +3)`
<br />check env s3_credentials value: `echo "${s3_credentials}"`
<br /><br />`s3_bucket=$(echo "${s3_credentials}" | jq -r '.bucket')`
<br />check env s3_bucket value: `echo "${s3_bucket}"`
<br /><br />d)Connect to new S3 bucket :
<br /> `aws configure` and enter the bucket creds 
<br /> Create a **cors.json** on local and copy below rules into **cors.json**. Upload the CORS policy to private s3 bucket.
<br />`{"CORSRules": [`
<br />    `{`
<br />      `"AllowedOrigins": ["*"],`
<br />      `"AllowedHeaders": ["*"],`
<br />      `"AllowedMethods": ["HEAD", "GET"],`
<br />      `"ExposeHeaders": ["ETag"]`
<br />    `}`
<br />  `]`
<br />`}`
<br /><br />upload to s3 bucket on space
<br />['dev' space]:
<br /> `aws s3 ls s3://cg-55a0b774-46d0-41ca-bdbd-39c931854856/`
<br />`aws s3api put-bucket-cors --bucket cg-55a0b774-46d0-41ca-bdbd-39c931854856 --cors-configuration file://cors.json --profile s3-dev-snapshot`
<br /><br />['stage' space]:
<br /> `aws s3 ls s3://cg-52c16ed3-879b-4163-951a-50b1c8b79f8b/`
<br />`aws s3api put-bucket-cors --bucket cg-52c16ed3-879b-4163-951a-50b1c8b79f8b --cors-configuration file://cors.json --profile s3-stage-snapshot`
<br /><br />['feature' space]:
<br /> `aws s3 ls s3://cg-1a47b3a6-7351-4414-9ad8-cbe8a8949569/`
<br />`aws s3api put-bucket-cors --bucket cg-1a47b3a6-7351-4414-9ad8-cbe8a8949569 --cors-configuration file://cors.json --profile s3-feature-snapshot`
<br /><br />['prod' space]:
<br /> `aws s3 ls s3://cg-a779d3fe-b4a5-4f36-ac11-704d858e0032/`
<br /> `aws s3api put-bucket-cors --bucket cg-a779d3fe-b4a5-4f36-ac11-704d858e0032 --cors-configuration file://cors.json --profile s3-prod-snapshot`
### 3. Bind private S3 bucket to ES7 service and get snapshotRoleARN
1) Assign the new s3 bucket to Elasticsearch instance (keep in the same terminal)
<br />a)run: `export s3_bucket=<bucket_name>`
<br /> on dev: `export s3_bucket=cg-55a0b774-46d0-41ca-bdbd-39c931854856`
<br /> on stage: `export s3_bucket=cg-52c16ed3-879b-4163-951a-50b1c8b79f8b`
<br /> on prod: `export s3_bucket=cg-a779d3fe-b4a5-4f36-ac11-704d858e0032`
<br /> on feature: `export s3_bucket=cg-1a47b3a6-7351-4414-9ad8-cbe8a8949569`
<br /><br />b)run: `cf create-service-key <fec_es_instance_name> <fec_es_instance_name_key> -c '{"bucket":"${s3_bucket}"}'`
<br />ex: `cf create-service-key fec-api-elasticsearch fec-api-elasticsearch-key -c '{"bucket":"${s3_bucket}"}'`
<br /><br />
2) Get service key for fec es instance
<br />`cf service-key <fec_es_instance_name> <fec_es_instance_name_key>`
<br />ex: `cf service-key fec-api-elasticsearch fec-api-elasticsearch-key`
<br /><br />
3) Get Elasticsearch service **snapshotRoleARN** from step (2)
<br /><br />
4) Add/Update 'ES_SNAPSHOT_ROLE_ARN' env variable on <space>
<br />follow this instruction: [Switch out cf environment variables](https://github.com/fecgov/openFEC/wiki/Switch-out-cf-environment-variables)
### 4. Create repository and test snapshot, restore
follow this:[Elasticsearch 7.x.0 management instruction](https://github.com/fecgov/openFEC/wiki/Elasticsearch-7.x.0-management-instruction)
### 5. How to put back ES56 service
1) Re-name s3 service
<br />`cf rename-service <org_instance_name> <new_instance_name>`
<br />ex(maybe need type commend manually):
<br />`cf rename-service fec-s3-api fec-s3-dev`
<br /><br />
2) Rebuild the latest api to circleci
<br />this will bind-service api, celery-beat, celery-worker to fec-api-search56
<br /><br />
3) unbind app from ES74 (manually)
<br />`cf unbind-service api <fec_es_instance_name>`
<br />ex: `cf unbind-service api fec-api-elasticsearch`
<br />ex: `cf unbind-service celery-beat fec-api-elasticsearch`
<br />ex: `cf unbind-service celery-worker fec-api-elasticsearch`
<br /><br />
4) Delete ES7 service
<br />Check service key: `cf service-keys <fec_es_instance_name>`
<br />ex: `cf service-keys fec-api-elasticsearch
<br />`cf delete-service-key <fec_es_instance_name> <fec_es_instance_key>`
<br />ex: `cf delete-service-key fec-api-elasticsearch fec-api-elasticsearch-key`
<br />ex: `cf delete-service fec-api-elasticsearch`