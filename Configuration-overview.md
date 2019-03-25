# Configuration file

A `.json` file including required configuration details must be provided using the `-configfile` command-line property when starting Tessera.

Many configuration options can be overridden using the command-line.  See the [Using CLI to override config](Using-CLI-to-override-config) page for more information.

# Configuration options
The configuration options are explained in more detail in this section.  Configuration options that require more than a brief explanation are covered in separate pages.

### Cryptographic Keys
See [Keys page](Keys).

### Whitelist
If set to true, the `peers` list will be used as the whitelisted urls for the Tessera node:
```
"useWhiteList": true,
```

---

### Database
Tessera's database uses JDBC to connect to an external database. Any valid JDBC URL may be specified, refer to your providers details to construct a valid JDBC URL.

```
"jdbc": {
  "url": "[JDBC URL]",
  "username": "[JDBC Username]",
  "password": "[JDBC Password]"
}
```

---

### Server
For server settings prior to v0.8, see [legacy settings](https://github.com/jpmorganchase/tessera/wiki/Legacy-server-settings).

The server settings split various parts of the application to only run on certain network interfaces, giving more granular control.

The settings are a list of servers to start, such as:
```
"serverConfigs": [
   ...<server settings>...
]
```

There are 4 server types: 
- `P2P` - for Private Transaction Manager communication
- `Q2T` - for Quorum to Tessera communications
- `ThirdParty` - for external services (such as Quorum.js)
- `ADMIN` - for admin/configuration management


When defining a set of server settings, you define it for a particular server type.

An individual server settings (v0.8) definition for an **HTTP** server looks like:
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

and for **Unix Socket** servers (this config is for version 0.8 see _Server config changes between 0.8 and 0.9_ 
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

#### Server config changes between 0.8 and 0.9
Rather than modelling unix socket file as a communication type in 0.9 the use of a unix socket is expressed with a custom uri scheme 'unix'. 
```
{
    "app": "Q2T",
    "enabled": <boolean>, //Whether the server is enabled
    "serverUri":"unix://[path]
    "communicationType" : "REST"
}
```
Likewise for the REST over http example

```
{
    "app": "<app type>",  //The app type for this server, one of P2P, Q2T, ThirdParty, ADMIN
    "enabled": <boolean>, //Whether the server is enabled
    "serverUri":"http://[host]:[port]/[path]
    "communicationType" : "REST"
}
```

### TLS/SSL: server sub-config
See [TLS/SSL](TLS) page.

### InfluxDB Config: server sub-config
Configuration details to allow Tessera to record monitoring data to a running InfluxDB instance.
```
"influxConfig": {
  "hostName": "[Hostname of Influx instance]",
  "port": "[Port of Influx instance]",
  "pushIntervalInSecs": "[How often to push data to InfluxDB]",
  "dbName": "[Name of InfluxDB]"
}
```

---

### Peers
A list of URLs used by Tessera to communicate with other nodes.  Peer info is shared between nodes during runtime (however, please note the section on `Peer Discovery` below).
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

---

### Always-send-to
It is possible to configure a node that will be sent a copy of every transaction, even if it is not specified as a party to the transaction. This could be used, for example, to send a copy of every transaction to a node for audit purposes. Specify the public keys to forward transactions onto, and these will be included as if you had specified them on the `privateFor` field to start with.

```
"alwaysSendTo":["<public key 1>", "<public key 2>"]
```

---

### Unix socket file
Path to the Unix domain socket file used to communicate between Quorum and Tessera.
```
"unixSocketFile" : "/path/to/socketfile.ipc"
```