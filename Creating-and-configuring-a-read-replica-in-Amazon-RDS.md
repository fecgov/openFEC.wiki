# Overview

This page describes the process for creating a replica in Amazon RDS.  For the purposes of the FEC project, we make use of a read replica(s) for managing all of our read traffic so that the source/parent databases can be free for updates at any time.  Due to the fact that we use PostgreSQL, our read replicas also make use of [streaming replication via write-ahead logs (WALs)](https://www.postgresql.org/docs/9.5/static/warm-standby.html#STREAMING-REPLICATION).  We'll cover the following:

1. Preparing for a read replica
2. Creating the read replica
3. Configuring the read replica
4. Testing the read replica

For more information, you can also read about PostgreSQL read replicas in the [Amazon RDS documentation](http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html#USER_ReadRepl.PostgreSQL).

There is also a GitHub issue that has some conversation [around this process](https://github.com/18F/openFEC/issues/1415).

# Preparing for a read replica

There is only one thing that you need to take care of before you create a read replica.  Backups for the source/parent database instance must be enabled in order for a replica to work.  If they are not already enabled, you must go into the Amazon RDS console, find the database instance that you'd like to work with, and enable backups.  When you've found the database instance you'd like to work with, open the details by clicking on the drop down arrow at the left of the instance name and a small pane will appear with three buttons on the bottom.  Click on the `Instance Actions` button to open a menu and then click on `Modify` in it.

A new screen will open with the instance configuration.  Scroll down toward the bottom to the `Backup` section and provide some settings to enable automatic backups that are sensible for your project needs.  Once you've adjusted the settings to your liking, be sure to check the `Apply Immediately` checkbox.  Now click on the `Continue` button and then click on `Modify Instance` in the next screen to confirm the settings.

With backups now in place, you can create a read replica.

# Creating the read replica

In the Amazon RDS console, find the database instance that you would like to create a read replica for.  Open the details by clicking on the drop down arrow at the left of the instance name and a small pane will appear with three buttons on the bottom.  Click on the `Instance Actions` button to open a menu and then click on `Create Read Replica` in it.

A new screen will open and most of the options and information will be filled in with the correct information copied over from the source/parent database.  One of the fields you will need to fill in is the `DB Instance Identifier*`.  Set it to a sensible name (we've been following the convention of copying the base of the source/parent instance name and attaching `-replica` to it).  Once you're finished, scroll down to the bottom and click on the `Create Read Replica` button.

You'll be taken to a confirmation page, so take one more look to make sure everything is correct and then click on the `Create Read Replica` button.  This will begin the process of creating the read replica.

# Configuring the read replica

When Amazon RDS finishes creating the read replica and the instance is available for use, you'll need to set two tags on it that we've been using for our other FEC database instances.  In the Amazon RDS console, find the read replica instance and open the details by clicking on the drop down arrow at the left of the instance name and a small pane will appear with three buttons on the bottom.  Click on the `Tags` button to go to a new screen with a bunch of information about the instance.  Scroll down to the bottom and click the `Add/Edit` tags button.

This will take you to a new screen to enter key/value pairs for tags.  Either copy the two tags used in any of the other FEC instances we have or ask a team member for the information to enter here.

Once the tags are entered, you'll also need to configure a CNAME route in order to connect to the read replica instance.  This is done through another AWS service called Route 53.  Before you switch gears though, go back to the read replica instance in the Amazon RDS console and expand the details menu.  On the left side of the panel that appears you'll see three small tabs; click on the `magnifying glass` tab to show the instance details.

In the new pane that appears, look for the `Write Endpoint` value.  If you hover your mouse over the value, which will look a web address of sorts, a tooltip will tell you if you double click it'll highlight the whole value.  Do this and copy the whole string as you'll need it later.

## Route 53 configuration for network connectivity

Now click on the Amazon AWS icon in the top left corner of the screen (the 3-D looking orange box), scroll down to the `Networking` section on the left side of the screen and click on `Route 53` to enter the AWS DNS management service, where you'll end up at the Route 53 dashboard.  On this screen, click on the `Hosted Zones` link in the left hand menu.

Please speak with a team member to identify the API domain name as that is what manages the RDS instance connections.  Once you know which domain to configure, click on it to be taken to the record sets management for it.  Click on the `Create Record Set` to open the creation form on the right-hand side of the screen.

Enter a sensible name for the database instance address, change the **Type** to `CNAME`, set the **TTL** to `60`, and paste in the writer endpoint you copied earlier into the **Value** box.  Leave the **Routing Policy** alone and click on the `Create` button when you're done to create the new database connection string.

# Testing the read replica

With the Route 53 configuration done we can now test the connection to the database.  Open a terminal/shell session and run `psql <connection string>`.  The `<connection string>` is identical to all of our existing connections except for the name portion that you set in the Route 53 record set.   Speak with a team member if you don't already know/have the other connection strings.  Grab one of them, change the base part of it to match the new read replica Route 53 record set name and use that instead.  You should connect right away, but if you don't, double check that your connection string is correct and that the Route 53 record set is configured correctly.

If the connection is successful, the read replica is now ready to be used by the API application.  Please view the [openFEC README.md](https://github.com/18F/openFEC/blob/develop/README.md) for more details on how to do this.