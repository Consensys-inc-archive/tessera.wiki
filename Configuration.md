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
If keys do not already exist they can be generated using the `-keygen` option.  By default, a single public/private key pair (`.pub` and `.key`) will be generated in the current directory.  To specify a different location and different name use the `-filepath` option.  Multiple keys can be generated simultaneously by providing multiple, comma-separated, filepaths.  

Generated private keys can be encrypted with a password.  This is prompted for on the console during key generation.  The password is not saved anywhere but must be added to the configuration else the key will not be able to be decrypted.  Passwords can be added to the json config either inline using `"passwords":[]`, or stored in an external file that is referenced by `"passwordFile": "Path"`.  Note that the number of arguments/file-lines provided must equal the total number of private keys.  For example, if there are 3 total keys and the second is not password secured, the 2nd argument/line must be blank or contain dummy data.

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

Tessera uses Argon2 in the process of encrypting private keys. There are default options, but if you wish to override the default options, you may provide the overrides by specifying an override file as such:
```
tessera -keygen -filename /path/to/key1 -keygenconfig /path/to/argonoptions.json
```

The options file should have the following format, and all options should be present, with the below being the set of default options used:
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
### SSL Config - How-to

Communications via TLS/SSL can be enabled by setting `"tls": "STRICT"`. If the value is set to `"OFF"`, the rest of the SSL configuration will not be considered.

> If using TLS make sure to update the hostname of the node to use `https` instead of `http`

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