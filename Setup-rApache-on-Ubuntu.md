###  Pre-requisites
* aws ec2 instance (or similar) running Ubuntu 16.04
* Port 80 is open


###  Install Apache and rApache

```
sudo apt update
sudo apt install apache2
```

```
sudo add-apt-repository ppa:opencpu/rapache
sudo apt-get update
sudo apt-get install libapache2-mod-r-base
```

To print tail of Apache error logs (useful for debugging):
```
tail /var/log/apache2/error.log
```

The R installed by rApache is out of date. To update R:

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
sudo add-apt-repository 'deb [arch=amd64,i386] https://cran.rstudio.com/bin/linux/ubuntu xenial/'
sudo apt-get update
sudo apt-get install r-base
```

###  Add and Enable Site

```
sudo touch /etc/apache2/sites-available/example.conf
sudo vi /etc/apache2/sites-available/example.conf
```

Press `i` to enter insert mode then paste the following:

```apache
# this loads the rApache module that is required for subsequent rApache directives
LoadModule R_module /usr/lib/apache2/modules/mod_R.so

# <Location> defines behavior for urls
<Location /RApacheInfo>
        # r-info is an rApache directive
        SetHandler r-info
</Location>
```
save and exit by typing `esc:wq` and hitting enter

To enable the new site run:

```
# this creates a symbolic link in /etc/apache2/sites-enabled/
sudo a2ensite example

# tells Apache to re-read config files
sudo service apache2 reload
```

Open your browser and navigate to http://<your_domain_name_or_ip_address>/RApacheInfo

You should see something like [this](http://rapache.net/RApacheInfo.html). If you got this far congratulations!

Further Reading
------
* [Intro to Apache](https://www.digitalocean.com/community/tutorials/how-to-configure-the-apache-web-server-on-an-ubuntu-or-debian-vps)
* [rApache Documentation](http://rapache.net/manual.html#Installation)
