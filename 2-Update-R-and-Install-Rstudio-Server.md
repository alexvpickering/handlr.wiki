### Update R 
The R installed by rApache is out of date. To update R:

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
sudo add-apt-repository 'deb [arch=amd64,i386] https://cran.rstudio.com/bin/linux/ubuntu xenial/'
sudo apt-get update
sudo apt-get install r-base
```

### Install R-studio Server

R-studio Server is useful for writing our R applications on the server. To install it:

```
sudo apt-get install gdebi-core
wget https://download2.rstudio.org/rstudio-server-1.1.383-amd64.deb
sudo gdebi rstudio-server-1.1.383-amd64.deb
sudo rm rstudio*
```

To be able to log in to Rstudio on our server, we need to create a user:

```
# follow prompts
sudo adduser rstudio
```

You should now be able to navigate to http://<your_servers_ip_or_domain_name>:8787 and login with the above user.

**Note:** port 8787 must be open to access rstudio server.
