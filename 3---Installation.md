# Unpacking
* Clone or unpack release distribution archive into `/opt/netgraphz2`. You can setup NetGraphz2 into the custom path modifying configuration directives right way.
* Every file and executable relative path is specified in respect of /opt/netgraphz2 in the instruction below.

# Prerequirements installation

## Basic packages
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

` apt-get install neo4j icinga2 mongodb python python-dev python-pip nodejs apache2 golang php5-dev gcc libpcre3-dev git php5 php5-fpm php5-mongo php5-json php5-mysql php5-imagick php5-intl php5-gd php5-memcache php5-memcached  php5-rrd php-pear php5-mcrypt make nodejs-dev`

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

` php5enmod spl_types`

* Configure PHP FPM:
 *  Set listening TCP port to 9000 for pool (/etc/php5/fpm/pool.d/www.conf in Debian):

   `listen = 127.0.0.1:9000`

    and comment or delete line
 
    `listen = /var/run/php5-fpm.sock`

     Change automatic restart parameters (PHP sometimes falls down with SEGV) for daemon (/etc/php5/fpm/php-fpm.conf in Debian): 

     `emergency_restart_threshold = 2`

     `emergency_restart_interval = 5s`
* Configure your web-server to enable URL rewrite, PHP FastCGI processing. Point web-site root directory to `/opt/netgraphz2/web-phalcon/public`. If you want to use Apache 2.4 on Debian Jessie, you can follow next steps:
      * Copy basic site definition (001-netgraphz2.conf) from apache2 subfolder of the installation directory to your apache2 site-available directory (/etc/apache2/sites-available). 
      * Edit copied site definition file in the apache2 directory. Change ServerName, DocumentRoot, ServerAdmin, Directory section path and ProxyPassMatch to your actual values.
      * Enable NetGraphz2 site by executing command `a2ensite 001-netgraphz2`
* Restart PHP-FPM.

For Debian Jessie use `service php5-fpm restart` command.

## gRPC installation
* Download and install protobuf 3
   * Download release package: 

     `wget https://github.com/google/protobuf/archive/v3.0.0-beta-2.zip`
  
   * Unpack release package:
   `unzip -x v3.0.0-beta-2.zip`

   * Install prequirements: curl, autoconf, automake, libtool g++, gcc, make.

     For Debian Jessie: 
     `apt-get install curl autoconf automake libtool g"++"`

   * Compile and install: 
   
     `cd protobuf-3.0.0-beta-2` 

     `./autogen.sh `

     `./configure `

     `make`

     `make install `

     `ldconfig`

* Download gRPC 0.10.2 release: 

   `wget "https://github.com/grpc/grpc/archive/release-0_10_2.zip"`

* Install dependencies: zlib, openssl development files. For Debian execute: 

   `apt-get install zlib1g-dev libssl-dev`

* Unpack gRPC release package:

   `unzip -x release-0_10_2.zip`

* Compile and install
   
   `cd grpc-release-0_10_2`
 
   `make`
   
   `make install`

* Compile and install PHP gRPC extension:
   
   `cd src/php/ext/grpc`

   `phpize`

   `./configure`

   `make`

   `make install`

* Enable gRPC extension for PHP. Add line `extension=grpc.so` into your php.ini. 

   For Debian Jessie:

   `echo 'extension=grpc.so' > /etc/php5/mods-available/grpc.ini `

   `php5enmod grpc`

# Backend daemon installation