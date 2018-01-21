By default, R installs packages in the first value of `.libPaths()` and can find packages in all `.libPaths()`.

Apache is run as user `www-data` and cannot find packages installed in a different, user-specific library. As such, its best to install packages for `rApache` in `/usr/local/lib/R/site-library`. To do so:

```R
# need write permission for the desired directory
sudo R

# run this after starting R to install new packages for rApache
.libPaths('/usr/local/lib/R/site-library')

# used by handlr for defining resource limits for R endpoints
install.packages('sys', configure.vars = 'NO_APPARMOR=1')
q('no')
```

To install `handlr` and `authr`:

```R
# system dependencies
sudo apt install libssl-dev 
sudo apt install libcurl4-openssl-dev
sudo apt install libsodium-dev
sudo apt install libsasl2-dev

# install mongodb (used by authr as a user database)
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
sudo apt-get update
sudo apt-get install -y mongodb-org

sudo R
.libPaths('/usr/local/lib/R/site-library')

# for installing our api (R package) from github
install.packages('devtools')

# install handlr and authr
devtools::install_github(c('alexvpickering/handlr', 'alexvpickering/authr'))

q('no')
```