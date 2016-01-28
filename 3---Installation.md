# Prerequirements installation
* Install required applications and components: Neo4j, MongoDB, Node.js >= 0.10.2, PHP >= 5.6 + FPM, PHP phalcon extension, Apache HTTPd or NGINX web-server with FastCGI support (we recommend to use Apache 2.4 with proxy_fcgi extension), Python2 >= 2.7.5, Icinga 2, Golang runtime >= 1.3.3

In Debian Jessie you can install it all by following commands:

` wget -O - https://debian.neo4j.org/neotechnology.gpg.key | sudo apt-key add - `

` echo 'deb http://debian.neo4j.org/repo stable/' >/tmp/neo4j.list `

` mv /tmp/neo4j.list /etc/apt/sources.list.d `

` echo 'deb http://http.debian.net/debian jessie-backports main'  > /etc/apt/sources.list.d/backports.list `

` wget -O - http://packages.icinga.org/icinga.key | apt-key add - `

` echo 'deb http://packages.icinga.org/debian icinga-jessie main' > /etc/apt/sources.list.d/icinga.list `

` echo 'deb-src http://packages.icinga.org/debian icinga-jessie main' >> /etc/apt/sources.list.d/icinga.list `

` apt-get update `

` apt-get install neo4j icinga2 mongodb python python-dev python-pip nodejs apache2 golang php5-dev gcc libpcre3-dev git php5 php5-fpm php5-mongo php5-json php5-mysql php5-imagick php5-intl php5-gd php5-memcache php5-memcached  php5-rrd php-pear php5-mcrypt `

* Install py2neo Python2 extension. Required to run Icinga2 configuration generator script, importer scripts for our customer. If you set up graph from the stratch, probably you don't need this extensions so you can skip this step.

` pip install py2neo `

* Compile and install PHP Phalcon extension. Required to run NetGraphz2 web interface

` cd /usr/src `

` git clone --depth=1 git://github.com/phalcon/cphalcon.git `

` cd cphalcon/build `

` ./install `

* Enable Phalcon PHP extension. Append line: `extension=phalcon.so` into your php.ini . In Debian Jessie better use following commands:

` echo 'extension=phalcon.so' > /etc/php5/mods-available/phalcon.ini `

` php5enmod phalcon `

* Install PECL Spl_Types extension

` pecl install SPL_Types `

* Enable PECL Spl_Types extension. Append line: `extension=spl_types.so` into your php.ini. In Debian Jessie:

` echo 'extension=spl_types.so' > /etc/php5/mods-available/spl_types.ini `

` php5enmod spl_types `

* Configure PHP FPM:
 *  Set listening TCP port to 9000 for pool (/etc/php5/fpm/pool.d/www.conf in Debian).