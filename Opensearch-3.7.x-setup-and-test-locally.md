### 1. Install opensearch 3.7.x locally (The minimum supported JDK version is JDK 21)
1) Install jdk@21
<br /> run: `brew install openjdk@21`

2) Check java version
<br /> run: `java -version`
<br /> openjdk@27 sample output shown as below:
  ```
   openjdk version "27.0.1.1" 2026-11-17
   OpenJDK Runtime Environment Homebrew (build 27.0.1.1)
   OpenJDK 64-Bit Server VM Homebrew (build 27.0.1.1, mixed mode, sharing)
  ```

3) Add/update openjdk path in bash_profile
<br /> run: `export OPENSEARCH_JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home`


4) Install opensearch**: Two versions available depending on Mac chip:

   **For M1/M2 (ARM64)chips**: 
    <br /> run: `curl -L -O https://artifacts.opensearch.org/releases/bundle/opensearch/3.7.0/opensearch-3.7.0-linux-arm64.tar.gz`
    <br /> run: `tar -zxf opensearch-3.7.0-linux-arm64.tar.gz`
    <br /> run: `cd opensearch-3.7.0`
    <br /> run: `cd bin`

   **For Intel-based Macs(x64)chips**: 
    <br /> run: `curl -L -O https://artifacts.opensearch.org/releases/bundle/opensearch/3.7.0/opensearch-3.7.0-linux-x64.tar.gz`
    <br /> run: `tar -zxf opensearch-3.7.0-linux-x64.tar.gz`
    <br /> run: `cd opensearch-3.7.0`
    <br /> run: `cd bin`

5) Add the following to opensearch.yml file:
    <br />`plugins.security.disabled: true`

6) Start opensearch service: 
<br /> run: `./opensearch` 

7) Test opensearch service. Copy the following url on a browser
<br /> run: `http://127.0.0.1:9200/`

### 2. Setup openFEC repo environment 
1) Check out **develop** branch
<br /> run: `git checkout develop`
2) Create and activate a new virtual environment 
<br /> run: `pyenv virtualenv <venv name>`
<br /> run: `pyenv activate <venv name>`
3) Install project requirements
<br /> run: `pip install -r requirements.txt` && `pip install -r requirements-dev.txt`
4) Set SQLA_CONN to **dev** db
<br /> run: export SQLA_CONN= $ provide the connection string for postgres dev database $
5) Delete old node_modules
<br /> run: `rm -rf node_modules`
6) Install node dependencies
<br /> run: `npm i` && `npm run build`


### 3. Create indexes, aliasas and index mappings commands
1) Create index 'xxxx_index' and two aliases ('xxxx_alias' and 'search_alias')
<br />ex1: run: `python cli.py create_index case_index`
<br />ex2: run: `python cli.py create_index ao_index`
<br />ex3: run: `python cli.py create_index arch_mur_index`
<br />ex3: run: `python cli.py create_index rm_index`

### 4. Display opensearch resources commands
1) Display index and alias:
<br />Inside a terminal window run: `python cli.py display_index_alias`
<br />Use browser, copy url: `http://localhost:9200/_cat/indices?v`
<br />Use browser, copy url: `http://localhost:9200/_aliases?pretty`
2) Display mappings:
<br />Inside a terminal window: 
<br />ex1: run: `python cli.py display_mapping case_index`
<br />ex2: run: `python cli.py display_mapping ao_index`
<br />ex3: run: `python cli.py display_mapping arch_mur_index`
<br />ex3: run: `python cli.py display_mapping rm_index`
<br />Use browser, copy url: http://localhost:9200/_mappings

### 5. Delete an index and its alias
<br />ex1: run: `python cli.py delete_index case_index`
<br />ex2: run: `python cli.py delete_index ao_index`
<br />ex3: run: `python cli.py delete_index arch_mur_index`
<br />ex3: run: `python cli.py delete_index rm_index`

### 6. Upload legal documents to local opensearch server
Notes:
<br />a)The legal PDF files will not upload to the S3 bucket when running locally because there is no S3 connection in the local environment. Ignore any related warning messages.
<br />b)You can un-comment this line (`logger.setLevel(logging.DEBUG)`) on the top of each upload python file to enable DEBUG mode.
<br />c)All document types (OS mapping type) under index 'case_index':   
    `'murs',`
    `'adrs',`
    `'admin_fines',`
<br />d)All document types (OS mapping type) under index 'ao_index':   
    `'advisory_opinions',`
    `'statutes'`
<br />e)The document type (OS mapping type) under index 'arch_mur_index':
    `'murs'`
<br />e)The document type (OS mapping type) under index 'rm_index':
    `'rulemakings'`

<br /><br />1) Upload AO (advisory_opinions.py)
<br />`python cli.py load_advisory_opinions YYYY-MM`
<br />(this command will load AO docs from YYYY-MM to current time)
<br />ex: run: `python cli.py load_advisory_opinions 2020-03`
<br />Test on browser: http://localhost:9200/ao_index/_doc/2020-03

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

<br /><br />7) Upload rulemakings (rulemakings.py)
<br />`python cli.py load_rulemakings` (upload all rulemakings docs)
<br />`python cli.py load_rulemakings <rm_no>` (upload single rulemaking doc)
<br />ex: `python cli.py load_rulemakings 2021-01`
<br />Test on browser: 

<br /><br />8)Show the type of analyzer set on an index: `http://localhost:9200/<index_name>/_settings`
<br />ex: http://localhost:9200/case_index/_settings
<br />ex: http://localhost:9200/ao_index/_settings
<br />ex: http://localhost:9200/arch_mur_index/_settings
<br />ex: http://localhost:9200/rm_index/_settings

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

<br />3)Endpoint path: `/rulemaking/search/` (class: RulemakingSearch)
<br />http://127.0.0.1:5000/v1/rulemaking/search/
<br />http://127.0.0.1:5000/v1/rulemaking/search/?rm_no=2024-10

