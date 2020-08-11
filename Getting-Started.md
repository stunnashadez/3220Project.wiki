# Introduction to Open Data Access Portal

## Our Experience
Before we start to explain how to set up CKAN environment and how you can utilize to your use, we would like to tell you our experience with CKAN API. At the beginning of iteration cycle 3, we tried installing CKAN onto Ubuntu 20.04 64-bit on Oracle VM VirtualBox but it ended up not working in our favor since CKAN works best on either Ubuntu 16.04 64-bit or Ubuntu 14.04 64-bit (preferably Ubuntu 16.04 64-bit). Installation would not began without turning off few of Ubuntu's functionalities, but after turning them off Ubuntu started to consume more CPU, memory, and disk space of our lost PC. Therefore, we ended up setting up our Linux environment on our school's Computer Science department's server which allowed to have more CPU, memory and disk space. Therefore, highly recommend you find a server, set up Ubuntu 16.04 64-bit on Oracle VM VirtualBox (if you need assistance in that, follow [this](https://www.youtube.com/watch?v=x5MhydijWmc) YouTube tutorial) and simply follow our steps below to set install CKAN and configure PostgreSQL and Solr. But if you need more help configuring PostgreSQL then click [here](https://github.com/stunnashadez/3220Project/wiki/PostgreSQL) and if need more help configuring Solr then click [here](https://github.com/stunnashadez/3220Project/wiki/Solr).

## Setting up CKAN and Configuring PostreSQL and Solr  
We highly recommend you to follow [this](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-package.html) guide to install CKAN on Ubuntu 16.04 64-bit. This [guide](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-package.html) was found on official [CKAN website](https://docs.ckan.org/en/2.9/) which guides users to the installation and any issues the users may face while working with it. This installation gude will also help you install and configure [PostgreSQL](https://www.postgresql.org/), which you will need to store the datasets into its database, as well as [Solr](https://lucene.apache.org/solr/), which will be used with CKAN API to index, query, map, rank so that we can search the all the datasets. <br/><br/>
Once you are done following the [guide](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-package.html), simply open Terminal on your Ubuntu machine and type the following command which will restart both Apache and Nginx:
```
sudo service apache2 restart
sudo service nginx restart
```
Now, that it is done, voilà, you can go ahead and open your browser and simply type http://localhost which should take you to the page that will look similar to this picture below.
![](https://github.com/stunnashadez/3220Project/blob/master/Phase%203/Proof%20of%20Concepts/CKANmain.png) <br/><br/>
P.S. You can check out the demo of CKAN that they provide on their website. Click [here](https://demo.ckan.org/) to check it out.

<!-- -> key points to mention (in progress)
- how to set up CKAN on Ubuntu
- Solr admin http://localhost:8983/solr/admin/. user solr with CKAN api to index, query, map, rank and search the datasets
- set up database with PostgreSQL to store data sets -->