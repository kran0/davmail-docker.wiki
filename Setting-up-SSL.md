# Setting up SSL for davmail-docker
From the [original davmail
docs](https://davmail.sourceforge.net/sslsetup.html): "SSL is not
necessary when DavMail is used in workstation mode, as communication
between clients and DavMail remain local. However, in server (shared)
mode e.g. with a smartphone connecting to DavMail over the internet,
you should make sure encryption is enabled."

This document will explain how to enable encryption, if you are using
the `davmail-docker` container. If you are lost, refer to the original
docs and the
[compose-sut.yaml](https://github.com/kran0/davmail-docker/blob/master/tests/compose-sut.yaml)
in this repo.

This wiki assumes that you are using the `docker-compose.yaml` file
specified in this repo, found
[here](https://github.com/kran0/davmail-docker/blob/master/docker-compose.yaml).

## Creating an SSL certificate.
The simplest way is to create a self-signed certificate. However, your
client might not like this, and will want an "official"
certificate. The [original
docs](https://davmail.sourceforge.net/sslsetup.html) explain how to do
this. You can get an official (not self-signed) certificate from
letsencrypt.

Important to note is that if you create an SSL certificate with a
significantly different JDK version than the Dockerfile uses, **it
will not work!** The `Dockerfile`
[uses](https://github.com/kran0/davmail-docker/blob/master/Dockerfile#L1)
OpenJDK 8 at time of writing, and therefore your `keytool` needs to
come from OpenJDK 8. See [this
issue](https://github.com/kran0/davmail-docker/issues/1). On Fedora,
this can be fixed by installing `openjdk-8-jre-headless`, instead of
`openjdk-18-jre-headless` or `openjdk-11-jre-headless`, f.e. These
packages might be named slightly differently in different package
managers, but the concept is the same.

If you are using `openssl` to convert an existing SSL certificate, be
sure to pass the `-legacy` flag.

Credits to the people who answered [this SO
question](https://stackoverflow.com/questions/69749925/java-lang-illegalargumentexception-parsealgparameters-failed-objectidentifier).

## Setting environment variables

The [davmail docs](https://davmail.sourceforge.net/sslsetup.html)
specify four DavMail settings to be set:

- `davmail.ssl.keystoreType=PKCS12`
- `davmail.ssl.keyPass=password`
- `davmail.ssl.keystoreFile=davmail.p12`
- `davmail.ssl.keystorePass=password`

keyPass and keystorePass is the password used. The docs (and this wiki
page) uses "password" as a default, but obviously you should change
that!

These variables should be set in your `docker-compose.yaml`. An
example `docker-compose.yaml` can be:

```yaml
#!/usr/bin/env -S docker-compose -f

services:
  davmail:
    image: kran0/davmail-docker:latest

# Some simple examples provided here, please see more in tests/compose-sut.yaml
    environment:
      - DAVMAIL_SERVER=true
      - DAVMAIL_CALDAVPORT=1080
      - DAVMAIL_IMAPPORT=1143
      - DAVMAIL_LDAPPORT=1389
      - DAVMAIL_POPPORT=1110
      - DAVMAIL_SMTPPORT=1025
      - DAVMAIL_ALLOWREMOTE=true
      - DAVMAIL_DISABLEUPDATECHECK=true
      - DAVMAIL_LOGFILEPATH=/dev/stdout
      - DAVMAIL_SSL_KEYSTORETYPE=PKCS12
      - DAVMAIL_SSL_KEYSTOREFILE=/etc/davmail/davmail.p12
      - DAVMAIL_SSL_KEYSTOREPASS=password
      - DAVMAIL_SSL_KEYPASS=password

    ports:
      - 1080:1080
      - 1143:1143
      - 1389:1389
      - 1110:1110
      - 1025:1025
    volumes:
      - /path/to/local/davmail:/etc/davmail
    restart: on-failure
```

In short: add the `DAVMAIL_SSL_*` parameters. Important to note here
is the `DAVMAIL_SSL_KEYSTOREFILE` variable. This is set to
`/etc/davmail/davmail.p12`, meaning that the Docker container will
look there for the `davmail.p12` certificate. Take a look at the

    volumes:
      - /path/to/local/davmail:/etc/davmail

setting in the `docker-compose.yaml`. Refer to the [Docker volume
docs](https://docs.docker.com/storage/volumes/) if things aren't
clear.


## Common Errors

### Incorrect SSL certificate
`ERROR [main] davmail - Unable to bind server socket for SMTP on port
1025: Exception creating secured server socket : parseAlgParameters
failed: ObjectIdentifier() -- data isn't an object ID (tag = 48)...`

I got this when I had generated the certificate file using `keytool`
from a newer JDK than JDK 8. If you are using `openssl`, pass the
`-legacy` flag.


### SSL certificate not found
`ERROR [main] davmail - Unable to bind server socket for SMTP on port
1025: Exception creating secured server socket :
/etc/davmail/davmail.p12 (No such file or directory)`

The container can't find the `davmail.p12` file. Be sure to put it in
a volume in the correct spot. Example:

    volumes:
      - ./davmail:/etc/davmail

, where your current directory contains
`./davmail/davmail.p12`. Again, refer to the [Docker volume
docs](https://docs.docker.com/storage/volumes/).
