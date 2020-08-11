# How to Create and Manage Datasets
## Introduction
The CKAN DataStore extension provides an ad hoc database for storage of structured data from CKAN resources. Data can be pulled out of resource files and stored in the DataStore.

When a resource is added to the DataStore, you get:
- Automatic data previews on the resource’s page, using the [Data Explorer extension](https://docs.ckan.org/en/latest/maintaining/data-viewer.html#data-explorer)
- [The DataStore API](https://docs.ckan.org/en/latest/maintaining/datastore.html#the-datastore-api): search, filter and update the data, without having to download and upload the entire data file

## Setting up the DataStore

### 1. Enable the plugin
Add the `datastore` plugin to your CKAN config file:
```
ckan.plugins = datastore
```

### 2. Set-up the database
The DataStore requires a separate PostgreSQL database to save the DataStore resources to.

List existing databases:
```
sudo -u postgres psql -l
```
Check that the encoding of databases is `UTF8`, if not internationalisation may be a problem. Since changing the encoding of PostgreSQL may mean deleting existing databases, it is suggested that this is fixed before continuing with the datastore setup.

#### Create users and databases
Create a database_user called datastore_default. This user will be given read-only access to your DataStore database in the [Set Permissions](https://docs.ckan.org/en/latest/maintaining/datastore.html#set-permissions) step below:
```
sudo -u postgres createuser -S -D -R -P -l datastore_default
```
Create the database (owned by ckan_default), which we’ll call datastore_default:
```
sudo -u postgres createdb -O ckan_default datastore_default -E utf-8
```

#### Set URLs
Once the DataStore database and the users are created, the permissions on the DataStore and CKAN database have to be set. CKAN provides a ckan command to help you correctly set these permissions.

If you are able to use the `psql` command to connect to your database as a superuser, you can use the `datastore set-permissions` command to emit the appropriate SQL to set the permissions.

For example, if you can connect to your database server as the `postgres` superuser using:
```
sudo -u postgres psql
```
Then you can use this connection to set the permissions:
```
ckan -c /etc/ckan/default/ckan.ini datastore set-permissions | sudo -u postgres psql --set ON_ERROR_STOP=1
```
If your database server is not local, but you can access it over SSH, you can pipe the permissions script over SSH:
```
ckan -c /etc/ckan/default/ckan.ini datastore set-permissions | ssh dbserver sudo -u postgres psql --set ON_ERROR_STOP=1
```
If you can’t use the `psql` command in this way, you can simply copy and paste the output of:
```
ckan -c /etc/ckan/default/ckan.ini datastore set-permissions
```
into a PostgreSQL superuser console.

## 3. Test the set-up
The DataStore is now set-up. To test the set-up, (re)start CKAN and run the following command to list all DataStore resources:
```
curl -X GET "http://127.0.0.1:5000/api/3/action/datastore_search?resource_id=_table_metadata"
```
This should return a JSON page without errors.

To test the whether the set-up allows writing, you can create a new DataStore resource. To do so, run the following command:
```
curl -X POST http://127.0.0.1:5000/api/3/action/datastore_create -H "Authorization: {YOUR-API-KEY}" -d '{"resource": {"package_id": "{PACKAGE-ID}"}, "fields": [ {"id": "a"}, {"id": "b"} ], "records": [ { "a": 1, "b": "xyz"}, {"a": 2, "b": "zzz"} ]}'
```
Replace `{YOUR-API-KEY}` with a valid API key and `{PACKAGE-ID}` with the id of an existing CKAN dataset.

A table named after the resource id should have been created on your DataStore database. Visiting this URL should return a response from the DataStore with the records inserted above:
```
http://127.0.0.1:5000/api/3/action/datastore_search?resource_id={RESOURCE_ID}
```
Replace `{RESOURCE-ID}` with the resource id that was returned as part of the response of the previous API call.

You can now delete the DataStore table with:
```
curl -X POST http://127.0.0.1:5000/api/3/action/datastore_delete -H "Authorization: {YOUR-API-KEY}" -d '{"resource_id": "{RESOURCE-ID}"}'
```
To find out more about the DataStore API, see [The DataStore API](https://docs.ckan.org/en/latest/maintaining/datastore.html#the-datastore-api).

<!--https://docs.ckan.org/en/latest/maintaining/datastore.html-->