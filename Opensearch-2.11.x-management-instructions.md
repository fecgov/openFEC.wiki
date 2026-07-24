### 1. **Index management**
1) Display all indices and aliases
<br />`cf run-task api --command "python cli.py display_index_alias" -m 2G --name display_index_alias`
<br /><br />
2) Create index 'xxxx_index' and two aliases ('xxxx_alias' and 'search_alias')
<br />ex1: `cf run-task api --command "python cli.py create_index case_index" -m 2G --name create_index_case`
<br /><br />ex2: `cf run-task api --command "python cli.py create_index ao_index" -m 2G --name create_index_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py create_index arch_mur_index" -m 2G --name create_index_arch_mur`
<br /><br />ex4: `cf run-task api --command "python cli.py create_index rm_index" -m 2G --name create_rm_index`
<br /><br />
3) Delete an index
<br /> `cf run-task api --command "python cli.py delete_index <index_name>" -m 2G --name delete_index`
<br /><br />ex1: `cf run-task api --command "python cli.py delete_index case_index" -m 2G --name delete_index_case`
<br /><br />ex2: `cf run-task api --command "python cli.py delete_index ao_index" -m 2G --name delete_index_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py delete_index arch_mur_index" -m 2G --name delete_index_arch_mur`
<br /><br />ex4: `cf run-task api --command "python cli.py delete_index rm_index" -m 2G --name delete_rm_index`
<br /><br />
4) Display mapping by one index
<br />ex1: `cf run-task api --command "python cli.py display_mapping case_index" -m 2G --name display_mapping_case`
<br /><br />ex2: `cf run-task api --command "python cli.py display_mapping ao_index" -m 2G --name display_mapping_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py display_mapping arch_mur_index" -m 2G --name display_mapping_arch_mur`
<br /><br />ex3: `cf run-task api --command "python cli.py display_mapping rm_index" -m 2G --name display_rm_index_mapping`
<br /><br />
### 2. **Initialize legal data by one index when first time or mapping change (downtime)**
1) Initialize case_index legal data with downtime 1.5 - 2 hours
<br />ex1: `cf run-task api --command "python cli.py initialize_legal_data case_index" -m 4G --name initialize_legal_data_case`
<br /><br />
2) Initialize ao_index legal data with downtime 15 - 20 mins.
<br />ex1: `cf run-task api --command "python cli.py initialize_legal_data ao_index" -m 4G --name initialize_legal_data_ao`
<br /><br />
3) Initialize arch_mur_index legal data with downtime 40 - 50 mins.
<br />ex1: `cf run-task api --command "python cli.py initialize_legal_data arch_mur_index" -m 4G --name initialize_legal_data_arch_mur`
<br /><br />
4) Initialize rm_index legal data with downtime.
<br />ex1: `cf run-task api --command "python cli.py initialize_legal_data rm_index" -m 4G --name init_rm_data`
<br /><br />
### 3. **Load legal data by one index when first time or mapping change (No downtime)**
1) Load case_index legal data
<br />ex1: `cf run-task api --command "python cli.py slow_reload_zero_downtime case_index" -m 4G --name slow_reload_zero_downtime_case`
<br /><br />
2) Initialize ao_index legal data with downtime 15 - 20 mins.
<br />ex1: `cf run-task api --command "python cli.py slow_reload_zero_downtime ao_index" -m 4G --name slow_reload_zero_downtime_ao`
<br /><br />
3) Initialize arch_mur_index legal data with downtime 40 - 50 mins.
<br />ex1: `cf run-task api --command "python cli.py slow_reload_zero_downtime arch_mur_index" -m 4G --name slow_reload_zero_downtime_arch_mur`
<br /><br />
4) Initialize rm_index legal data with downtime.
<br />ex1: `cf run-task api --command "python cli.py slow_reload_zero_downtime rm_index" -m 4G --name slow_reload_zero_downtime_rm_data`
<br /><br />
### 4. **Update mapping and reload legal data by one index when mapping change**
1) This command only works on ao_index with short downtime < 1 min. 
<br />(if on 'dev' and 'stage' spaces, run increase instance command first: `cf scale api -i 2 -m 2G`)
<br />ex1: `cf run-task api --command "python cli.py update_mapping_and_reload_legal_data ao_index" -m 4G --name update_mapping_reload_data_ao`
<br /><br />
### 5. **Reload legal data by one index without downtime**
1) Reload all case_index data without downtime
<br />ex1: `cf run-task api --command "python cli.py reload_all_data_by_index case_index" -m 4G --name reload_all_data_case
<br /><br />
2) Reload all ao_index data without downtime
<br />ex1: `cf run-task api --command "python cli.py reload_all_data_by_index ao_index" -m 4G --name reload_all_data_ao
<br /><br />
3) Reload all arch_mur_index data without downtime
<br />ex1: `cf run-task api --command "python cli.py reload_all_data_by_index arch_mur_index" -m 4G --name reload_all_data_arch_mur
<br /><br />
4) Reload all rm_index data without downtime
<br />ex1: `cf run-task api --command "python cli.py reload_all_data_by_index rm_index" -m 4G --name reload_all_data_rm
<br /><br />
### 6. **Reload legal data by one document type without downtime**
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
8) Rulemaking
<br />a) Reload all rulemaking data
<br />`cf run-task api --command "python cli.py load_rulemaking" -m 2G --name load_all_rulemaking`
<br /><br />b) Reload single rulemaking
<br />`cf run-task api --command "python cli.py load_rulemaking 2021-01" -m 2G --name upload_one_rulemaking`
<br /><br />
Open log terminal `cf logs api |grep "<task_name>"`
<br /><br />
### 7. **Delete individual legal data by index and document type**
1) Advisory opinions(ao_index, type/DOC_TYPE=advisory_opinions)
<br />a) Delete all AO data
<br />ex1: `cf run-task api --command "python cli.py delete_doctype_from_opensearch ao_index advisory_opinions" -m 2G  --name delete_all_advisory_opinions`
<br /><br />b) Delete single AO
<br />ex1: `cf run-task api --command "python cli.py delete_single_doctype_from_opensearch ao_index advisory_opinions advisory_opinions_2021-08" -m 2G  --name delete_one_advisory_opinions`
<br /><br />
2) Current murs(case_index, type/DOC_TYPE=murs and mur_type=current)
<br />a) Delete all current mur data
<br />ex1: `cf run-task api --command "python cli.py delete_doctype_from_opensearch case_index murs" -m 2G --name delete_all_current_murs`
<br /><br />b) Delete single current mur
<br />ex1: `cf run-task api --command "python cli.py delete_single_doctype_from_opensearch case_index murs mur_7212" -m 2G --name delete_one_current_mur`
<br /><br />
3) Alternative Dispute Resolution(case_index, type=adrs) 
<br />a) Delete all adr data
<br />ex1: `cf run-task api --command "python cli.py delete_doctype_from_opensearch case_index adrs" -m 2G  --name delete_all_adrs`
<br /><br />b) Delete single adr
<br />ex1: `cf run-task api --command "python cli.py delete_single_doctype_from_opensearch case_index adrs adr_008" -m 2G --name delete_one_adr`
<br /><br />
4) Admin fines (case_index, type=admin_fines)
<br />a) Delete all af data
<br />ex1: `cf run-task api --command "python cli.py delete_doctype_from_opensearch case_index admin_fines" -m 2G  --name delete_all_admin_fines`
<br /><br />b) Delete single af
<br />ex1: `cf run-task api --command "python cli.py delete_single_doctype_from_opensearch case_index admin_fines af_35" -m 2G --name delete_single_admin_fines`
<br /><br />
5) Regulations (ao_index, type=regulations)
<br />a) Delete all regulations data
<br />ex: `cf run-task api --command "python cli.py delete_doctype_from_opensearch ao_index regulations" -m 2G  --name delete_all_regulations`
<br /><br />
6) Statutes (ao_index, type=statutes)
<br />No delete statutes feature
<br /><br />
7) Archived murs(arch_mur_index, type=murs and mur_type=archived)
<br />a) Delete all archived murs data
<br />ex1: `cf run-task api --command "python cli.py delete_doctype_from_opensearch arch_mur_index murs" -m 2G  --name delete_all_archived_murs`
<br /><br />b) Delete single archived mur
<br />ex1: `cf run-task api --command "python cli.py delete_single_doctype_from_opensearch arch_mur_index murs mur_400" -m 2G --name delete_one_archived_mur`
<br /><br />
<br /><br />
Open log terminal `cf logs api |grep "<task_name>"`
<br /><br />
### 8. **Repository management**
1) Display repository
<br />`cf run-task api --command "python cli.py display_repositories" -m 2G --name display_repositories`
<br /><br />
2) Register or Configure a repository
<br />ex1: `cf run-task api --command "python cli.py configure_snapshot_repository case_repo" -m 4G --name configure_snapshot_repository_case`
<br /><br />ex2: `cf run-task api --command "python cli.py configure_snapshot_repository ao_repo" -m 4G --name configure_snapshot_repository_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py configure_snapshot_repository arch_mur_repo" -m 4G --name configure_snapshot_repository_arch_mur`
<br /><br />
3) Delete a repository
<br />ex1: `cf run-task api --command "python cli.py delete_repository repo_name" -m 4G --name delete_repository`
<br /><br />
### 9. **Snapshot and restore management**
1) Display snapshot
<br /> - Display all the snapshots in the repository.
<br />ex1:`cf run-task api --command "python cli.py display_snapshots case_repo" -m 2G --name display_snapshots_case`
<br /><br />ex2: `cf run-task api --command "python cli.py display_snapshots ao_repo" -m 2G --name display_snapshot_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py display_snapshots arch_mur_repo" -m 2G --name display_snapshot_arch_mur`
<br /><br /> 
2) Display snapshot detail 
<br /> - Display all the snapshot details (include uuid) in the repository.
<br />`cf run-task api --command "python cli.py display_snapshot_detail <repo_name> <snapshot pattern>" -m 2G --name display_snapshot_detail`
<br /><br />ex1: `cf run-task api --command "python cli.py display_snapshot_detail case_repo case_snapshot_2023*" -m 2G --name display_snapshot_detail_case`
<br /><br />ex2: `cf run-task api --command "python cli.py display_snapshot_detail ao_repo ao_snapshot_2023*" -m 2G --name display_snapshot_detail_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py display_snapshot_detail arch_mur_repo arch_mur*" -m 2G --name display_snapshot_detail_arch_mur`
<br /><br /> 
3) Create snapshot
<br />`cf run-task api --command "python cli.py create_opensearch_snapshot <index_name>" -m 4G --name snapshot_docs`
<br /><br />ex1: `cf run-task api --command "python cli.py create_opensearch_snapshot case_index" -m 2G --name create_snapshot_case`
<br /><br />ex2: `cf run-task api --command "python cli.py create_opensearch_snapshot ao_index" -m 2G --name create_snapshot_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py create_opensearch_snapshot arch_mur_index" -m 2G --name create_snapshot_arch_mur`
<br /><br />
4) Delete a snapshot
<br />`cf run-task api --command "python cli.py delete_snapshot repository_docs <snapshot_name>" -m 2G --name delete_snapshot`
<br /><br />ex1: `cf run-task api --command "python cli.py delete_snapshot case_repo case_snapshot_202010272134" -m 2G --name delete_snapshot_case`
<br /><br />ex2: `cf run-task api --command "python cli.py delete_snapshot ao_repo ao_snapshot_202010272132" -m 2G --name delete_snapshot_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py delete_snapshot arch_mur_repo arch_mur_snapshot_202010272132" -m 2G --name delete_snapshot_arch_mur`
<br /><br />
5) Restore snapshot without downtime by index name and snapshot name.
<br />`cf run-task api --command "python cli.py restore_opensearch_snapshot <repo_name> <snapshot_name> <index_name>" -m 4G --name restore_opensearch_snapshot`
<br />ex1: `cf run-task api --command "python cli.py restore_opensearch_snapshot case_repo case_snapshot_202010272132 case_index" -m 2G --name restore_opensearch_snapshot_case
    -m 2G --name restore_opensearch_snapshot_case`
<br /><br />ex2: `cf run-task api --command "python cli.py restore_opensearch_snapshot ao_repo ao_snapshot_202010272132 ao_index" -m 2G --name restore_opensearch_snapshot_ao
    -m 2G --name restore_opensearch_snapshot_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py restore_opensearch_snapshot arch_mur_repo arch_mur_snapshot_202010272132 arch_mur_index" -m 2G --name restore_opensearch_snapshot_arch_mur`
<br /><br />
6) Restore snapshot with downtime (takes approximately < a second to restore)
<br />`cf run-task api --command "python cli.py restore_opensearch_snapshot_downtime repository_docs <snapshot_name <index_name>" -m 4G --name restore_opensearch_snapshot_downtime`
<br /><br />ex1: `cf run-task api --command "python cli.py restore_opensearch_snapshot_downtime
    case_repo case_snapshot_202010272130 case_index" -m 2G --name restore_opensearch_snapshot_downtime_case`
<br /><br />ex2: `cf run-task api --command "python cli.py restore_opensearch_snapshot_downtime
    ao_repo ao_snapshot_202010272130 ao_index" -m 2G --name restore_opensearch_snapshot_downtime_ao`
<br /><br />ex3: `cf run-task api --command "python cli.py restore_opensearch_snapshot_downtime
    arch_mur_repo arch_mur_snapshot_202010272130 arch_mur_index" -m 2G --name restore_opensearch_snapshot_downtime_arch_mur`
<br /><br />
### 10. **Access public and private s3 buckets**
=======on **dev** space======
<br />
1) Public s3 bucket (fec-s3-api): store all legal pdf files
<br />`aws s3 ls s3://cg-cc8e3d72-34c9-411d-b369-96c0ce6572fd`
<br /><br />
2) Private s3 bucket (fec-s3-snapshot): store opensearch snapshot files
<br />`aws s3 ls s3://cg-55a0b774-46d0-41ca-bdbd-39c931854856/es-backups/` 
<br /><br />

=======on **stage** space======
<br />
1) Public s3 bucket (fec-s3-api): store all legal pdf files
<br />`aws s3 ls s3://cg-d3527d7d-0344-45b5-aab6-5a39d2aa409f`
<br /><br />
2) Private s3 bucket (fec-s3-snapshot): store opensearch snapshot files
<br />`aws s3 ls s3://cg-52c16ed3-879b-4163-951a-50b1c8b79f8b/es-backups/`
<br /><br />

=======on **prod** space======
<br />
1) Public s3 bucket (fec-s3-api): store all legal pdf files
<br />`aws s3 ls s3://cg-519a459a-0ea3-42c2-b7bc-fa1143481f74`
<br /><br />
2) Private s3 bucket (fec-s3-snapshot): store opensearch snapshot files
<br />`aws s3 ls s3://cg-a779d3fe-b4a5-4f36-ac11-704d858e0032/es-backups/` 
<br /><br />

### 11. **Test endpoints**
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
<br />https://fec-dev-api.app.cloud.gov/v1/legal/docs/statutes/9001/
<br />https://fec-dev-api.app.cloud.gov/v1/legal/docs/regulations/1.1/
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
<br />https://api-stage.open.fec.gov/v1/legal/docs/statutes/9001/?api_key=DEMO_KEY
<br />https://api-stage.open.fec.gov/v1/legal/docs/regulations/1.1/?api_key=DEMO_KEY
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
<br />https://api.open.fec.gov/v1/legal/docs/statutes/9001/?api_key=DEMO_KEY
<br />https://api.open.fec.gov/v1/legal/docs/regulations/1.1/?api_key=DEMO_KEY
<br /><br />
### 12. **Pre-load legal docs using headless app**
1) Make a copy `manifest_task_<space>.yml.template` to `manifest_task_<space>.yml`
2) Modify `manifest_task_<space>.yml`
<br />`name: pre-load-legal-doc-kill-12182020`
<br />`memory: 4G`
<br />`disk_quota: 4G`
<br />`command: "(python cli.py initialize_legal_data case_index && echo SUCCESS || echo FAIL) && sleep infinity"`
<br />...
<br />`fec-api-opensearch-<space>`
3) Push headless app to space 
<br /> `cf push -f manifests/manifest_task_<space>.yml`
<br />check headless app: `cf apps`
4) Open log terminal: `cf logs <task_name>`
wait 2 hours to load legal docs
5) Unbind headless app from services
<br />`cf us pre-load-legal-doc-kill-12222020 fec-api-opensearch`
<br />`cf us pre-load-legal-doc-kill-12222020 fec-elasticache-redis`
<br />`cf us pre-load-legal-doc-kill-12222020 fec-s3-api`
<br />`cf us pre-load-legal-doc-kill-12182020 fec-s3-snapshot`
<br />`cf us pre-load-legal-doc-kill-12182020 fec-creds-<space>`
6) Re-create ARN and update env variable
Follow wiki: [OpenSearch 1.3.0 service and private s3 bucket setup on 'space'](https://github.com/fecgov/openFEC/wiki/opensearch-1.3.0-service-and-private-s3-bucket-setup-on-'space')
7) Rebuild the least api from circleci
8) Run the management commands to create snapshot/backup repositories.


