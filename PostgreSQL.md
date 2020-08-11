# Install and configure PostgreSQL

To install PostgreAQL, run the following command on Terminal of your Ubuntu machine:
```
sudo apt-get install -y postgresql
```
To make sure that PostgreSQL is installed, simply type this command in terminal to check the existing database:
```
sudo -u postgres psql -l
```
After running the previous command, you should see something like picture below. <ins>Note:</ins> This is the screenshot we got after loading the database in it. Yours might not have anything in it. <br/>
![](https://github.com/stunnashadez/3220Project/blob/master/Phase%203/Proof%20of%20Concepts/PostgresSQL.png)<br/>
Check that the encoding of databases is `UTF8`, if not internationalisation may be a problem. Since changing the encoding of PostgreSQL may mean deleting existing databases, it is suggested that this is fixed before continuing with the CKAN install.
```
sudo -u postgres createuser -S -D -R -P ckan_default
```
Create a new PostgreSQL database, called ckan_default, owned by the database user you just created:
```
sudo -u postgres createdb -O ckan_default ckan_default -E utf-8
```

<!--https://docs.ckan.org/en/2.8/maintaining/installing/install-from-package.html-->