# Install and configure Solr

Install Solr by running following command in Terminal of your Ubuntu machine:
```
sudo apt-get install -y solr-jetty
```
The installation will take along time but at the end of it, you should see something similar to this:
```
* Not starting jetty - edit /etc/default/jetty (or /etc/default/jetty8) and change NO_START to be 0 (or comment it out).
```
CKAN uses Solr as its search platform like we explained in our report as well as [Getting Started](https://github.com/stunnashadez/3220Project/wiki/Getting-Started) page, and uses a customized Solr schema file that takes into account CKAN’s specific search needs. Now that we have CKAN installed, we need to install and configure Solr.
## 1.
Edit the Jetty configuration file (`/etc/default/jetty8` or `/etc/default/jetty`) and change the following variables:
```
NO_START=0            # (line 4)
JETTY_HOST=127.0.0.1  # (line 16)
JETTY_PORT=8983       # (line 19)
```
Now, we will need to restart Jetty.<br/>
For Ubuntu 16.04:
```
sudo service jetty8 restart
```
For Ubuntu 14.04:
```
sudo service jetty restart
```
You should now see a welcome page from Solr if you open http://localhost:8983/solr/ in your web browser (replace localhost with your server address if needed).
## 2.
Replace the default schema.xml file with a symlink to the CKAN schema file included in the sources.
```
sudo mv /etc/solr/conf/schema.xml /etc/solr/conf/schema.xml.bak
sudo ln -s /usr/lib/ckan/default/src/ckan/ckan/config/solr/schema.xml /etc/solr/conf/schema.xml
```
Restart Solr. <br>
For Ubuntu 16.04:
```
sudo service jetty8 restart
```
For Ubuntu 14.04:
```
sudo service jetty restart
```
Check that Solr is running by opening http://localhost:8983/solr/ after restarting.
## 3.
Finally, change the [solr_url](https://docs.ckan.org/en/2.8/maintaining/configuration.html#solr-url) setting in your [CKAN configuration file](https://docs.ckan.org/en/2.8/maintaining/configuration.html#config-file) (`/etc/ckan/default/production.ini`) to point to your Solr server, for example:
```
solr_url=http://127.0.0.1:8983/solr
```
After following the steps, you should be able to see the following screenshot on your browswer:
![](https://github.com/stunnashadez/3220Project/blob/master/Phase%203/Proof%20of%20Concepts/solr.png)
