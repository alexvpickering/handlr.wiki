By default, R installs packages in the first value of `.libPaths()` and can find packages in all `.libPaths()`.

Apache is run as user `www-data` and cannot find packages installed in a different, user-specific library. As such, its best to install packages for rApache in `/usr/local/lib/R/site-library`. To do so:

```
# need write permission for the desired directory
sudo R
install.packages('jsonlite', lib='/usr/local/lib/R/site-library')
```

