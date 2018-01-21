Instead of our simple `cat('Your first R script executed by Apache!')` from [step 2](https://github.com/alexvpickering/handlr/wiki/2--Setup-Apache-to-run-R-functions), lets setup rApache to pass requests to `handlr`:

`sudo vi /var/www/R/entry.R`

Now paste the following:

```R
setHeader(header = "X-Powered-By", value = "rApache")

# read R environmental variables (file created in next step)
# see e.g. authr .Renviron template authr::open_templates()
readRenviron('/var/www/R/.Renviron')

# functions exported by 'packages' can be used as endpoints
packages <- 'your_package'


# try to pass request to handlr
tryCatch(
  handlr::handle(SERVER, GET, packages),

  # if an error occurs send it as the response
  error = function(e) {setStatus(500L); print(e)}
)

# SERVER, GET, DONE, and setStatus are created by rApache
DONE
```

[rApache documentation](http://rapache.net/manual.html#Installation) on variables/functions