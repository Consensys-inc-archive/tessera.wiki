# Configuration File

A `.json` configuration file detailing database, server and network peer information must be provided using the `-configfile` command line property.  

A sample configuration file can be found [here](https://github.com/QuorumEngineering/tessera/wiki/Sample-Configuration).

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
If keys do not already exist they can be generated using the `-keygen -filename` option. 

```
tessera -configfile config.json -keygen -filename /path/to/key1,/path/to/key2
```


Where `/path/to/key*` are file locations in which to say the keys with appropriate file extensions.
e.g.
```
tessera -configfile config.json -keygen -filename /path/to/key1
```
will create two files, one public key location at /path/to/key1.pub, and one private key located at /path/to/key1.key

Not providing any filenames will create one set of keys with only the file extensions in the current working directory (i.e. "./.pub" and "./.key")

If you wish to encrypt the private key with a password, this is prompted for on the console, and the password is not saved anywhere (but must be added to the configuration else the key can't be unencrypted).

Note: both "-keygen" (to indicate you want to generate keys) and "-filename" (to specify the key file locations) must be set to generate keys.
Not doing so will cause the application to not generate new keys, but otherwise run the same.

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
### SSL Config - How-to

Communications via TLS/SSL can be enabled by setting `"tls": "STRICT"`. If the value is set to `"OFF"`, the rest of the SSL configuration will not be considered.

When SSL is enabled, each node will need to have keystores defined for both client side and server side. If these files do not already exist, they can be generated by setting `"generateKeyStoreIfNotExisted": "true"`. The values of `serverKeyStore` and `clientKeyStore` will determine the name and location of these generated files.  The keystores can be secured by providing passwords in `serverKeyStorePassword` and `clientKeyStorePassword`. The generated files will be in `.jks` (Java keystore) format.

Keys and certificates using `.pem` format can also be used if preferred. Paths to key and certificate can be provided using `serverTlsKeyPath` and `serverTlsCertificatePath` (for server-side config) and `clientTlsKeyPath` and `clientTlsCertificatePath` (for client-side config).

A Java keystore (provided by `serverKeyStore` and `clientKeyStore`) will always be used as priority.  Therefore if `.pem` is the preferred method, ensure that these properties are not included in the config.

The Trust Mode for both client and server must also be specified. Multiple trust modes are supported: `TOFU`, `WHITELIST`, `CA`, `CA_OR_TOFU`, and `NONE`.

For `TOFU` (Trust-on-first-use), only the first node that connects identifying as a certain host will be allowed to connect as the same host in the future. When connecting for the first time, the host and its certificate will be added to `knownClientsFile` (for server), or `knownServersFile` (for client). These files will be generated if not already existed, using the values specified in `knownClientsFile` and `knownServersFile`.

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

For `WHITELIST` trust mode, only nodes that have previously connected to this node and been added to the `knownClients` file will be allowed to connect. Similarly, this node will only be allowed to make connections to nodes that have been added to the `knownServers` file. This trust mode will not add new entries to the `knownClients` or `knownServers` files.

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

For `CA` trust mode, only nodes with a valid certificate and chain of trust are allowed to connect. For this trust mode, trust stores must be provided and must contain a list of trust certificates.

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

Below are sample config if .pem file format are preferred. Note that `generateKeyStoreIfNotExisted` will need to be set to `false`. Otherwise Tessera will try to generate a `.jks` keystore by default:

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