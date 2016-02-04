Application solution consists of several applications liked by API. Communication between front-end and back-end implemented by gRPC protocol.

*  Web-site (PHP 5.6, Phalcon) — Used to deliver pages, summary information, graph with correct nodes location to end users. We use it as front-end for end user experience. (folder: `web-phalcon`)
*  Backend daemon (Go) - Used to fetch information about host status from monitoring system, cache monitoring information, collect and retrieve metric information from systems like Collectd, InfluxDB. (folder: `backend`)
*  Client JS — core of visualization. Used to show graph, navigate through, search through and many more. It receives nodes from web-site, builds graph for use. It uses Cytoscape.js to perform node rendering and interaction. (folder: `web-phalcon/public/js`)
*  Notifications server (Node.js) – Receives notification from monitoring system (Icinga) using it's RESTful API and monitoring notifications scripts. Gets node identifier, information and forwards notifications to users though WebSocket or AJAX LongPoll, also forwards chat messages from users. (folder: `notifications`)
*  Icinga2 configuration generator (python) – Utility to generate configuration, traversing graph from root node using DFS. (folder: `icinga/config_generator`)
*  Icinga2 notifications scripts (Node.js) – scripts to forward notifications from Icinga 2 to the notifications server. (folder: `icinga/scripts`)

## Request pipeline

To get full imagination how NetGraphz2 works we give you request processing graph.
![Request pipeline v2](https://raw.githubusercontent.com/netassist-ua/netgraphz2-gpl/master/docs/req_pipeline_v2.png)

Request from web-browser or client JavaScript code arrives the web-interface arrives to PHP process with Phalcon extension and processed there, gRPC request made to backend process. Backend process collects data from graph database (Neo4j), monitoring system sources, metric sources and combines node information sending back result to the web-server. Notification server receives notifications from Icinga2 or other monitoring systems and sends all them to connected clients receiving node information in the event message from Neo4j database.