# Web frontend
Web front-end Phalcon-based application is configured by main configuration file located in `web-phalcon/app/config/config.php` relative to your installation path. This Phalcon application configuration file, it uses PHP array syntax to specify configuration variable values. Most of server-side parameters like neo4j database connection, MongoDB connection, company information, Icinga2 LiveStatus connection address and port. Configuration variables names are case sensitive!

Configuration syntax look like:

    <?php
    ...
    return new \Phalcon\Config(array(
        'information' => array(
            'companyName'   => 'My company',
            'siteName'      => 'NetGraphz2',
            'icingaUrl'     => '/icinga2-classicui',
            'openSignUp' => true
         ),
    ...
    ?>

It consist of several section represented as PHP arrays. Syntax should be valid PHP. Every option described below should be specified. Don't change some default values of 'application'  configuration section unless you don't imagine how it may affect application stablity and performance

##Information

Section called `information`. Here you can change company information and global page
title. These parameters are not quit important for application functionality. The main possible usage
is distringuishing different NetGraphz2 installations.

| Variable name | Description | Description | Example (default) |
|---------------|-----------------------------------------------------------------|-------------|---------------------------------|
| companyName | Specifies company name shown on all pages of the web-application | string | 'NetAssist' |
| siteName | Name of site appended to the page title | string | 'Our NetGraphz' |
| icingaUrl | URL of Icinga2 web interface (link shown in the topmenu) | string | 'http://example.com/icingaweb2' |
| openSignUp | Allow to signup by follow sign up link (true/false) | boolean | true |

##MongoDB section
Section called `mongo`. Enter your MongoDB connection configuration here. This section is
very short comparing to the rest of configuration. MongoDB is responsible for storing user settings like graph nodes positions.

| Variable name | Description | Type | Example (default) |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|----------------------------------------------------|
| connectionString | PHP MongoDB driver connection string: host, port and additional network options. For more information and options follow MongoDB reference manual section here: https://docs.mongodb.org/manual/reference/connection-string/. Don't forget to specify connectTimeoutMS optionto avoid page hungs if MongoDB goes down. | string | 'mongodb://localhost:27017/?connectTimeoutMS=1200' |
| database | Database to use | string | 'netgraphz2' |
| options | Additional MongoDB driver options. Reserved forfuture usage. Leave as empty PHP array. | PHP array | array() |

##  gRPC