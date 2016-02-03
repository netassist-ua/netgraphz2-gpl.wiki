# Web frontend
Web front-end Phalcon-based application is configured by main configuration file located in `web-phalcon/app/config/config.php` relative to your installation path. This Phalcon application configuration file, it uses PHP array syntax to specify configuration variable values. Most of server-side parameters like gRPC backend server connection, MongoDB connection, company information. Configuration variables names are case sensitive!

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

##  gRPC section

Section `grpc` of configuration file sets **backend** connection parameters. In order to make NetGraphz2 web instance work properly you should set correct host address and port matching backend configuration.

| Variable name | Description | Type | Example (default) |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------------|
| host | Backend daemon host | string | 'localhost' |
| port | Backend daemon port | string | 8088 |
| timeout | Connection timeout for backend in microseconds. Set this value smart way: in case of small timeout site will not be able to communicate with backend application, in case of too big timeout - PHP may be blocked in case of server failure leading to DoS. | integer | 5000000 |
| options | Additional gRPC PHP connection options | PHP array | array() |


## Application section

Phalcon's `application` section provides mostly framework speicific configuration options. Some of them are quit important and should be changed to make application work properly.

| Variable name | Description | Type | Example (default) |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|---------|------------------------------------|
| controllersDir ... | Phalcon application component directories.Don't changes these settings unless you are not an application developer. | string | APP_PATH . '/app/controllers/' ... |
| baseUri | Base relative URL of web application.Default value is '/' consider applicationlocated in the root directory of web-site. | string | '/' |
| cryptSalt | Cryptographic salt for encryption algorithm.It has to be string of random characters 24chars long. Default value should be changed! | string | 'Thae4pijiexahfahYief3411' |
| rememberLifeTime | Cookie life time for 'remember me' login option in seconds | integer | 604800 |
| failLoginWindowTime | Window time (t) in seconds for N unsuccessful login tries sequence before useraccount get blocked by application | integer | 300 |
| failLoginBlockPermament | Sets if user gets permanently blocked after N unsuccessful login tries sequence in window time (t) | boolean | false |
| failLoginBlockTime | Sets temporary block time in seconds if userexceeds N unsuccesful login ties in window time (t).  Works if failLoginBlockPermamentset to be false. | integer | 600 |
| failLoginWindowMaxCount | Specifies N - number of unsuccessful loginbefore user get blocked by application | integer | 5 |

# JavaScript UI

JS user interface configuration located in `web-phalcon/public/js/netrgraphz/settings.js` file
relative to your installation path. It's JavaScript file, so configuration is done by modifying object
values in JSON-way.

File should stay same valid JavaScript after modifications, otherwise NetGraphz will not
work properly. If you break syntax, restore original file from NetGraphz2 distribution package.

File syntax look like:

    var netgraphz = netgraphz || {};
    netgraphz.settings = (function(){
    return {
       'communication': {
         'remote_url': 'http://netgraphz.naic.29632.as:3433', //URL of notifications server
       },
      'updater': { //Updater settings
      'updateInterval': 30000, //Interval to start fetching new nodes data (30 sec by default)
      'partInterval': 1200, //Interval between parts
      'partSize': 30 //Ammount of nodes to fetch by request, should be not too big and not too small
     },
    ...
    };
    })();

## General

| Variable name        | Description                                                                                                                                      | Type        | Example (default) |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------|-------------------|
| default_state_source | Specifies default state source. Used to display node colors on graph. If parameter value set to null, source with latest timestamp will be used. | string|null | null              |

## Communication section

Settings for notification server connection. It used to have reverse communication
WebSockets channel for notifications and status updates. Section name is `communication`.

| Variable name | Description                                       | Type   | Example (default)     |
|---------------|---------------------------------------------------|--------|-----------------------|
| remoteUrl     | URL of NetGraphz2 Notifications WebSocket service | string | 'http://my.host:3433' |

## Updater section

Automatic background nodes status updater. It runs each Tupd, downloads new some part of
node status information, waits Tpart time then downloads next part until it finish update. Section name is `updater`.

| Variable name | Description | Type | Example (default) |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|-------------------|
| updateInterval | Interval between update batches (Tupd) in milliseconds. Update runs every Tupd time, if previous update iteaction took longer than Tupd, waiting time will be substracted from this interval. | integer | 30000 |
| partInterval | Interval between parts (Tpart) in milliseconds | integer | 1200 |
| partSize | Number of hosts in each update part | integer | 30 |

## Renderer section

Graph renderer engine (Cytoscape.js) and Layout algrorithm parameters. Section names is `renderer`.

| Variable name | Description | Type | Example (default) |
|-------------------------|----------------------------------------------------------------------------------------------------------------|-----------|----------------------------------------------------------------------|
| container_id | DOM Element ID of container to place graph | string | 'mynet' |
| layout_time | Layout (graph simulation) time in milliseconds | integer | 5500 |
| initialRadius | Radius of initial positioning circuit to place nodes in px | integer | 400 |
| doubleTapTime | Time to detect of double tap (double click) in milliseconds | integer | 400 |
| animationTime | Nodes transition animation time in milliseconds | integer | 1000 |
| zoomNodeLevel | Level to zoom in/out when node was double clicked | float | 1.75 |
| autoResizeContainer | Automatically resize container dimensions when window resizes | boolean | true |
| effective_state_palette | Sets default color palette for effective node states: 0 - up; 1 - down; 2 - warning; 3 - unknown; 4 - flapping | JS object | { 0: "#86D95D", 1: "#FC766D", 2: "#F0DE78", 3: "#CCD5ED", 4: "#70C5CF" } |
| default_node_color | Specifies default node color if no monitoring information attached | string | '#8C8B76' |

### Layout subsection

Layout algorithm paramaters

| Variable name | Description | Type | Example (default) |
|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|-------------------|
| name | Layout algorith to be used. Currently we support only ported version of ForceAtlas2. | string | 'forceAtlas2' |
| animate | Animate layout changes | boolean | true |
| refresh | Number of page refreshes between rendering | integer | 1 |
| ungrabifyWhileSimulating | Disable node grabbing ablities when simulation is running | boolean | true |
| fit | Try to fit nodes into view port (container) | boolean | true |
| zoomNodeLevel | Level to zoom in/out when node was double clicked | float | 1.75 |
| padding | Padding around simulational field in px | integer | 30 |
| boundingBox | Constrain layout bounds{ x1, y1, x2, y2 } or { x1, y1, w, h } or null (undefined) | JS object | undefined |
| useWebWorker | Use WebWorker to run simulation. You should use it, otherwise application will tun into laggy mess. | boolean | true |
| linLogMode | LinLog mode of layout algorithm (forceAtlas2) | boolean | false |
| outboundAttractionDistribution | Enable outbound attraction distribution for algorithm. It makes final result a little wider. | boolean | false |
| adjustSizes | Adjust simulation sizes to extend space between nodes | boolean | true |
| spreadAfterStop | Spread out nodes after layout finishes (to prevent jams) | boolean | true |
| edgeWeightInfluence | Coefficient of edge influence | float | 0 |
| scallingRatio | Scaling ratio of simulation. Important parameter: it set up physical dimensions scaling and affects on how far node clusters would be after simulation | float | 3.0 |
| strongGravityMode | Turns on strong gravity (R^2) mode | boolean | false |
| gravity | Gravity coefficient | float | 0.95 |
| slowDown | Slow down coefficient for equations of motion step integration | float | 0.2 |
| infinite | Infinite simulation, don't count on potential energies values. Not implemented yet. | boolean | true |

