This is an example of how you add a new data endpoint to the API. I will use the RAD endpoint as an example. This procedure may change as the API evolves.

### Create a branch for your work
checkout the most recent develop branch and create a branch for your work:

 ```
git checkout develop
git pull origin 
git flow feature start the-name-of-your-feature
```

### Make ofec_ view or materialized view
The website data is usually a mix of FEC data tables. The most common approach to creating a new data resource is creating a materialized view. we preface the resources we make with `ofec_` so you can tell the resources serves the website. We refresh our views nightly.

We manage our views with flyway migrations. Write your new view by looking at the number of the most recent [migration](https://github.com/18F/openFEC/tree/develop/data/migrations). You will want to add your work in a new file that starts with "V" then the next integer after the last migration and the discription of your file. For example, if the most recent migration is called 
`V00556__add_important_table.sql` then you should name your file something like `V00556__add_RAD_contact_view.sql`. Grant owner to fec and permissions to fec_read roles.

If you create a view that has another view depending on it, you will want to add the dependency to the manage.py function and flow.py
https://github.com/18F/openFEC/blob/develop/manage.py#L289
https://github.com/18F/openFEC/blob/develop/webservices/flow.py

When you are creating new resources:
 - Make sure all the names are human readable and consistent with the names in other public facing resources.
 - Make sure there is an unique index, that is required for updating the materialized view without downtime.
 - Create the resources in `/sql_updates` will make the script part of the `manage.py schema_updates` command.
 - If you need to recreate make sure your resource ends in `_tmp` we use that naming convention to create new resources before drop cascading the current resources and renaming them so they do not end in _tmp.
 - Add indexes to sortable and filterable columns.
 - Full text fields need ts-vector
 - If your table or view has dependencies on another table, add that to `webservices/flow.py` that is what will 
 - [example file](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/data/sql_updates/rad_analyst.sql)

### Make model
A models are the the source of information about your data for Python. It defines the fields and behaviors of an object. An API endpoint can be made of one or more models.

 - Describe column to sqlalchemy 
 - Add documentation 
 - Mark which columns have been indexed
 - [example file](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/common/models/rad_analyst.py)
 - Add to _init_ if making a new file. This is what we use for imports elsewhere.
 - [example _init_](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/common/models/__init__.py#L14)

### Make args
Arguments are where we define what fields can be sortable and filterable.

 - Fields must have been indexed in the table to be sortable
 - Assign the right field types
 - [example args](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/args.py#L524)

### Make schemas 
Schemas are used to format the data served from the API.

 - You can derive a schema from the model
 - Make a page schema to enable pagination 
 - Exclude tsvector columns, these are handled separately in the resource
 - [example schemas](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/schemas.py#L486)

### Make resource
Resources handle the logic for the API. The following example is from our newer endpoints that inherits from an extensive base class. These are easier to build and extend. Note that some of the older endpoints have more custom code in them. 

 - Add new tag if needed in spec.py
 - [spec example](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/spec.py#L68)
 - Add filters
 - [example file](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/resources/rad_analyst.py)

### Add URL
Now, you can add a url for your resource. 

 - In rest.py, add import
 - [example import](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/rest.py#L43)
 - Add resource url
 - [example url](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/rest.py#L176)
 - Register model so it shows up in docs
 - [example register](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/rest.py#L271)

### Make a test
Test make sure we don't break features as the code evolves.

 - Make a factory 
 - [example factory](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/tests/factories.py#L296)
 - Test key functionality
 - [example tests](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/tests/test_filing_resources.py)
 - Also make sure the data is in subset.dump

### Create a pull request
Someone on the team will do a check of your code for logic and style review and then pull down your code to try it out locally. Once it has been approved it will be merged into master.