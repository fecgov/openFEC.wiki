### 1. Index management
1) Create index (default to create index 'docs', 'docs_alias' and 'docs_search')
<br /> `cf run-task api --command "python manage.py create_index -i <index_name> -a [alias_name1,alias_name2]" -m 2G --name create_index`
<br />ex1: `cf run-task api --command "python manage.py create_index" -m 2G --name create_index`
<br />ex2: `cf run-task api --command "python manage.py create_index -i archived_murs -a archived_murs_index,docs_search" -m 2G --name create_index`

<br />2)Display index and alias
<br />`cf run-task api --command "python manage.py display_index_alias" -m 2G --name display_index_alias`

<br />3)Delete index
<br /> `cf run-task api --command "python manage.py delete_index -i <index_name>" -m 2G --name delete_index`
<br /> ex: `cf run-task api --command "python manage.py delete_index -i test_index" -m 2G --name delete_index`

### 2. Repository management
1)Create/Configure repository
<br />`cf run-task api --command "python manage.py configure_snapshot_repository -r <repository_name>" -m 4G --name configure_snapshot_repository`
<br />ex1: `cf run-task api --command "python manage.py configure_snapshot_repository -r repository_docs" -m 4G --name configure_snapshot_repository`
<br />ex2: `cf run-task api --command "python manage.py configure_snapshot_repository -r repository_archived_murs" -m 4G --name configure_snapshot_repository`

<br />2)Display repository
<br />`cf run-task api --command "python manage.py display_repositories" -m 2G --name display_repositories`

<br />3)Delete repository
<br />`cf run-task api --command "python manage.py delete_repository -r <repository_name>" -m 4G --name delete_repository`
<br />ex: `cf run-task api --command "python manage.py delete_repository -r test_repository" -m 4G --name delete_repository`

### 3. Snapshot and restore management
<br />1)Create snapshot
<br />`cf run-task api --command "python manage.py create_es_snapshot -r <repository_name> -i <index_name>" -m 4G --name snapshot_docs`
<br />ex1: `cf run-task api --command "python manage.py create_es_snapshot -r repository_docs -i docs" -m 4G --name snapshot_docs`
<br />ex2: `cf run-task api --command "python manage.py create_es_snapshot -r repository_archived_murs -i archived_murs -m 4G --name snapshot_archived_murs`

<br />2)Display snapshot detail 
<br />Returns all the snapshot details (include uuid) in the repository.
<br />`cf run-task api --command "python manage.py display_snapshot_detail -s <snapshot pattern>" -m 2G --name display_snapshot_detail`
<br />ex1: `cf run-task api --command "python manage.py display_snapshot_detail -s docs_202010*" -m 2G --name display_snapshot_detail`
<br />ex2: `cf run-task api --command "python manage.py display_snapshot_detail -r repository_archived_murs -s archived_murs*" -m 2G --name display_snapshot_detail`

<br />3)Delete a snapshot
<br />`cf run-task api --command "python manage.py delete_snapshot -r repository_docs -s <snapshot_name>" -m 2G --name delete_snapshot`
<br />ex1: `cf run-task api --command "python manage.py delete_snapshot -r repository_docs -s docs_202010272134_auto_backup" -m 2G --name delete_snapshot`

<br />4)Restore snapshot without downtime
<br />
<br />
<br />
<br />
<br />

