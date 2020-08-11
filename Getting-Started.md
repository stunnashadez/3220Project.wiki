# Introduction to Open Data Access Portal

## Our Experience
Before we start to explain how to set up CKAN environment and how you can utilize to your use, we would like to tell you our experience with CKAN API. At the beginning of iteration cycle 3, we tried to installing CKAN onto Ubuntu 20.04 64-bit on Oracle VM VirtualBox but it ended up not working on our favor since CKAN works best on either Ubuntu 16.04 64-bit or Ubuntu 14.04 64-bit (preferably Ubuntu 16.04 64-bit). Installation would not began without turning off few of Ubuntu's functionalities, but after turning them off Ubuntu started to consume more CPU, memory, and disk space of our lost PC. Therefore, we ended up setting up our Linux environment on our school's Computer Science department's server which allowed to have more CPU, memory and disk space. Therefore, highly recommend you find a server, set up Ubuntu 16.04 64-bit on Oracle VM VirtualBox and simply follow our steps to set install CKAN.

## Setting up CKAN
We highly recommend you to follow [this](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-package.html) guide to install CKAN on Ubuntu 16.04 64-bit. This [guide](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-package.html) was found on official [CKAN website](https://docs.ckan.org/en/2.9/) which guides users to the installation and any issues the users may face while working with it. This installation gude will also help you install and configure [PostgreSQL](https://www.postgresql.org/), which you will need to store the datasets into its database, as well as [Solr](https://lucene.apache.org/solr/), which will be used with CKAN API to index, query, map, rank so that we can search the all the datasets.<br/>
P.S. You can check out the demo of CKAN that they provide on their website. Click [here](https://demo.ckan.org/) to check it out.


<!-- -> key points to mention (in progress)
- how to set up CKAN on Ubuntu
- Solr admin http://localhost:8983/solr/admin/. user solr with CKAN api to index, query, map, rank and search the datasets
- set up database with PostgreSQL to store data sets -->