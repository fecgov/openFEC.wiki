# Test ElasticSearch 7.x.0 locally
### 1. Install Elasticsearch 7.x.0 locally (both 7.4.0 and 7.6.0 work well)
1)Check Java version run: `java -version`
jdk: openjdk version "11.0.2" 2019-01-15
jre: OpenJDK Runtime Environment 18.9(build 11.0.2+9)
<br />2)you can create folder: es7
<br />3)run these two commands to install
<br />`curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.4.0-darwin-x86_64.tar.gz`
<br />`tar -xvf elasticsearch-7.4.0-darwin-x86_64.tar.gz`
<br /><br />or if you want to install 7.6.0:
<br />`curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.6.0-darwin-x86_64.tar.gz`
<br />`tar -xvf elasticsearch-7.6.0-darwin-x86_64.tar.gz`
<br /><br />4) To fix "controller.app can't be opened error", open elasticsearch-7.x.0/config/elasticsearch.yml
<br />below line 37: `#path.logs: /path/to/logs`
<br />add: `xpack.ml.enabled: false`
<br /><br />5) start Elasticsearch
<br />`cd elasticsearch-7.x.0/bin`
<br />`./elasticsearch`
<br />6) Test your local elasticsearch server on browser: http://127.0.0.1:9200/

### 2. Get your local openFEC repo ready
a) Check out dev branch
<br />b) enter virtual env
<br />c) point to dev db

### 3. Create es-index, alias, mapping (run commands on terminal)
a) create index: docs
<br />`./manage.py create_docs_index`
<br />b) create index: archived_murs
<br />`./manage.py create_archived_murs_index`

### 4. Check you local Elasticsearch resources on browser
a) two indexes : http://localhost:9200/_cat/indices?v
<br />b) aliases under each index: http://localhost:9200/_aliases?pretty
<br />c) mappings under each index: http://localhost:9200/_mappings

### 5. Run: upload single archived MUR on terminal:
a) set DEBUG mode: uncomment webservices/legal_docs/archived_murs.py line 17)
<br />b) Run command to upload a single archived MUR on terminal:
<br />`python manage.py load_archived_murs -m 179`
<br />`python manage.py load_archived_murs -m 1252`
<br /><br />Check the MURs you just upload from browser:
<br />(total archived_murs count:)
http://localhost:9200/archived_murs/_count?q=:
<br />(single pdf:)
http://localhost:9200/archived_murs/murs/mur_179/?pretty
<br />(multi pdf:)
http://localhost:9200/archived_murs/murs/mur_1252/?pretty

### 6. Run: upload all archived MURs on terminal:
(take about 3.5 hours locally, you can ctr+c to stop any time)
<br />`python manage.py load_archived_murs`
<br />(total archived murs: 4448)