python-php
==========

Python and PHP under the same roof with images for `linux/amd64`, `linux/arm/v7` and `linux/arm64` architectures.

https://github.com/elecena/python-php/pkgs/container/python-php

```
docker pull ghcr.io/elecena/python-php:3.15.3-8.6.1
```

```
REPOSITORY                                   TAG       IMAGE ID       CREATED         SIZE
elecena/python-php                           latest    0a935ade0f75   2 seconds ago   200MB
```

## Installed software

```
$ docker run -it elecena/python-php sh info.sh
### Python
Python 3.15.3
virtualenv 21.19.0 from /usr/local/lib/python3.15/site-packages/virtualenv/__init__.py

### PHP
PHP 8.6.1 (cli) (built: Dec 17 2026 14:43:11) (ZTS)
Copyright © The PHP Group and Contributors
Built by https://github.com/docker-library/php
Zend Engine v4.6.1, Copyright © Zend by Perforce
    with Zend OPcache v8.6.1, Copyright ©, by Zend by Perforce
Composer version 2.11.4 2026-12-09 16:36:26
PHP version 8.6.1 (/usr/bin/php)
Run the "diagnose" command to get more detailed diagnostics output.
[PHP Modules]
bz2
calendar
Core
ctype
curl
date
dom
exif
fileinfo
filter
hash
iconv
json
lexbor
libxml
mbstring
mysqlnd
openssl
pcntl
pcre
PDO
pdo_sqlite
Phar
posix
random
readline
Reflection
session
shmop
SimpleXML
soap
sockets
sodium
SPL
sqlite3
standard
sysvsem
sysvshm
tokenizer
uri
xml
xmlreader
xmlwriter
xsl
Zend OPcache
zlib

[Zend Modules]
Zend OPcache
```
