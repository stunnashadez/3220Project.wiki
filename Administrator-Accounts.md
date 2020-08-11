# Managing Users 
## Introduction
Once you’ve finished [installing CKAN](https://github.com/stunnashadez/3220Project/wiki/Getting-Started) and configured [PostgreSQL](https://github.com/stunnashadez/3220Project/wiki/PostgreSQL) and [Solr](https://github.com/stunnashadez/3220Project/wiki/Solr), this section will walk you through getting started with your new CKAN website, including creating a CKAN sysadmin user, some test data, and the basics of configuring your CKAN site.

## Creating a sysadmin user
You have to use CKAN’s command line interface to create your first sysadmin user, and it can also be useful to create some test data from the command line. For full documentation of CKAN’s command line interface (including troubleshooting) see [Command Line Interface (CLI)](https://docs.ckan.org/en/latest/maintaining/cli.html).
![](https://github.com/stunnashadez/3220Project/blob/master/Phase%203/Proof%20of%20Concepts/Annotation%202020-08-11%20175136.jpg) <br/>
You have to create your first CKAN sysadmin user from the command line. For example, to create a new user called `seanh` and make him a sysadmin:
```
ckan -c /etc/ckan/default/ckan.ini sysadmin add seanh email=seanh@localhost name=seanh
```
You’ll be prompted to enter a password during account creation.<br/>
Or, if you already have an existing user, you could promote him to a sysadmin:
```
ckan -c /etc/ckan/default/ckan.ini sysadmin add seanh
```
For a list of other command line commands for managing sysadmins, run:
```
ckan -c /etc/ckan/default/ckan.ini sysadmin --help
```
Read the [Sysadmin guide](https://docs.ckan.org/en/latest/sysadmin-guide.html) to learn what you can do as a CKAN sysadmin.

<!--https://docs.ckan.org/en/latest/maintaining/getting-started.html -->