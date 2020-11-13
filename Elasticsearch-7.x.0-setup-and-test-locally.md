### 1. Install Elasticsearch 7.x.0 locally (both 7.4.0 and 7.6.0 work well)
1)Check Java version run: `java -version`
jdk: openjdk version "11.0.2" 2019-01-15
jre: OpenJDK Runtime Environment 18.9(build 11.0.2+9)
<br />2)you can create folder: es7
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
<br />2) run: `pip install -r requirements.txt` 
<br />3) point to dev db

### 3. Create es-index, alias and mapping
1)Start local elasticsearch server 7.x.0
<br />2)Create index
<br />`python manage.py create_index -i <index_name> -a [alias1,alias2,...]`
<br /><br />Example1: create index **docs** and two aliases: docs_index and docs_search
<br />`python manage.py create_index`
<br />Example2: create index: **archived_murs** and two aliases: archived_murs_alias and docs_search
<br />`python manage.py create_index -i archived_murs -a archived_murs_alias,docs_search`

### 4. Display local Elasticsearch resources
1)Display index and alias
<br />From terminal: `python manage.py display_index_alias`
<br />From browser: http://localhost:9200/_cat/indices?v
<br />http://localhost:9200/_aliases?pretty
<br /><br />2)display mappings
<br />From terminal: `python manage.py display_mappings`
<br />From browser: http://localhost:9200/_mappings

### 5. Delete index and alias
`python manage.py delete_index -i <index_name>`
<br /><br />Example1: `python manage.py delete_index -i docs`
<br />Example2: `python manage.py delete_index -i archived_murs`

### 6. Upload legal docs to local elasticsearch server
Notes:
<br />a)The legal pdf files won't upload to S3 bucket when you upload from local.
<br />b)You can un-comment this line (`logger.setLevel(logging.DEBUG)`) on the top of each upload python file to enable DEBUG mode.
<br />c)All document types (ES mapping type) Under index 'docs':   
    `'advisory_opinions',`
    `'murs',`
    `'adrs',`
    `'admin_fines',`
    `'statutes',`
    `'regulations'`
<br />d)The document type (ES mapping type) Under index 'archived_murs':
    `'murs'`
<br /><br />1) Upload AO (advisory_opinions.py)
<br />`python manage.py load_advisory_opinions -f YYYY-MM`
<br />(this command will load AO docs from YYYY-MM to now)
<br />Example: `python manage.py load_advisory_opinions -f 2020-03`
<br />Test on browser: http://localhost:9200/docs/_doc/2020-05
<br /><br />
<br /><br />2) Upload current murs (current_case.py)
<br />`python manage.py load_current_murs` (upload all current murs docs)
<br />`python manage.py load_current_murs -s <mur_no>` (upload one current murs doc)
<br />ex: `python manage.py load_current_murs -s 7217`
<br />Test on browser: http://localhost:9200/docs/_doc/mur_7212
<br /><br />


### 7. upload all archived MURs:
(take about 3.5 hours locally, you can ctr+c to stop any time)
<br />`python manage.py load_archived_murs`
<br />(total archived murs: 4448)