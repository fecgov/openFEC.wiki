This is an example of how you add a new data endpoint to the API. I will use the RAD endpoint as an example. This procedure may change as the API evolves.

### Make ofec_table 
 - Make sure all the names are human readable
 - Make sure there is an unique index
 - Add indexes to sortable and filterable columns
 - Full text fields need ts-vector
 - If your table or view has dependencies on another table, add that to webservices/flow.py
 - [example file](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/data/sql_updates/rad_analyst.sql)

### Make model
 - Describe column to sqlalchemy 
 - Add documentation
 - Mark which columns have been indexed
 - [example file](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/common/models/rad_analyst.py)
 - Add to _init_ if making a new file
 - [example _init_](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/common/models/__init__.py#L14)

### Make args
 - Fields must have been indexed in the table to be sortable
 - Assign the right field types
 - [example args](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/args.py#L524)

### Make schemas 
 - You can derive it from the models
 - Make a page schema to enable pagination 
 - Exclude tsvector columns, these are handled separately in the resource
 - [example schemas](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/schemas.py#L486)

### Make resource
 - Add new tag if needed in spec.py
 - [spec example](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/spec.py#L68)
 - Add filters
 - [example file](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/resources/rad_analyst.py)

### Add URL
 - In rest.py, add import
 - [example import](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/rest.py#L43)
 - Add resource url
 - [example url](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/rest.py#L176)
 - Register model so it shows up in docs
 - [example register](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/webservices/rest.py#L271)

### Make a test
 - Make a factory 
 - [example factory](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/tests/factories.py#L296)
 - Test key functionality
 - [example tests](https://github.com/18F/openFEC/blob/ed51a68a7f3084efeb52e1c469b852a321daca32/tests/test_filing_resources.py)
 - Also make sure the data is in subset.dump