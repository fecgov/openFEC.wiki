# Overview

In times of high load, the best course of action may be to create an additional database read replica instance and connect it to the API

# Steps

- Create the replica by making a pull request to the `fec-infrastructure` repo ([Example PR](https://github.com/fecgov/fec-infrastructure/pull/80/files))

- Tag a reviewer on the database team 

- Reviewer will enable the changes in CircleCI, merge your PR, and let you know when the replica has finished being created in RDS

- Update the API's environmental variables with the credential string for the new read replica ([Instructions](https://github.com/fecgov/openFEC/wiki/Switch-out-cf-environment-variables))

- Rebuild the API in CircleCI for the environmental variables to take effect