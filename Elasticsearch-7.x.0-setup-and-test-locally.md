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
<br /><br />5) Start Elasticsearch
<br />`cd elasticsearch-7.x.0/bin`
<br />`./elasticsearch`
<br />6) Test your local elasticsearch server on browser: http://127.0.0.1:9200/

### 2. Setup openFEC repo environment 
1)Check out branch: **develop** branch
<br />2) Create a new virtual environment and run: `pip install -r requirements.txt` 
<br />3) Set SQLA_CONN to **dev** db

### 3. Create es-index, alias and mapping
1)Start local elasticsearch server 7.x.0
<br />2)Create index 'xxxx_index' and two aliases ('xxxx_alias' and 'search_alias')
<br />ex1: `python cli.py create_index case_index`
<br />ex2: `python cli.py create_index ao_index`
<br />ex3: `python cli.py create_index arch_mur_index`

### 4. Display local Elasticsearch resources
1)Display index and alias
<br />From terminal: `python cli.py display_index_alias`
<br />From browser: http://localhost:9200/_cat/indices?v
<br />http://localhost:9200/_aliases?pretty
<br /><br />2)Display mappings
<br />From terminal: 
<br />ex1: `python cli.py display_mapping case_index`
<br />ex2: `python cli.py display_mapping ao_index`
<br />ex3: `python cli.py display_mapping arch_mur_index`
<br />From browser: http://localhost:9200/_mappings

### 5. Delete index and alias
`python cli.py delete_index <index_name>`
<br /><br />ex1: `python cli.py delete_index case_index`
<br />ex2: `python cli.py delete_index ao_index`
<br />ex3: `python cli.py delete_index arch_mur_index`

### 6. Upload legal documents to local elasticsearch server
Notes:
<br />a)The legal pdf files won't upload to S3 bucket when you upload from local. so there is no S3 connection locally, please ignore some warning messages.
<br />b)You can un-comment this line (`logger.setLevel(logging.DEBUG)`) on the top of each upload python file to enable DEBUG mode.
<br />c)All document types (ES mapping type) Under index 'case_index':   
    `'murs',`
    `'adrs',`
    `'admin_fines',`
<br />d)All document types (ES mapping type) Under index 'ao_index':   
    `'advisory_opinions',`
    `'statutes'`
<br />e)The document type (ES mapping type) Under index 'arch_mur_index':
    `'murs'`
<br /><br />1) Upload AO (advisory_opinions.py)
<br />`python cli.py load_advisory_opinions YYYY-MM`
<br />(this command will load AO docs from YYYY-MM to current time)
<br />ex: `python cli.py load_advisory_opinions 2020-03`
<br />Test on browser: http://localhost:9200/ao_index/_doc/2020-05
<br /><br />2) Upload current murs (current_case.py)
<br />`python cli.py load_current_murs` (upload all current murs docs)
<br />`python cli.py load_current_murs <mur_no>` (upload single current mur doc)
<br />ex: `python cli.py load_current_murs 7212`
<br />Test on browser: http://localhost:9200/case_index/_doc/mur_7212
<br /><br />3) Upload adrs (current_case.py)
<br />`python cli.py load_adrs` (upload all adr docs)
<br />`python cli.py load_adrs <adr_no>` (upload single adr doc)
<br />ex: `python cli.py load_adrs 008`
<br />Test on browser: http://localhost:9200/case_index/_doc/adr_008
<br /><br />4) Upload admin fines (current_case.py)
<br />`python cli.py load_admin_fines` (upload all admin fines docs)
<br />`python cli.py load_admin_fines <admin_fines_no>` (upload single admin fine doc)
<br />ex: `python cli.py load_admin_fines 3314`
<br />Test on browser: http://localhost:9200/case_index/_doc/af_3314
<br /><br />5) Upload statutes (statutes.py)
<br />`python cli.py load_statutes` (upload all statutes docs)
<br />There is no way to test statutes on browser. 
<br />You can use curl command to run in terminal:
<br />`curl -X GET "localhost:9200/ao_index/_search?pretty" -H 'Content-Type: application/json' -d'{"query": {"terms": {"_id": [ "/us/usc/t26/s9009", "/us/usc/t52/s30110"] }}}'`
<br /><br />6) Upload archived MURs (archived_murs.py)
<br />`python cli.py load_archived_murs` (upload all archived mur docs)
<br />`python cli.py load_archived_murs <mur_no>` (upload single archived murs doc)
<br />ex: `python cli.py load_archived_murs 400`
<br />Test on browser: http://localhost:9200/archived_murs/_doc/mur_400
<br /><br />7)Show the type of analyzer set on an index: `http://localhost:9200/<index_name>/_settings`
<br />ex: http://localhost:9200/case_index/_settings
<br />ex: http://localhost:9200/ao_index/_settings
<br />ex: http://localhost:9200/arch_mur_index/_settings

### 7. Test endpoints
Start server: `./cli.py runserver`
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

## Elasticsearch GUI
To use the elasticsearch GUI
1. Add the elasticvue extension or download the app from https://elasticvue.com/
2. Update your cors settings in your elasticsearch.yml file. This can be found in elasticsearch-yourversion/config

```
http.cors.enabled: true 
http.cors.allow-origin: /https:\/\/app.elasticvue.com/ 

# and if your cluster is password protected you also have to add: 
http.cors.allow-headers: X-Requested-With,Content-Type,Content-Length,Authorization
```
3. Restart elasticsearch 
4. go to https://app.elasticvue.com/