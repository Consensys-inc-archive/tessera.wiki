### Contents
* [Configuration File](#configuration-file)
  * [Cryptographic Keys](#cryptographic-keys)
    * [Using existing keys](#using-existing-keys)
    * [Generating keys](#generating-keys)
  * [Whitelist](#whitelist)
  * [Database](#database)
  * [Server](#server)
  * [SSL](#ssl)
  * [Peers](#peers)
  * [Unix socket file](#unix-socket-file)
  * [InfluxDB Config](#influxdb-config)

* [CLI Overrides](#cli-overrides)

# Configuration File

A `.json` configuration file detailing database, server and network peer information must be provided using the `-configfile` command line property.  

A sample configuration file can be found [here](Sample-Configuration).

## Cryptographic Keys
Tessera uses cryptographic keys to provide transaction privacy.  You can use an existing private/public key pair or have Tessera generate a new key pair for you.
```
"keys": {
  "passwords": [],
  "passwordFile": "Path",
  "keyData": [
    {
      "privateKey": "[The direct value of the private key itself]",
      "privateKeyPath": "[Path to a file containing the information required to generate a private key. If privateKey is defined this is ignored]",
      "publicKey": "[The direct value of the public key itself]",
      "publicKeyPath": "[Path to a file containing the public key value. If publicKey is defined this is ignored]"
    }
  ]
}
```


### Using existing keys
Existing keys can be included in `config.json` in several ways:
* __Filesystem__:  
 The keys are provided through files, e.g.:
 ```
     "keys": {
         "passwordFile": "/path/to/passwords",
         "keyData": [
             {
                 "privateKeyPath": "/path/to/privatekey",
                 "publicKeyPath": "/path/to/publicKey"
             }
         ]
     }
 ```

* __Directly__: 
```
    "keys": {
        "keyData": [
            {
                "privateKey": "yAWAJjwPqUtNVlqGjSrBmr1/iIkghuOh1803Yzx9jLM=",
                "publicKey": "/+UuD63zItL1EbjxkKUljMgG8Z1w0AJ8pNOR4iq2yQc="
            }
        ]
    }
```                                                                    
* __Indirectly__:
 The private key is provided indirectly through additional config, e.g.
```
    "keys": {
        "keyData": [
            {
                "config": {
                    "data": {
                        "bytes": "yAWAJjwPqUtNVlqGjSrBmr1/iIkghuOh1803Yzx9jLM="
                    },
                    "type": "unlocked"
                },
                "publicKey": "/+UuD63zItL1EbjxkKUljMgG8Z1w0AJ8pNOR4iq2yQc="
            }
        ]
    }     
```

```
    "keys": {
        "passwords": ["password"],
        "keyData": [
            {
                "config": {
                    "data": {
                        "aopts": {
                            "variant": "id",
                            "memory": 1048576,
                            "iterations": 10,
                            "parallelism": 4,
                        },
                        "snonce": "x3HUNXH6LQldKtEv3q0h0hR4S12Ur9pC",
                        "asalt": "7Sem2tc6fjEfW3yYUDN/kSslKEW0e1zqKnBCWbZu2Zw=",
                        "sbox": "d0CmRus0rP0bdc7P7d/wnOyEW14pwFJmcLbdu2W3HmDNRWVJtoNpHrauA/Sr5Vxc"
                    },
                    "type": "argon2sbox"
                },
                "publicKey": "/+UuD63zItL1EbjxkKUljMgG8Z1w0AJ8pNOR4iq2yQc="
            }
        ]
    }
```

### Generating keys
If keys do not already exist they can be generated using the `-keygen` option.  By default, a single public/private key pair (`.pub` and `.key`) will be generated in the current directory.  To specify a different location and different name use the `-filepath` option.  Multiple keys can be generated simultaneously by providing multiple, comma-separated, filepaths.  

#### Usage
Key generation can be used in multiple ways:

* A configfile can be provided in conjunction with the `-keygen` option.  Keys will be generated, added to the provided config and used to start Tessera.  This works with config that already contains keys or does not contain any `keyData`.  For example:

  ```
  tessera -configfile config.json -keygen
  ```
  ```
  tessera -configfile config.json -keygen -filename /path/to/key1,/path/to/key2
  ```
  In the first example, `.pub` and `.key` will be created.  In the second example, the following keys will be created: `/path/to/key1.pub`, `/path/to/key1.key`, `/path/to/key2.pub` and `/path/to/key2.key`.

  In both examples,  the generated key data will be combined with `config.json` and used to start Tessera.  The updated json will be printed to the console.  Note that this does not make any changes to the `config.json` file itself.

* With no configfile.  This will generate keys for use later and save with the default name and location or with a user-specified name and location by adding the `-filename` option.

  ```
  tessera -keygen
  ```
  ```
  tessera -keygen -filename /path/to/key1,/path/to/key2
  ```

#### Securing private keys
Generated private keys can be encrypted with a password.  This is prompted for on the console during key generation.  The password is not saved anywhere but must be added to the configuration else the key will not be able to be decrypted.  Passwords can be added to the json config either inline using `"passwords":[]`, or stored in an external file that is referenced by `"passwordFile": "Path"`.  Note that the number of arguments/file-lines provided must equal the total number of private keys.  For example, if there are 3 total keys and the second is not password secured, the 2nd argument/line must be blank or contain dummy data.

Tessera uses Argon2 in the process of encrypting private keys. If you wish to alter the default Argon2 configuration, an override file can be provided:
```
tessera -keygen -filename /path/to/key1 -keygenconfig /path/to/argonoptions.json
```

The default Argon2 options are shown below.  Any override file must have the same format and all options must be provided
```
{
    "variant": "id",
    "memory": 1048576,
    "iterations": 10,
    "parallelism": 4
}
```

You can read what the varying options mean on the [Argon2 Github page](https://github.com/P-H-C/phc-winner-argon2).


If starting the application along with generating new keys, the updated configuration is output. This new configuration will specify the generated keys inline. If you want to use the created key files, you should update the configuration to point to these files.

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
  "hostName": "[Hostname to bind to. Includes url scheme and port e.g. http://myhost.com:9999]",
  "port": "[Port that will be used to expose Tessera services (Same as port defined in hostName)]",
  "sslConfig": []
}
```

## SSL
```
{
  "sslConfig": {
    "tls": "[Authentication mode : OFF,STRICT]",
    "generateKeyStoreIfNotExisted": "[boolean]",
    "serverKeyStore": "[Path to server keystore]",
    "serverTlsKeyPath": "[Path to server TLS key path]",
    "serverTlsCertificatePath": "[Path to server TLS cert path]",
    "serverKeyStorePassword": "[Password required for server KeyStore]",
    "serverTrustStore": "[Server trust store path]",
    "serverTrustCertificates": [
      "[Array of truststore certificates if no truststore is defined.]"
    ],
    "serverTrustStorePassword": "[Password required for servery trust store]",
    "serverTrustMode": "[Possible values: CA, TOFU, WHITELIST, CA_OR_TOFU, NONE]",
    "clientKeyStore": "[Path to client keystore. The keystore that is used when communicating to other nodes.]",
    "clientTlsKeyPath": "[Path to client TLS Key]",
    "clientTlsCertificatePath": "[Path to client TLS cert]",
    "clientKeyStorePassword": "[Password required for client KeyStore]",
    "clientTrustStore": "[Path to client TrustStore]",
    "clientTrustCertificates": [
      "[Array of truststore certificates if no truststore is defined.]"
    ],
    "clientTrustStorePassword": "[Password required for client trust store]",
    "clientTrustMode": "[Possible values: CA, TOFU, WHITELIST, CA_OR_TOFU, NONE]",
    "knownClientsFile": "[TLS known clients file for the server. This contains the fingerprints of public keys of other nodes that are allowed to connect to this one.]",
    "knownServersFile": "[TLS known servers file for the client. This contains the fingerprints of public keys of other nodes that this node has encountered.]"
  }
}
```
### Usage
Communications via TLS/SSL can be enabled by setting `"tls": "STRICT"`. If the value is set to `"OFF"`, the rest of the SSL configuration will not be considered.

> If using TLS make sure to update the hostname of the node to use `https` instead of `http`

#### Keystores
When SSL is enabled, each node will need to have keystores defined for both client side and server side. If these files do not already exist, they can be generated by setting `"generateKeyStoreIfNotExisted": "true"`. The values of `serverKeyStore` and `clientKeyStore` will determine the name and location of these generated files.  The keystores can be secured by providing passwords in `serverKeyStorePassword` and `clientKeyStorePassword`. The generated files will be in `.jks` (Java keystore) format. 

Paths to keys and certificates can be provided using `serverTlsKeyPath` and `serverTlsCertificatePath` (for server-side config) and `clientTlsKeyPath` and `clientTlsCertificatePath` (for client-side config).

Keys and certificates using the `.pem` format are also supported, however a Java keystore (specified by `serverKeyStore` and `clientKeyStore`) will always be used as priority.  Therefore if `.pem` is the preferred method, ensure that these properties are not included in the config. Additionally, `generateKeyStoreIfNotExisted` will need to be set to `false`, otherwise Tessera will try to generate a `.jks` keystore by default.

Below is a config sample for using the `.pem` file format: 

```
"sslConfig" : {
  "tls" : "STRICT",
  "generateKeyStoreIfNotExisted" : "false",
  "serverTlsKeyPath" : "server-key.pem",  
  "serverTlsCertificatePath" : "server-cert.pem",
  "serverTrustCertificates" : ["server-trust.pem"]
  "serverTrustMode" : "CA",
  "clientTlsKeyPath" : "client-key.pem",
  "clientTlsCertificatePath" : "client-cert.pem",
  "clientTrustCertificates" : ["client-trust.pem"]
  "clientTrustMode" : "TOFU",
  "knownClientsFile" : "knownClients",
  "knownServersFile" : "knownServers"
}
```

#### Trust Modes
The Trust Mode for both client and server must also be specified. Multiple trust modes are supported: `TOFU`, `WHITELIST`, `CA`, `CA_OR_TOFU`, and `NONE`.

* `TOFU` (Trust-on-first-use)  
  Only the first node that connects identifying as a certain host will be allowed to connect as the same host in the future. When connecting for the first time, the host and its certificate will be added to `knownClientsFile` (for server), or `knownServersFile` (for client). These files will be generated if not already existed, using the values specified in `knownClientsFile` and `knownServersFile`.

  A config sample for `TOFU` trust mode is:

  ```
  "sslConfig" : {
    "tls" : "STRICT",
    "generateKeyStoreIfNotExisted" : "true",
    "serverKeyStore" : "server-keystore",
    "serverKeyStorePassword" : "tessera",
    "serverTrustMode" : "TOFU",
    "clientKeyStore" : "client-keystore",
    "clientKeyStorePassword" : "tessera",
    "clientTrustMode" : "TOFU",
    "knownClientsFile" : "knownClients",
    "knownServersFile" : "knownServers"
  }
  ```

* `WHITELIST`   
  Only nodes that have previously connected to this node and have been added to the `knownClients` file will be allowed to connect. Similarly, this node will only be allowed to make connections to nodes that have been added to the `knownServers` file. This trust mode will not add new entries to the `knownClients` or `knownServers` files.

  With this trust mode, the whitelist files (`knownClientsFile` and `knownServersFile`) must be provided. 

  A config sample for `WHITELIST` trust mode is:

  ```
  "sslConfig" : {
    "tls" : "STRICT",
    "generateKeyStoreIfNotExisted" : "true",
    "serverKeyStore" : "server-keystore",
    "serverKeyStorePassword" : "tessera",
    "serverTrustMode" : "WHITELIST",
    "clientKeyStore" : "client-keystore",
    "clientKeyStorePassword" : "tessera",
    "clientTrustMode" : "WHITELIST",
    "knownClientsFile" : "knownClients",
    "knownServersFile" : "knownServers"
  }
  ```

* `CA` 
  Only nodes with a valid certificate and chain of trust are allowed to connect. For this trust mode, trust stores must be provided and must contain a list of trust certificates.

  A config sample for `CA` trust mode is:

  ```
  "sslConfig" : {
    "tls" : "STRICT",
    "generateKeyStoreIfNotExisted" : "true",
    "serverKeyStore" : "server-keystore",
    "serverKeyStorePassword" : "tessera",
    "serverTrustStore" : "server-truststore",
    "serverTrustStorePassword" : "tessera",
    "serverTrustMode" : "CA",
    "clientKeyStore" : "client-keystore",
    "clientKeyStorePassword" : "tessera",
    "clientTrustStore" : "client-truststore",
    "clientTrustStorePassword" : "tessera",
    "clientTrustMode" : "CA",
    "knownClientsFile" : "knownClients",
    "knownServersFile" : "knownServers"
  }
  ```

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
Any aspect of the config can be added/overriden on start up by using the CLI.  Use `tessera help` to see a complete list of CLI options, including the overrides.  

Standard CLI options are prefixed with a single hyphen (e.g. `-configfile <PATH>`) whilst the config override options are prefixed with a double hyphen (e.g. `--alwaysSendTo <STRING[]...>`).

Override options will be used to provide additional configuration to Tessera on start-up.  They are used in conjunction with the provided `configfile` to either add configuration (if not originally provided in the `configfile`) or to override configuration (if originally provided in the `configfile`).

The exceptions to this are the `--peer.url <STRING>` and `--alwaysSendTo <STRING[]...>` options.  The arguments provided to these CLI options will be appended to any peer or alwaysSendTo urls in the provided `configfile`.  For example, if the following was provided in a `configfile`:
```
{
  ...
  "peer": [
    {
      "url": "http://localhost:9001"
    }
  ],
  alwaysSendTo:[
    "giizjhZQM6peq52O7icVFxdTmTYinQSUsvyhXzgZqkE="
  ],
  ...
}
```
and Tessera was run with the following overrides:
```
tessera -configfile path/to/file --peer.url http://localhost:9002 --peer.url http://localhost:9003 --alwaysSendTo /+UuD63zItL1EbjxkKUljMgG8Z1w0AJ8pNOR4iq2yQc= UfNSeSGySeKg11DVNEnqrUtxYRVor4+CvluI8tVv62Y=
```
then Tessera will be started with the following equivalent configuration:
```
{
  ...
  "peer": [
    {
      "url": "http://localhost:9001"
    },
    {
      "url": "http://localhost:9002"
    },
    {
      "url": "http://localhost:9003"
    }
  ],
  alwaysSendTo:[
    "giizjhZQM6peq52O7icVFxdTmTYinQSUsvyhXzgZqkE=",
    "/+UuD63zItL1EbjxkKUljMgG8Z1w0AJ8pNOR4iq2yQc="
    "UfNSeSGySeKg11DVNEnqrUtxYRVor4+CvluI8tVv62Y="
  ],
  ...
}
```
> Note that multiple alwaysSendTo overrides can be defined with a space separated list whereas multiple peer.url overrides are defined with multiple instances of the option.  Make sure to check `tessera help` to ensure you are using each option correctly.