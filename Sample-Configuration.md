## Sample file
Below is a sample configuration json documenting the datatypes for each attribute.  Examples of config files can also be found in the codebase (e.g. [here](https://github.com/QuorumEngineering/tessera/blob/master/tessera-app/src/main/resources/config1.json)) 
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