For things like what RDS, or api url an app points to we use a cf-service to safely hold our passwords. Here is how you would change a setting for the API on the feature space.

First dump the environment into a file
>     cf env api > feature.env.json

Then edit the file remove everything but the value of the credentials dictionary so your file looks like:
>     {
>          'secret_1': 'super-secret-password',
>          'secret_2': 'route-to-something'
>     }

Save your file and update the service:
>     cf uups fec-creds-feature -p feaure.env.json

You will be prompted to accept this, type yes
>     feaure.env.json> yes

Restage or redeploy for changes to take effect. Restaging can cause downtime so redeploy if you can.

Confirm changes took with
>     cf env api

Delete feaure.env.json and make sure you never check this file into version control.
