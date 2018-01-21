Instead of our simple `cat('Your first R script executed by Apache!')` from [step 2](https://github.com/alexvpickering/handlr/wiki/2--Setup-Apache-to-run-R-functions), lets setup rApache to pass requests to `handlr`, which will run `rd3server::abcs`.

First install `rd3server`:
```R
sudo R
.libPaths('/usr/local/lib/R/site-library')
devtools::install_github('alexvpickering/rd3server')

```

Edit `/var/www/R/entry.R` as follows:

```R
setHeader(header = "X-Powered-By", value = "rApache")

# functions exported by 'packages' can be used as endpoints
packages <- 'rd3server'

# try to pass request to handlr
tryCatch(
  handlr::handle(SERVER, GET, packages),

  # if an error occurs send it as the response
  error = function(e) {setStatus(500L); print(e)}
)

# SERVER, GET, DONE, and setStatus are created by rApache
DONE
```

You should now be able to navigate to `http://<YOUR_DOMAIN_OR_IP_ADDRESS>/api/rd3server/abcs` which will send a GET request and return some randomly generated letters.

To see a live example go to `http://alexvpickering.com/rd3/` and click the image with `abc` in it.

[rApache documentation](http://rapache.net/manual.html#Installation) on variables/functions