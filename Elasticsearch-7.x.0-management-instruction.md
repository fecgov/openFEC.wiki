### 1. **Index management**
1) Display all indices and aliases
<br />`cf run-task api --command "python cli.py display_index_alias" -m 2G --name display_index_alias`
<br /><br />
2) Create index 'xxxx_index' and two aliases ('xxxx_alias' and 'search_alias')
<br />ex1: `cf run-task api --command "python cli.py create_index case_index" -m 2G --name create_index_case`
<br /><br />ex2: `cf run-task api --command "python cli.py create_index ao_index" -m 2G --name create_index_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py create_index arch_mur_index" -m 2G --name create_index_arch_mur`
<br /><br />
3) Delete an index by one index
<br /> `cf run-task api --command "python cli.py delete_index <index_name>" -m 2G --name delete_index`
<br />ex1: `cf run-task api --command "python cli.py delete_index case_index" -m 2G --name delete_index_case`
<br /><br />ex2: `cf run-task api --command "python cli.py delete_index ao_index" -m 2G --name delete_index_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py delete_index arch_mur_index" -m 2G --name delete_index_arch_mur`
<br /><br />
4) Display mapping by one index
<br />ex1: `cf run-task api --command "python cli.py display_mapping case_index" -m 2G --name display_mapping_case`
<br /><br />ex2: `cf run-task api --command "python cli.py display_mapping ao_index" -m 2G --name display_mapping_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py display_mapping arch_mur_index" -m 2G --name display_mapping_arch_mur`
<br /><br />
### 2. **Initialize & Update mapping and load legal data by one index**
1) Initialize mapping and reload legal data by one index - when first time load legal data, run this command with downtime (2+ hours)
<br />ex1: `cf run-task api --command "python cli.py initialize_legal_data case_index" -m 4G --name initialize_legal_data_case`
<br /><br />ex2: `cf run-task api --command "python cli.py initialize_legal_data ao_index" -m 4G --name initialize_legal_data_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py initialize_legal_data arch_mur_index" -m 4G --name initialize_legal_data_arch_mur`
<br /><br />
2) Update mapping and_reload legal data by one index - When mapping change, run this command with short downtime(5 mins)(if run this on 'dev' and 'stage' spaces, increase instance first: `cf scale api -i 2 -m 2G`)
<br />ex1: `cf run-task api --command "python cli.py update_mapping_and_reload_legal_data case_index" -m 4G --name update_mapping_reload_data_case`
<br /><br />ex2: `cf run-task api --command "python cli.py update_mapping_and_reload_legal_data ao_index" -m 4G --name update_mapping_reload_data_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py update_mapping_and_reload_legal_data arch_mur_index" -m 4G --name update_mapping_reload_data_arch_mur`
<br /><br />
### 3. **Reload individual legal data**
1) Advisory opinions(type=advisory_opinions)
<br />a) Reload all AO data
<br />`cf run-task api --command "python cli.py load_advisory_opinions" -m 2G --name load_all_advisory_opinions`
<br /><br />b) Reload AO data from FROM_AO_NO to the newest AO
<br />ex1: `cf run-task api --command "python cli.py load_advisory_opinions 2023-01" -m 2G  --name load_one_advisory_opinions`
<br /><br />
2) Current murs(type=murs and mur_type=current)
<br />a) Rpload all current mur data
<br />`cf run-task api --command "python cli.py load_current_murs" -m 2G --name load_all_current_murs`
<br /><br />b) Reload single current mur
<br />ex1: `cf run-task api --command "python cli.py load_current_murs 8003" -m 2G --name load_one_current_mur`
<br /><br />
3) Alternative Dispute Resolution(type=adrs) 
<br />a) Reload all adr data
<br />`cf run-task api --command "python cli.py load_adrs" -m 2G --name load_all_adrs`
<br /><br />b) Reload single adr
<br />ex1: `cf run-task api --command "python cli.py load_adrs 008" -m 2G --name load_one_adrs`
<br /><br />
4) Admin fines (type=admin_fines)
<br />a) Reload all af data
<br />`cf run-task api --command "python cli.py load_admin_fines" -m 2G --name load_all_admin_fines`
<br /><br />b) Reload single af
<br />ex: `cf run-task api --command "python cli.py load_admin_fines 3314" -m 2G --name load_single_admin_fines`
<br /><br />
5) Regulations (type=regulations)
<br />a) Reload all regulations data
<br />`cf run-task api --command "python cli.py load_regulations" -m 2G --name load_all_regulations`
<br /><br />
6) Statutes (type=statutes)
<br />a) Reload all statutes data
<br />`cf run-task api --command "python cli.py load_statutes" -m 2G --name load_all_statutes`
<br /><br />
7) Archived murs(type=murs and mur_type=archived)
<br />a) Reload all archived murs data
<br />`cf run-task api --command "python cli.py load_archived_murs" -m 2G --name upload_all_arch_mur`
<br /><br />b) Reload single archived mur
<br />ex1: `cf run-task api --command "python cli.py load_archived_murs 400" -m 2G --name upload_one_arch_mur`
<br /><br />
Open log terminal `cf logs api |grep "<task_name>"`
<br /><br />
### 4. **Delete individual legal documents**
1) Advisory opinions(type/DOC_TYPE=advisory_opinions)
<br />a) Delete all AO data
<br />`cf run-task api --command "python cli.py delete_doctype_from_es INDEX_NAME DOC_TYPE" -m 2G --name delete_all_advisory_opinions`
<br />ex: `cf run-task api --command "python cli.py delete_doctype_from_es docs advisory_opinions" -m 2G  --name delete_all_advisory_opinions`
<br /><br />b) Delete single AO
<br />`cf run-task api --command "python cli.py delete_single_doctype_from_es INDEX_NAME DOC_TYPE DOC_ID" -m 2G --name delete_one_advisory_opinions`
<br />ex: `cf run-task api --command "python cli.py delete_single_doctype_from_es docs advisory_opinions advisory_opinions_2021-08" -m 2G  --name delete_one_advisory_opinions`
<br /><br />
2) Current murs(type/DOC_TYPE=murs and mur_type=current)
<br />a) Delete all current mur data
<br />`cf run-task api --command "python cli.py delete_doctype_from_es INDEX_NAME DOC_TYPE" -m 2G --name delete_all_current_murs`
<br />ex: `cf run-task api --command "python cli.py delete_doctype_from_es docs murs" -m 2G --name delete_all_current_murs`
<br /><br />b) Delete single current mur
<br />`cf run-task api --command "python cli.py delete_single_doctype_from_es INDEX_NAME DOC_TYPE DOC_ID" -m 2G --name delete_one_current_mur`
<br />ex: `cf run-task api --command "python cli.py delete_single_doctype_from_es docs murs mur_7212" -m 2G --name delete_one_current_mur`
<br /><br />
3) Alternative Dispute Resolution(type=adrs) 
<br />a) Delete all adr data
<br />`cf run-task api --command "python cli.py delete_doctype_from_es INDEX_NAME DOC_TYPE" -m 2G --name delete_all_adrs`
<br />ex: `cf run-task api --command "python cli.py delete_doctype_from_es docs adrs" -m 2G  --name delete_all_adrs`
<br /><br />b) Delete single adr
<br />`cf run-task api --command "python cli.py delete_single_doctype_from_es INDEX_NAME DOC_TYPE DOC_ID" -m 2G --name delete_one_adr`
<br />ex: `cf run-task api --command "python cli.py delete_single_doctype_from_es docs adrs adr_008" -m 2G --name delete_one_adr`
<br /><br />
4) Admin fines (type=admin_fines)
<br />a) Delete all af data
<br />`cf run-task api --command "python cli.py delete_doctype_from_es INDEX_NAME DOC_TYPE" -m 2G --name delete_all_admin_fines`
<br />ex: `cf run-task api --command "python cli.py delete_doctype_from_es docs admin_fines" -m 2G  --name delete_all_admin_fines`
<br /><br />b) Delete single af
<br />`cf run-task api --command "python cli.py delete_single_doctype_from_es INDEX_NAME DOC_TYPE DOC_ID" -m 2G --name delete_sing_admin_fines`
<br />ex: `cf run-task api --command "python cli.py delete_single_doctype_from_es docs admin_fines 35" -m 2G --name delete_single_admin_fines`
<br /><br />
5) Regulations (type=regulations)
<br />a) Delete all regulations data
<br />`cf run-task api --command "python cli.py delete_doctype_from_es INDEX_NAME DOC_TYPE" -m 2G --name delete_all_regulations`
<br />ex: `cf run-task api --command "python cli.py delete_doctype_from_es docs regulations" -m 2G  --name delete_all_regulations`
<br /><br />
6) Statutes (type=statutes)
<br />No delete statutes feature
<br /><br />
7) Archived murs(type=murs and mur_type=archived)
<br />a) Delete all archived murs data
<br />`cf run-task api --command "python cli.py delete_doctype_from_es INDEX_NAME DOC_TYPE" -m 2G --name delete_all_archived_murs`
<br />ex: `cf run-task api --command "python cli.py delete_doctype_from_es archived_murs murs" -m 2G  --name delete_all_archived_murs`
<br /><br />b) Delete single archived mur
<br />`cf run-task api --command "python cli.py delete_single_doctype_from_es INDEX_NAME DOC_TYPE DOC_ID" -m 2G --name delete_one_archived_mur`
<br />ex(load one arch_mur): `cf run-task api --command "python cli.py delete_single_doctype_from_es archived_murs murs mur_400" -m 2G --name delete_one_archived_mur`
<br /><br />
Open log terminal `cf logs api |grep "<task_name>"`
<br /><br />
### 5. **Repository management**
1) Display repository
<br />`cf run-task api --command "python cli.py display_repositories" -m 2G --name display_repositories`
<br /><br />
2) Register or Configure a repository
<br />`cf run-task api --command "python cli.py configure_snapshot_repository <repository_name>" -m 4G --name configure_docs_snapshot_repository`
<br />ex1: `cf run-task api --command "python cli.py configure_snapshot_repository repository_docs" -m 4G --name configure_docs_snapshot_repository`
<br />ex2: `cf run-task api --command "python cli.py configure_snapshot_repository repository_archived_murs" -m 4G --name configure_archived_murs_snapshot_repository`
<br /><br />
3) Delete a repository
<br />`cf run-task api --command "python cli.py delete_repository <repository_name>" -m 4G --name delete_repository`
<br />ex: `cf run-task api --command "python cli.py delete_repository test_repository" -m 4G --name delete_repository`
<br /><br />
### 6. **Snapshot and restore management**
1) Display snapshot detail 
<br /> - Returns all the snapshot details (include uuid) in the repository.
<br />`cf run-task api --command "python cli.py display_snapshot_detail <snapshot pattern>" -m 2G --name display_snapshot_detail`
<br />ex1: `cf run-task api --command "python cli.py display_snapshot_detail docs_202010*" -m 2G --name display_snapshot_detail`
<br />ex2: `cf run-task api --command "python cli.py display_snapshot_detail repository_archived_murs archived_murs*" -m 2G --name display_snapshot_detail`
<br /><br /> 
2) Create snapshot
<br />`cf run-task api --command "python cli.py create_es_snapshot <repository_name> <index_name>" -m 4G --name snapshot_docs`
<br />ex1: `cf run-task api --command "python cli.py create_es_snapshot repository_docs docs" -m 4G --name snapshot_docs`
<br />ex2: `cf run-task api --command "python cli.py create_es_snapshot repository_archived_murs archived_murs" -m 4G --name snapshot_archived_murs`
<br /><br />
3) Delete a snapshot
<br />`cf run-task api --command "python cli.py delete_snapshot repository_docs <snapshot_name>" -m 2G --name delete_snapshot`
<br />ex: `cf run-task api --command "python cli.py delete_snapshot repository_docs docs_202010272134_auto_backup" -m 2G --name delete_snapshot`
<br /><br />
4) Restore snapshot without downtime, this command restores 'docs' index snapshot only.
<br />`cf run-task api --command "python cli.py restore_es_snapshot repository_docs <snapshot_name> <index_name>" -m 4G --name restore_es_snapshot`
<br />ex: `cf run-task api --command "python cli.py restore_es_snapshot repository_docs docs_202010272132_auto_backup docs" -m 4G --name restore_es_snapshot`
<br /><br />
5) Restore snapshot with downtime (takes approximately < a second to restore)
<br />`cf run-task api --command "python cli.py restore_es_snapshot_downtime repository_docs <snapshot_name <index_name>" -m 4G --name restore_es_snapshot_downtime`
<br />ex1: `cf run-task api --command "python cli.py restore_es_snapshot_downtime repository_docs docs_202010272130_auto_backup docs" -m 4G --name restore_es_snapshot_downtime`
<br />ex2: `cf run-task api --command "python cli.py restore_es_snapshot_downtime repository_archived_murs archived_murs_202010272130_auto_backup archived_murs" -m 4G --name restore_es_snapshot_downtime`
<br /><br />
### 7. **Access public and private s3 buckets**
=======on **dev** space======
<br />
1) Public s3 bucket (fec-s3-api): store all legal pdf files
<br />`aws s3 ls s3://cg-cc8e3d72-34c9-411d-b369-96c0ce6572fd`
<br /><br />
2) Private s3 bucket (fec-s3-snapshot): store elasticsearch snapshot files
<br />`aws s3 ls s3://cg-55a0b774-46d0-41ca-bdbd-39c931854856/es-backups/` 
<br /><br />

=======on **stage** space======
<br />
1) Public s3 bucket (fec-s3-api): store all legal pdf files
<br />`aws s3 ls s3://cg-d3527d7d-0344-45b5-aab6-5a39d2aa409f`
<br /><br />
2) Private s3 bucket (fec-s3-snapshot): store elasticsearch snapshot files
<br />`aws s3 ls s3://cg-52c16ed3-879b-4163-951a-50b1c8b79f8b/es-backups/`
<br /><br />

=======on **prod** space======
<br />
1) Public s3 bucket (fec-s3-api): store all legal pdf files
<br />`aws s3 ls s3://cg-519a459a-0ea3-42c2-b7bc-fa1143481f74`
<br /><br />
2) Private s3 bucket (fec-s3-snapshot): store elasticsearch snapshot files
<br />`aws s3 ls s3://cg-a779d3fe-b4a5-4f36-ac11-704d858e0032/es-backups/` 
<br /><br />

### 8. **Test endpoints**
=====on **dev** space====
<br />1) Endpoint path: `/legal/search/`
<br />Show all legal data: https://fec-dev-api.app.cloud.gov/v1/legal/search/
<br /><br />Test filter by type:
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?type=advisory_opinions
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?type=murs
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?type=adrs
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?type=admin_fines
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?type=regulations
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?type=statutes
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?type=murs&mur_type=archived
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?type=murs&mur_type=current
<br /><br /> Test search document keyword:
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?q=house&type=advisory_opinions
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?q=house&type=murs
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?q=action&type=adrs
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?q=house&type=admin_fines
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?q=house&type=regulations
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?q=house&type=statutes
<br />https://fec-dev-api.app.cloud.gov/v1/legal/search/?type=murs&q=peruse
<br /><br />2) Endpoint path: `/legal/docs/<doc_type>/<no>`
<br />Test urls:
<br />https://fec-dev-api.app.cloud.gov/v1/legal/docs/advisory_opinions/2020-05
<br />https://fec-dev-api.app.cloud.gov/v1/legal/docs/murs/7212
<br />https://fec-dev-api.app.cloud.gov/v1/legal/docs/murs/179
<br />https://fec-dev-api.app.cloud.gov/v1/legal/docs/adrs/008
<br />https://fec-dev-api.app.cloud.gov/v1/legal/docs/admin_fines/3314
<br /><br />=====on **stage** space====
<br />1) Endpoint path: `/legal/search/`
<br />Show all legal data: https://api-stage.open.fec.gov/v1/legal/search/?api_key=DEMO_KEY
<br /><br />Test filter by type:
<br />https://api-stage.open.fec.gov/v1/legal/search/?type=advisory_opinions&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?type=murs&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?type=adrs&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?type=admin_fines&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?type=regulations&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?type=statutes&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?type=murs&mur_type=archived&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?type=murs&mur_type=current&api_key=DEMO_KEY
<br /><br /> Test search document keyword:
<br />https://api-stage.open.fec.gov/v1/legal/search/?q=house&type=advisory_opinions&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?q=house&type=murs&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?q=action&type=adrs&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?q=house&type=admin_fines&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?q=house&type=regulations&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?q=house&type=statutes&api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/search/?type=murs&q=peruse&api_key=DEMO_KEY
<br /><br />2) Endpoint path: `/legal/docs/<doc_type>/<no>`
<br />Test urls:
<br />https://api-stage.open.fec.gov/v1/legal/docs/advisory_opinions/2020-05/?api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/docs/murs/7212/?api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/docs/murs/179/?api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/docs/adrs/008/?api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/docs/admin_fines/3314/?api_key=DEMO_KEY
<br /><br />=====on **prod** space====
<br />1) Endpoint path: `/legal/search/`
<br />Show all legal data: https://api.open.fec.gov/v1/legal/search/?api_key=DEMO_KEY
<br /><br />Test filter by type:
<br />https://api.open.fec.gov/v1/legal/search/?type=advisory_opinions&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?type=murs&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?type=adrs&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?type=admin_fines&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?type=regulations&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?type=statutes&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?type=murs&mur_type=archived&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?type=murs&mur_type=current&api_key=DEMO_KEY
<br /><br /> Test search document keyword:
<br />https://api.open.fec.gov/v1/legal/search/?q=house&type=advisory_opinions&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?q=house&type=murs&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?q=action&type=adrs&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?q=house&type=admin_fines&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?q=house&type=regulations&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?q=house&type=statutes&api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/search/?type=murs&q=peruse&api_key=DEMO_KEY
<br /><br />2) Endpoint path: `/legal/docs/<doc_type>/<no>`
<br />Test urls:
<br />https://api.open.fec.gov/v1/legal/docs/advisory_opinions/2020-05/?api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/docs/murs/7212/?api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/docs/murs/179/?api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/docs/adrs/008/?api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/docs/admin_fines/3314/?api_key=DEMO_KEY
<br /><br />
### 9. **Pre-load legal docs using headless app**
1) Make a copy `manifest_task_<space>.yml.template` to `manifest_task_<space>.yml`
2) Modify `manifest_task_<space>.yml`
<br />`name: pre-load-legal-doc-kill-12182020`
<br />`memory: 4G`
<br />`disk_quota: 4G`
<br />`command: "(python cli.py initialize_current_legal_docs && echo SUCCESS || echo FAIL) && sleep infinity"`
<br />...
<br />`fec-api-elasticsearch-<space>`
3) Push headless app to space 
<br /> `cf push -f manifests/manifest_task_<space>.yml`
<br />check headless app: `cf apps`
4) Open log terminal: `cf logs <task_name>`
wait 2 hours to load legal docs
5) Unbind headless app from services
<br />`cf us pre-load-legal-doc-kill-12222020 fec-api-elasticsearch`
<br />`cf us pre-load-legal-doc-kill-12222020 fec-elasticache-redis`
<br />`cf us pre-load-legal-doc-kill-12222020 fec-s3-api`
<br />`cf us pre-load-legal-doc-kill-12182020 fec-s3-snapshot`
<br />`cf us pre-load-legal-doc-kill-12182020 fec-creds-<space>`
6) Re-create ARN and update env variable
Follow wiki: [Elasticsearch 7.x.0 service and private s3 bucket setup on 'space'](https://github.com/fecgov/openFEC/wiki/Elasticsearch-7.x.0-service-and-private-s3-bucket-setup-on-'space')
7) Rebuild the least api from circleci
8) Run the management commands to create snapshot/backup repositories.


