# Configuration Overview

A `.json` configuration file detailing database, server and network peer information must be provided using the `-configfile` command line property.  

A sample configuration file can be found [here](Sample-configuration).

## Cryptographic Keys
See Keys page.

## Whitelist
If set to true, the `peers` list will be used as the whitelisted urls for the Tessera node:
```
"useWhiteList": true,
```

## Database
```
"jdbc": {
  "url": "[JDBC URL]",
  "username": "[JDBC UserName]",
  "password": "[JDBC Password]"
}
```

## Server
```
"server": {
  "hostName": "[Hostname to advertise to. Includes url scheme e.g. http://myhost.com]",
  "port": "[Port that will be used to expose Tessera services (Same as port defined in hostName)]",
  "bindingAddress": "[Interface to bind to. Includes URL scheme and port. e.g. http://myhost.com:9999]"
  "sslConfig": []
}
```

## TLS/SSL
See TLS/SSL page.

## Peers
A list of URLs used by Tessera to communicate with other nodes.  Peer info is shared between nodes during runtime, but at least 1 URL must be provided so that the node can begin communications with the network.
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

## Unix socket file
Path to the Unix domain socket file used to communicate between Quorum and Tessera.
```
"unixSocketFile" : "/path/to/somename.ipc"
```

## InfluxDB Config
Configuration details to allow Tessera to record monitoring data to a running InfluxDB instance.
```
"influxConfig": {
  "hostName": "[Hostname of Influx instance]",
  "port": "[Port of Influx instance]",
  "pushIntervalInSecs": "[How often to push data to InfluxDB]",
  "dbName": "[Name of InfluxDB]"
}
```

# CLI Overrides
See Using-CLI-to-override-config page.