#Systemd units
If you have operating system that use systemd, we have a good news for you. Just follow ***Installation*** wiki page instructions and install systemd units into your system changing default installation directory path if needed. After installation you will be able to startup services by executing following commands:

    systemctl start netgraphz2.notifications
    systemctl start netgraphz2.backend

#Notification server

Notification server is node.js application which has some lack of daemonizaton.
To start notificaiton server execute following commandsz from the installation root directory:

    node notifications/app.js

Notification server will be started, you should see console output like this:

    [yyyy-mm-dd MM:hh:ss.ms] [INFO] engine - Initializing configuration...
    [yyyy-mm-dd MM:hh:ss.ms] [DEBUG] engine - Configuration: {"ng_db":{"port": ...
    [yyyy-mm-dd MM:hh:ss.ms] [INFO] engine - Initializing graph database connector...
    [yyyy-mm-dd MM:hh:ss.ms] [INFO] engine - Initializing token storage...
    [yyyy-mm-dd MM:hh:ss.ms] [INFO] engine - Initializing socket.io server...
    [yyyy-mm-dd MM:hh:ss.ms] [INFO] engine - Initializing notificator API...
    [yyyy-mm-dd MM:hh:ss.ms] [INFO] engine - API authentication tokens loaded
    [yyyy-mm-dd MM:hh:ss.ms] [INFO] main - Starting NetGraphz2 notifications server...
    [yyyy-mm-dd MM:hh:ss.ms] [INFO] engine - API server started on 127.0.0.1:3434

Notification server configuration located in the `notifications/config.json` file of the installation root directory. We also provide systemd unit file to notifications server application as daemon.


#Backend server

Backend server starts as daemon application by default. You should provide path to a writable file to record PID of the child process and path to the configuration file otherwise you'll get an error. 

By default application located at `backend/bin/ng_backend`

Command line options of ng_backend applicaton. 

* --config - configuration file path
* -f - run application foreground with daemonizing
* --pid - file to write child process id for daemon

To start up daemon application execute following command from the NetGraphz2 installation directory:

    backend/bin/ng_backend --config backend/bin/config.json --pid backend/bin/child.pid

It will start application as daemon writing child process PID to backend/bin/child.pid file. In order to start application foreground to see console output execute:

    backend/bin/ng_backend --config backend/bin/config.json -f
