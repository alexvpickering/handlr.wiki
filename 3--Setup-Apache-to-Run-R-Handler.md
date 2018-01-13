### Directory/Script Setup

Create the R file that will be run by Apache:
```bash
sudo mkdir /var/www/R
sudo touch /var/www/R/entry.R
sudo vi /var/www/R/entry.R
```
Type `i` to enter insert mode and paste the following:

```R
cat('Your first R script executed by Apache!')
```

Save and exit by typing `esc:wq` and hitting enter.

### Apache Setup
We now need to tell Apache to run this script when a desired url is visited. To do this, we edit the `example.conf` site we previously setup:

```
sudo vi /etc/apache2/sites-enabled/example.conf
```

Change it to the following:

```apache
# this loads the rApache module that is required for subsequent rApache directives
LoadModule R_module /usr/lib/apache2/modules/mod_R.so

# <Location> defines behavior for urls
<Location /handlr>
        # r-handler is an rApache directive
        # it specifies that we want to run a R file
        SetHandler r-handler

        # RFileHandler specifies the file to run
        RFileHandler /var/www/R/entry.R
</Location>
```

Save and exit and reload the configuration by running `sudo service apache2 reload`. If you navigate to http://<your_server_ip_or_domain_name>/handlr you should see our `cat` message.

