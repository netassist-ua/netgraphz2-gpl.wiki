# Prerequirement installation
* Install Neo4j, MongoDB, Node.js >= 0.10.2, PHP >= 5.6 + FPM, PHP phalcon extension, Apache HTTPd or NGINX web-server with FastCGI support (we recommend to use Apache 2.4 with proxy_fcgi extension), Python2 >= 2.7.5, Icinga 2, py2neo extension for Python2, Golang runtime >= 1.3.3

In Debian Jessie you can install it all by following commands:
> wget -O - https://debian.neo4j.org/neotechnology.gpg.key | sudo apt-key add -

> echo 'deb http://debian.neo4j.org/repo stable/' >/tmp/neo4j.list

> mv /tmp/neo4j.list /etc/apt/sources.list.d

> echo 'deb http://http.debian.net/debian jessie-backports main'  > /etc/apt/sources.list.d/backports.list

> wget -O - http://packages.icinga.org/icinga.key | apt-key add -

> echo 'deb http://packages.icinga.org/debian icinga-jessie main' > /etc/apt/sources.list.d/icinga.list`

> echo 'deb-src http://packages.icinga.org/debian icinga-jessie main' >> /etc/apt/sources.list.d/icinga.list`

> apt-get update

> apt-get install neo4j icinga2 mongodb python python-dev python-pip nodejs apache2 golang php5-dev gcc libpcre3-dev git php5 php5-fpm php5-mongo php5-json php5-mysql php5-imagick php5-intl php5-gd php5-memcache php5-memcached  php5-rrd php-pear php5-mcrypt

> pip install py2neo

> a2enmod proxy_fcgi rewrite

> cd /tmp

> git clone --depth=1 git://github.com/phalcon/cphalcon.git

> cd cphalcon/build

> ./install