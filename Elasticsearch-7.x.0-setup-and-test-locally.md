### 1. Install Elasticsearch 7.x.0 locally (both 7.4.0 and 7.6.0 work well)
1)Check Java version run: `java -version`
jdk: openjdk version "11.0.2" 2019-01-15
jre: OpenJDK Runtime Environment 18.9(build 11.0.2+9)
<br />2)you can create a folder: es7
<br />3)run these two commands to install
<br />`curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.4.0-darwin-x86_64.tar.gz`
<br />`tar -xvf elasticsearch-7.4.0-darwin-x86_64.tar.gz`
<br /><br />or if you want to install ES7.6.0:
<br />`curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.6.0-darwin-x86_64.tar.gz`
<br />`tar -xvf elasticsearch-7.6.0-darwin-x86_64.tar.gz`
<br /><br />4) To fix "controller.app can't be opened error", open elasticsearch-7.x.0/config/elasticsearch.yml
<br />below line 37: `#path.logs: /path/to/logs`
<br />add: `xpack.ml.enabled: false`
<br /><br />5) start Elasticsearch
<br />`cd elasticsearch-7.x.0/bin`
<br />`./elasticsearch`
<br />6) Test your local elasticsearch server on browser: http://127.0.0.1:9200/

### 2. Setup openFEC repo environment 
1)Check out branch: **feature/upgrade-es7-service**
<br />(checkout **develop** branch after merging [PR#4657: Upgrade es7 service](https://github.com/fecgov/openFEC/pull/4657))
<br />2) create a new virtual environment and run: `pip install -r requirements.txt` 
<br />3) set SQLA_CONN to **dev** db

### 3. Create es-index, alias and mapping
1)Start local elasticsearch server 7.x.0
<br />2)Create index
<br />`python manage.py create_index -i <index_name> -a [alias1,alias2,...]`
<br /><br />ex1: create index **docs** and two aliases: docs_alias and docs_search
<br />`python manage.py create_index`
<br /><br />ex2: create index: **archived_murs** and two aliases: archived_murs_alias and docs_search
<br />`python manage.py create_index -i archived_murs -a archived_murs_alias,docs_search`

### 4. Display local Elasticsearch resources
1)Display index and alias
<br />From terminal: `python manage.py display_index_alias`
<br />From browser: http://localhost:9200/_cat/indices?v
<br />http://localhost:9200/_aliases?pretty
<br /><br />2)Display mappings
<br />From terminal: `python manage.py display_mappings`
<br />From browser: http://localhost:9200/_mappings

### 5. Delete index and alias
`python manage.py delete_index -i <index_name>`
<br /><br />ex1: `python manage.py delete_index -i docs`
<br />ex2: `python manage.py delete_index -i archived_murs`

### 6. Upload legal documents to local elasticsearch server
Notes:
<br />a)The legal pdf files won't upload to S3 bucket when you upload from local. so there is no S3 connection locally, please ignore some warning messages.
<br />b)You can un-comment this line (`logger.setLevel(logging.DEBUG)`) on the top of each upload python file to enable DEBUG mode.
<br />c)All document types (ES mapping type) Under index 'docs':   
    `'advisory_opinions',`
    `'murs',`
    `'adrs',`
    `'admin_fines',`
    `'regulations',`
    `'statutes'`
<br />d)The document type (ES mapping type) Under index 'archived_murs':
    `'murs'`
<br /><br />1) Upload AO (advisory_opinions.py)
<br />`python manage.py load_advisory_opinions -f YYYY-MM`
<br />(this command will load AO docs from YYYY-MM to current time)
<br />ex: `python manage.py load_advisory_opinions -f 2020-03`
<br />Test on browser: http://localhost:9200/docs/_doc/2020-05
<br /><br />2) Upload current murs (current_case.py)
<br />`python manage.py load_current_murs` (upload all current murs docs)
<br />`python manage.py load_current_murs -s <mur_no>` (upload single current mur doc)
<br />ex: `python manage.py load_current_murs -s 7212`
<br />Test on browser: http://localhost:9200/docs/_doc/mur_7212
<br /><br />3) Upload adrs (current_case.py)
<br />`python manage.py load_adrs` (upload all adr docs)
<br />`python manage.py load_adrs -s <adr_no>` (upload single adr doc)
<br />ex: `python manage.py load_adrs -s 008`
<br />Test on browser: http://localhost:9200/docs/_doc/adr_008
<br /><br />4) Upload admin fines (current_case.py)
<br />`python manage.py load_admin_fines` (upload all admin fines docs)
<br />`python manage.py load_admin_fines -s <admin_fines_no>` (upload single admin fine doc)
<br />ex: `python manage.py load_admin_fines -s 3314`
<br />Test on browser: http://localhost:9200/docs/_doc/af_3314
<br /><br />5) Upload regulations (regulations.py)
<br />run: `export FEC_EREGS_API=https://fec-dev-eregs.app.cloud.gov/regulations/api/`
<br />`python manage.py load_regulations` (upload all regulations docs)
<br />Test on browser: http://localhost:9200/docs/_doc/9039_3
<br /><br />6) Upload statutes (statutes.py)
<br />`python manage.py load_statutes` (upload all statutes docs)
<br />There is no way to test statutes on browser. 
<br />You can use curl command to run in terminal:
<br />`curl -X GET "localhost:9200/docs/_search?pretty" -H 'Content-Type: application/json' -d'{"query": {"terms": {"_id": [ "/us/usc/t26/s9009", "/us/usc/t52/s30110"] }}}'`
<br /><br />7) Upload archived MURs (archived_murs.py)
<br />`python manage.py load_archived_murs` (upload all archived mur docs)
<br />`python manage.py load_archived_murs -m <mur_no>` (upload single archived murs doc)
<br />ex: `python manage.py load_archived_murs -m 400`
<br />Test on browser: http://localhost:9200/archived_murs/_doc/mur_400
<br /><br />8)Show all legal data (under all indices): http://localhost:9200/docs/_doc/_search?

### 7. Test endpoints
Start server: `./manage.py runserver`
<br />1)Endpoint path: `/legal/search/` (class: UniversalSearch)
<br />Show all legal data: http://127.0.0.1:5000/v1/legal/search/
<br />Test filter by type: 
<br />http://127.0.0.1:5000/v1/legal/search/?type=advisory_opinions
<br />http://127.0.0.1:5000/v1/legal/search/?type=murs
<br />http://127.0.0.1:5000/v1/legal/search/?type=adrs
<br />http://127.0.0.1:5000/v1/legal/search/?type=admin_fines
<br />http://127.0.0.1:5000/v1/legal/search/?type=regulations
<br />http://127.0.0.1:5000/v1/legal/search/?type=statutes
<br />http://127.0.0.1:5000/v1/legal/search/?type=murs&mur_type=archived
<br />http://127.0.0.1:5000/v1/legal/search/?type=murs&mur_type=current
<br /><br />Test search document keyword:
<br />http://127.0.0.1:5000/v1/legal/search/?q=house&type=advisory_opinions
<br />http://127.0.0.1:5000/v1/legal/search/?q=house&type=murs
<br />http://127.0.0.1:5000/v1/legal/search/?q=action&type=adrs
<br />http://127.0.0.1:5000/v1/legal/search/?q=house&type=admin_fines
<br />http://127.0.0.1:5000/v1/legal/search/?q=house&type=regulations
<br />http://127.0.0.1:5000/v1/legal/search/?q=house&type=statutes
<br />http://127.0.0.1:5000/v1/legal/search/?type=murs&q=peruse
<br /><br />2)Endpoint path: `/legal/docs/<doc_type>/<no>` (class: GetLegalDocument)
<br />Test urls: 
<br />http://127.0.0.1:5000/v1/legal/docs/advisory_opinions/2020-05
<br />http://127.0.0.1:5000/v1/legal/docs/murs/7212
<br />http://127.0.0.1:5000/v1/legal/docs/murs/179
<br />http://127.0.0.1:5000/v1/legal/docs/adrs/008
<br />http://127.0.0.1:5000/v1/legal/docs/admin_fines/3314

