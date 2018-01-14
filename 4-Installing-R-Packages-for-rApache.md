By default, R installs packages in the first value of `.libPaths()` and can find packages in all `.libPaths()`.

Apache is run as user `www-data` and cannot find packages installed in a different, user-specific library. As such, its best to install packages for rApache in `/usr/local/lib/R/site-library`. To do so:

```
# need write permission for the desired directory
sudo R
install.packages('jsonlite', lib='/usr/local/lib/R/site-library')
q('no')
```

`devtools` is useful for installing packages that we are developing on github
`sys` allows us to run our api endpoints inside R processes with defined resource limits

```
# devtools dependencies
sudo apt install libssl-dev
sudo apt install libcurl4-openssl-dev

sudo R
install.packages('devtools', lib='/usr/local/lib/R/site-library')
install.packages('sys', configure.vars = 'NO_APPARMOR=1', lib='/usr/local/lib/R/site-library')
q('no')
```


