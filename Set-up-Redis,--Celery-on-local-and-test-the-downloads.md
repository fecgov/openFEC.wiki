We use a Celery worker and celery beat for tasks that require cron jobs or need queues to maintain performance. We have a nightly update process that emails developers on success and downloads can be very large and are processed from a queue. 

These tasks are in the [tasks folder](https://github.com/18F/openFEC/tree/develop/webservices/tasks).  

# Testing queued tasks locally
You will need to run redis
```
redis-server
```
In a new terminal tab, you will want to run celery beat:
```
celery beat --app webservices.tasks --loglevel INFO
```

Before running the worker. Make sure you have the needed passwords. Look at cf env to get the passwords. You will need to export all the vars locally. Keep in mind you will delete the download bucket if you give it the AWS info, so if you are not testing that aspect of the code you might just want to comment it out. 

var that needs to be set to test slack and nightly refresh:
```
SLACK_HOOK
```

You will need AWS variables to test upload and download to s3. 
```
cf target -s <space>
cf env api
# Look for the s3 service named 'fec-s3-api'
export AWS_ACCESS_KEY_ID ="xxxxxxx"
export AWS_SECRET_ACCESS_KEY ="xxxxxxx"
export AWS_PUBLIC_BUCKET ="xxxxxxx"
export AWS_DEFAULT_REGION ="xxxxxxx"
```
**Be sure to set these in the window you're running celery worker as well as the API"

Now you are ready to run the celery worker:
```
celery worker --app webservices.tasks --loglevel INFO
```