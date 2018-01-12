###  Add and Enable Site

```
sudo touch /etc/apache2/sites-available/handlr.conf
sudo vi /etc/apache2/sites-available/handlr.conf
```

Press `i` to enter insert mode then paste the following:

```
# this loads the rApache module that is required for subsequent rApache directives
LoadModule R_module /usr/lib/apache2/modules/mod_R.so

# <Location> defines behavior for urls
<Location /handlr>
        # RHandler specifies R function to handle incoming web requests
        # function specified is handle from package handlr
        RHandler handlr::handle
</Location>
```
save and exit by typing `esc:wq` and hitting enter

To enable the new site run:

```
# this creates a symbolic link in /etc/apache2/sites-enabled/
sudo a2ensite /etc/apache2/sites-available/handlr.conf

# tells Apache to re-read config files
sudo service apache2 reload
```

Open your browser and navigate to http://<your_domain_name_or_ip_address>/RApacheInfo