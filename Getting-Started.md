# Introduction to Open Data Access Portal

## Our Experience
Before we start to explain how to set up CKAN environment and how you can utilize to your use, we would like to tell you our experience with CKAN API. At the beginning of iteration cycle 3, we tried to installing CKAN onto Ubuntu 20.04 64-bit on Oracle VM VirtualBox but it ended up not working on our favor since CKAN works best on either Ubuntu 16.04 64-bit or Ubuntu 14.04 64-bit (preferably Ubuntu 16.04 64-bit). Installation would not began without turning off few of Ubuntu's functionalities, but after turning them off Ubuntu started to consume more CPU, memory, and disk space of our lost PC. Therefore, we ended up setting up our Linux environment on our school's Computer Science department's server which allowed to have more CPU, memory and disk space. Therefore, highly recommend you find a server and follow our steps to set up CKAN.

## Setting up CKAN



-> key points to mention (in progress)
- how to set up CKAN on Ubuntu
- Solr admin http://localhost:8983/solr/admin/. user solr with CKAN api to index, query, map, rank and search the datasets
- set up database with PostgreSQL to store data sets