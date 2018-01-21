1. With `authr` we can bring user management to our `handlr` based API. This includes the endpoints `add_user`, `login_user`, `forgot_password`, and `reset_password`. It is also set up to use Amazon SES to send welcome and forgot password emails. To setup `authr`:

```R
sudo touch /var/www/R/.Renviron
sudo mkdir /var/www/R/email
sudo touch /var/www/R/email/vars.R
sudo touch /var/www/R/email/forgot_pw.txt
sudo touch /var/www/R/email/welcome.txt

# fill out the above files using the templates from authr:
authr::open_templates()
```

Make sure `/var/www/R/entry.R` sources the `.Renviron` file (see e.g. [step 4](https://github.com/alexvpickering/handlr/wiki/4-Setup-rApache-to-pass-requests-to-handlr))

* Sign up for Amazon SES [here](https://aws.amazon.com/ses/)
* For testing, verify emails [here](https://console.aws.amazon.com/ses/home?region=us-east-1#verified-senders-email)
* Get access key [here](https://console.aws.amazon.com/iam/home?#/security_credential)
* Instructions to request ability to email non-verified addresses are [here](http://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html)
