We use a Celery worker and celery beat for tasks that require cron jobs or need queues to maintain performance. We have a nightly update process that sends message to Slack on success and downloads can be very large and are processed from a queue. 

To test the tasks, We need modify the `webservices/tasks/__init__.py` file temporarily.
- Comment out these lines (about line 61-66)
```
 # broker_use_ssl={
    #     'ssl_cert_reqs': ssl.CERT_NONE,
    # },
    # redis_backend_use_ssl={
    #     'ssl_cert_reqs': ssl.CERT_NONE,
    # },
```
- Change line 81
```
'url': redis_url() + “?ssl=true",
```
to
```
'url': redis_url(),
```
 
These tasks are in the [tasks folder](https://github.com/18F/openFEC/tree/develop/webservices/tasks).  

## 1. Set up Redis, Celery-beat, Celery-worker, fec-api, fec-cms on local
**Open Terminal #1---Redis server** 
- start redis sever in any location, don't need run into Python virtual env. 
```
redis-server
```
**Open Terminal #2---Cloud.gov foundry** 
- Login Cloud.gov foundry and get AWS s3 bucket credentials and user-provided credentials. 
```
cf login --sso
cf target -s <space>
cf env api
```
- Look for the s3 service named 'fec-s3-api' 
```
export AWS_ACCESS_KEY_ID="xxxxx"
export AWS_SECRET_ACCESS_KEY="xxxxx"
export AWS_PUBLIC_BUCKET="xxxxx"
export AWS_DEFAULT_REGION="xxxxx"
```
- Test download:
```
export FEC_DOWNLOAD_API_KEY="xxxxx"
```
- Test cron jobs to send Slack message:
```
export SLACK_HOOK="xxxxx"
```
**Open Terminal #3---celery-beat** 
- Only for testing cron jobs
- Go to openFEC repo and active Python virtual env
```
pip install -r requirements.txt
pyenv activate <virtual_env>
celery beat --app webservices.tasks --loglevel INFO
```
- Make sure message shows on terminal: INFO/MainProcess] beat: Starting...

**Open Terminal #4---celery-worker**
- Go to openFEC repo and active Python virtual env
- Export the necessary AWS variables that get from Terminal #2
```
pyenv activate <virtual_env>
export AWS_ACCESS_KEY_ID="xxxxx"
export AWS_SECRET_ACCESS_KEY="xxxxx"
export AWS_PUBLIC_BUCKET="xxxxx"
export AWS_DEFAULT_REGION="xxxxx"
export FEC_DOWNLOAD_API_KEY="xxxxx"
export SLACK_HOOK="xxxxx"
```
- For testing download, set SQLA_CONN
```
export SQLA_CONN=<space db connection>
```
- For testing cron job, set SQLA_CONN to your local db and make sure your cfdm_test has sample data and all MVs
```
export SQLA_CONN=<your local db connection>
```
- Start Celery-worker,  
```
celery worker --app webservices.tasks --loglevel INFO
```
- Make sure message shows on terminal: Connected to redis://localhost:6379/0
if you don't see this message which means Redis connection fail.

**Open Terminal #5---fec-api (openFEC repo)**
- Go to openFEC repo and active Python virtual env
- Export the necessary AWS variables that get from Terminal #2
```
pyenv activate <virtual_env>
export AWS_ACCESS_KEY_ID="xxxxx"
export AWS_SECRET_ACCESS_KEY="xxxxx "
export AWS_PUBLIC_BUCKET="xxxxx"
export AWS_DEFAULT_REGION="xxxxx"
export FEC_DOWNLOAD_API_KEY="xxxxx"
export SLACK_HOOK="xxxxx"
export SQLA_CONN=<space db connection>
./manage.py runserver
```
**Open Terminal #6---fec-cms**
- Go to fec-cms repo and active Python virtual env
- Export the necessary env variables and points to local api.
```
export DATABASE_URL=postgresql://:@/cfdm_cms_test
export FEC_API_URL=http://localhost:5000
export FEC_WEB_API_KEY_PRIVATE=xxxxx
export FEC_WEB_API_KEY_PUBLIC=xxxxx
export FEC_FEATURE_HOME_MAP=1&&export FEC_FEATURE_HOME_BARCHARTS=1&& export FEC_FEATURE_AGGR_TOTS=1
export FEC_CMS_ENVIRONMENT=LOCAL

./manage.py runserver
```
## 2. Test tasks
**Test download function**
- Go to http://127.0.0.1:8000 and get the data you want to download
- click “Export”  button.
- examples:
http://127.0.0.1:8000/data/disbursements/?data_type=efiling&committee_id=C00702944
http://127.0.0.1:8000/data/disbursements/?data_type=efiling&committee_id=C00437889&disbursement_description=meal

**Test cron jobs**
- modify webservices/task/__init__.py to different schedule.

**Test Slack message**
- Modify webservices/tasks/refresh.py or webservices/tasks/legal_docs.py
#bots —> #test-bot
 
(Keep in mind you will delete the download bucket if you give it the AWS info, so if you are not testing that aspect of the code you might just want to comment it out.) 

