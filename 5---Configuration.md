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