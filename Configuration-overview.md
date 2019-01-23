# Configuration file

A `.json` file including required configuration details must be provided using the `-configfile` command-line property when starting Tessera.

Many configuration options can be overridden using the command-line.  See the [Using CLI to override config](Using-CLI-to-override-config) page for more information.

A sample configuration file can be found [here](Sample-configuration).

# Configuration options
The configuration options are explained in more detail in this section.  Configuration options that require more than a brief explanation are covered in separate pages.

### Cryptographic Keys
See [Keys page](Keys).

### TLS/SSL
See [TLS/SSL](TLS) page.

### Whitelist
If set to true, the `peers` list will be used as the whitelisted urls for the Tessera node:
```
"useWhiteList": true,
```

### Database
```
"jdbc": {
  "url": "[JDBC URL]",
  "username": "[JDBC UserName]",
  "password": "[JDBC Password]"
}
```

### Server
There are 2 sets of server settings that can be used.

#### Legacy settings
Legacy settings were used in versions prior to 0.8, but will continue to work in the current version. They are considered deprecated, so be warned that any future version may remove them.
```
"server": {
  "hostName": "<Hostname to advertise. Includes url scheme e.g. http://myhost.com>",
  "port": "<Port that will be used to expose Tessera services (Same as port defined in hostName)>",
  "bindingAddress": "<Full interface to bind to. Includes URL scheme and port. e.g. http://0.0.0.0:9999>"
  "sslConfig": <...>
}
```

If the address to advertise keys on is the same as the address you wish to bind to, then the following setup if enough:
```
"server": {
  "hostName": "http://myhost.com",
  "port": "9999",
  "sslConfig": <...>
}
```

but if you wish to bind to a different address that you will advertise keys on, then you must explicitly state what you wish to bind to, such as when running behind a load balancer or reverse proxy:
```
"server": {
  "hostName": "http://myhost.com",
  "port": "9999",
  "bindingAddress": "http://0.0.0.0:9999"
  "sslConfig": <...>
}
```

#### Modular settings
The new server settings split various parts of the application to only run on certain interfaces, giving more granular control.

The settings are a list of servers to start, such as:
```
"serverConfigs": [
   ...<server settings>...
]
```

There are 4 server types: `P2P`, `Q2T`, `ThirdParty`, `ADMIN`.
When defining a set of server settings, you define it for a particular server type.

An individual server settings definition for an **HTTP** server looks like:
```
{
    "app": "<app type>",  //The app type for this server, one of P2P, Q2T, ThirdParty, ADMIN
    "enabled": <boolean>, //Whether the server is enabled
    "serverSocket":{
        "type": "INET",
        "port": <int>, //The post to advertise and bind on (if binding address not set)
        "hostName": <string> // The hostname to advertise and bind on (if binding address not set)
    },
    "communicationType" : <enum>, // One of "REST" or "GRPC"
    "bindingAddress": <string> //An address to bind the server to that overrides the one defined above
    "sslConfig": {
       ...<SSL settings, see above>...
    }
}
```

and for **Unix Socket** servers
```
{
    "app": "<app type>",  //The app type for this server, one of P2P, Q2T, ThirdParty, ADMIN
    "enabled": <boolean>, //Whether the server is enabled
    "serverSocket":{
        "type":"UNIX",
        "path": <string> //the path of the unix socket to create
    },
    "communicationType" : <enum> // One of "UNIX_SOCKET"
}
```

### Peers
A list of URLs used by Tessera to communicate with other nodes.  Peer info is shared between nodes during runtime (however, please note the section on `Peer Discovery` below). At least 1 URL must be provided so that the node can begin communications with the network.
```
"peer": [
  {
    "url": "http://myhost.com:9000"
  },
  {
    "url": "http://myhost.com:9001"
  },
  {
    "url": "http://myhost.com:9002"
  }
]
```

### Disabling peer discovery
If peer discovery is disabled, then **only** peers defined in the configuration file will be communicated with; any peers notified by other nodes will be ignored. This allows nodes to be 'locked down' if desired.
```
"disablePeerDiscovery": true
```

### Always send to
It is possible to configure a node that will be sent a copy of every transaction, even if it is not specified as a party to the transaction. This could be used, for example, to send a copy of every transaction to a node for audit purposes.
```
"alwaysSendTo": true
```

### Unix socket file
Path to the Unix domain socket file used to communicate between Quorum and Tessera.
```
"unixSocketFile" : "/path/to/somename.ipc"
```

### InfluxDB Config
Configuration details to allow Tessera to record monitoring data to a running InfluxDB instance.
```
"influxConfig": {
  "hostName": "[Hostname of Influx instance]",
  "port": "[Port of Influx instance]",
  "pushIntervalInSecs": "[How often to push data to InfluxDB]",
  "dbName": "[Name of InfluxDB]"
}
```