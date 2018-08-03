## Sample file
Below is a sample configuration json showing the datatypes for each attribute:
```
{
  "useWhiteList": boolean,
  "jdbc": {
    "url": "string",
    "username": "string",
    "password": "string"
  },
  "server": {
    "hostName": "url e.g. http://127.0.0.1:9001/",
    "port": int,
    "sslConfig": {
      "tls": "enum STRICT,OFF",
      "generateKeyStoreIfNotExisted": boolean,
      "serverKeyStore": "Path",
      "serverTlsKeyPath": "Path",
      "serverTlsCertificatePath": "Path",
      "serverTrustStore": "Path",
      "serverTrustCertificates": [
        Path...
      ],
      "serverTrustMode": "Enumeration: CA, TOFU, WHITELIST, CA_OR_TOFU, NONE",
      "clientKeyStore": "Path",
      "clientTlsKeyPath": "Path",
      "clientTlsCertificatePath": "Path",
      "clientKeyStorePassword": "string",
      "clientTrustStore": "Path",
      "clientTrustCertificates": [
        Path...
      ],
      "clientTrustMode": "Enumeration: CA, TOFU, WHITELIST, CA_OR_TOFU, NONE",
      "knownClientsFile": "Path",
      "knownServersFile": "Path"
    }
  },
  "peer": [
    {
      "url": "url e.g. http://127.0.0.1:9000/"
    }
  ],
  "keys": {
    "passwords": [],
    "passwordFile": "Path"
    "keyData": [
      {
        "config": {
          "data": {
            "aopts": {
              "variant": "Enum : id,d or i",
              "memory": int,
              "iterations": int,
              "parallelism": int,
              "version": "decimal string"
            },
            "snonce": "String",
            "asalt": "String",
            "sbox": "String"
          },
          "type": "Enum: argon2sbox or unlocked. If unlocked is defined then config data is required. "
        },
        "privateKey": "String",
        "privateKeyPath": "Path",
        "publicKey": "String",
        "publicKeyPath": "Path"
      }
    ]
  },
  "alwaysSendTo": [],
  "unixSocketFile": "Path"
}
```

## Config in more detail
What follows is a more detailed look at certain aspects of the configuration.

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
```
"server": {
  "hostName": "[Hostname to bind to. Includes url scheme and port e.g. http://myhost.com:9999]",
  "port": "[Port that will be used to expose Tessera services (Same as port defined in hostName)]",
  "sslConfig": []
}
```

### SSL
```
"sslConfig": {
  "tls": "[Authentication mode : OFF,STRICT]",
  "generateKeyStoreIfNotExisted": "[boolean: Create keystore if it doesn't exist. Only works for jks, not pem.]",
  "serverKeyStore": "[Path to server keystore]",
  "serverTlsKeyPath": "[Path to server TLS key path]",
  "serverTlsCertificatePath": "[Path to server TLS cert path]",
  "serverTrustStore": "[Server trust store path]",
  "serverTrustCertificates": [
    "[Array of truststore certificates if no truststore is defined.]"
  ],
  "serverTrustMode": "[Possible values: CA, TOFU, WHITELIST, CA_OR_TOFU, NONE]",
  "clientKeyStore": "[Path to client keystore. The keystore that is used when communicating to other nodes.]",
  "clientTlsKeyPath": "[Path to client TLS Key]",
  "clientTlsCertificatePath": "[Path to client TLS cert]",
  "clientKeyStorePassword": "[Password required for client KeyStore]",
  "clientTrustStore": "[Path to client TrustStore]",
  "clientTrustCertificates": [
    "[Array of truststore certificates if no truststore is defined.]"
  ],
  "clientTrustMode": "[Possible values: CA, TOFU, WHITELIST, CA_OR_TOFU, NONE]",
  "knownClientsFile": "[TLS known clients file for the server. This contains the fingerprints of public keys of other nodes that are allowed to connect to this one.]",
  "knownServersFile": "[TLS known servers file for the client. This contains the fingerprints of public keys of other nodes that this node has encountered.]"
} 
```

### KeyData
```
"keys": {
  "passwords": [],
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
The private key file is a json fragment containing the information required to generate a private key value, e.g.:
```
"config": {
  "data": {
    "aopts": {
      "variant": "id",
      "memory": 1048576,
      "iterations": 10,
      "parallelism": 4,
      "version": "1.3"
    },
    "snonce": "x3HUNXH6LQldKtEv3q0h0hR4S12Ur9pC",
    "asalt": "7Sem2tc6fjEfW3yYUDN/kSslKEW0e1zqKnBCWbZu2Zw=",
    "sbox": "d0CmRus0rP0bdc7P7d/wnOyEW14pwFJmcLbdu2W3HmDNRWVJtoNpHrauA/Sr5Vxc"
  },
  "type": "argon2sbox"
}
```

Alternatively, rather than providing a path to the private key file, it can be nested directly into the configuration:
```
"keyData": [
  {
    "config": {
      "data": {
        "aopts": {
          "variant": "id",
          "memory": 1048576,
          "iterations": 10,
          "parallelism": 4,
          "version": "1.3"
        },
        "snonce": "x3HUNXH6LQldKtEv3q0h0hR4S12Ur9pC",
        "asalt": "7Sem2tc6fjEfW3yYUDN/kSslKEW0e1zqKnBCWbZu2Zw=",
        "sbox": "d0CmRus0rP0bdc7P7d/wnOyEW14pwFJmcLbdu2W3HmDNRWVJtoNpHrauA/Sr5Vxc"
      },
      "type": "argon2sbox"
    },
    "privateKey": "PRIVATE_KEY",
    "publicKey": "PUBLIC_KEY"
  }
]
```

### Peers
A list of URLs used by Tessera to communicate with other nodes.  Peer info is shared between nodes during runtime, but at least 1 URL must be provided so that the node can begin communications with the network.
```
"peer": [
  {
    "url": "http://myhost.com:9000/"
  },
  {
    "url": "http://myhost.com:9001/"
  },
  {
    "url": "http://myhost.com:9002/"
  }
]
```

### Unix socket file
Path to the Unix domain socket file used to communicate between Quorum and Tessera.
```
"unixSocketFile" : "/path/to/somename.ipc"
```
