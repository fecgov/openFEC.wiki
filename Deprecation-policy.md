# Deprecation and breaking change policy
Occasionally the Federal Election Commission (FEC) will decide to deprecate or make a breaking change to an API endpoint, feature or service.

If a replacement will be provided, the FEC will make the replacement available before beginning the deprecation process. The deprecation process happens in steps:
1. We send an email to known customers letting them know we are planning to deprecate an API endpoint, feature or service.
1. Approximately 30 days before we deprecate the API endpoint, feature or service, we send a reminder email.
1. At least 60 days after the initial email, we shut down access to the deprecated API endpoint, feature or service.

Here’s an example:
First, the FEC determines `/ordinary_endpoint/` is not serving customers as well as `/improved_endpoint/` will. We have decided to replace `/ordinary_endpoint/` entirely with `/improved_endpoint/`. First, we make `/improved_endpoint/` available. Next, we will notify **known users** (in the past three months, identified in the API umbrella) for the pending deprecation. The deprecation is for October 15. We send our first notification to known users on August 16 and state:
* we are deprecating `/ordinary_endpoint/`
* `/improved_endpoint/` is the replacement
* On October 15 access to `/ordinary_endpoint/` will end.

On September 15 we send a reminder email containing the same information as the original email. On October 15, we shut down access to `/ordinary_endpoint/`.

Example text:
 
>This email provides information about changes to the Federal Election Commission’s (FEC) API, openFEC. We are contacting you because an API key associated with your email address accessed a /committee/ endpoint sometime during the past three months. On December 20, the FEC will deprecate nine endpoints. Those endpoints to be deprecated and their replacements are listed in the table below.
 
>Should you have any questions, please contact APIinfo@fec.gov.
