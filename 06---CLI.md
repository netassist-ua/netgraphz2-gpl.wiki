NetGraphz2 CLI currently on the early stage. For now on it allow to see current application status and metrics loaded into the storage. Graph manipulation functionality will be added in next few releases. We suppose to use CLI application as the main way to manage NetGraphz2 instance database.
# Starting up
After compiling ng_cli (see the 2 - Installation) you will be able to run CLI application from the `backend` folder of your installation directory.

    ./ng_cli

Application should start up and prints initial prompt. 

    NetGraphz2 shell
    NetAssist LLC, 2016
    Artyom Arnautov, Philippe Duke
    
    Loading shell...

    NetGraphz2 > 

# Connecting
In order to execute server commands you should connect to the server first. Connection is done by `connect` command. Host and port should be specified after `connect` command. Once shell connects to the server, response show up.

    NetGraphz2 > connect localhost:8088
    Connecting to localhost:8088
    Connected successfuly!

# Command options
Almost every command contains optional arguments. Optional arguments specified in format: 

`option=value` or `option="long string value"`


# Commands
## list
List command accepts following syntax:

    list object [options]

For now only supported object is metric. Other objects are planned to implement in CLI.

* skip - Number of records to skip from the top
* take - Number of records to print

## status

Returns status of server: number of nodes, links and metrics. There may be more information implemented in future.

    NetGraphz2 > status
    Getting server status... 
    
    Server status: 
     Nodes: 375
     Links: 375
     Metrics: 438

## quit
Close the application. Also may be done pressing CTRL+D twice.