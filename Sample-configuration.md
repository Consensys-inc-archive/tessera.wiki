Below is a sample configuration json documenting the datatypes for each attribute.  Examples of config files can also be found in the codebase. 
```
{
  "useWhiteList": "boolean",
  "jdbc": {
    "url": "String",
    "username": "String",
    "password": "String"
  },
  "server": {
    "hostName": "url e.g. http://127.0.0.1:9001/",
    "port": "int",
    "grpcPort": "int",
    "communicationType": "enum REST,GRPC,UNIX_SOCKET"
    "sslConfig": {
      "tls": "enum STRICT,OFF",
      "generateKeyStoreIfNotExisted": "boolean",
      "serverKeyStore": "Path",
      "serverTlsKeyPath": "Path",
      "serverTlsCertificatePath": "Path",
      "serverKeyStorePassword": "String",
      "serverTrustStore": "Path",
      "serverTrustCertificates": [
        "Path..."
      ],
      "serverTrustStorePassword": "String",
      "serverTrustMode": "Enumeration: CA, TOFU, WHITELIST, CA_OR_TOFU, NONE",
      "clientKeyStore": "Path",
      "clientTlsKeyPath": "Path",
      "clientTlsCertificatePath": "Path",
      "clientKeyStorePassword": "String",
      "clientTrustStore": "Path",
      "clientTrustCertificates": [
        "Path..."
      ],
      "clientTrustStorePassword": "String",
      "clientTrustMode": "Enumeration: CA, TOFU, WHITELIST, CA_OR_TOFU, NONE",
      "knownClientsFile": "Path",
      "knownServersFile": "Path"
    },
    "influxConfig": {
      "hostName": "url e.g. http://hostname",
      "port": "int",
      "pushIntervalInSecs": "int",
      "dbName": "String"
    }
  },
  "peer": [
    {
      "url": "url e.g. http://127.0.0.1:9000/"
    }
  ],
  "keys": {
    "passwords": [
      "String..."
    ],
    "passwordFile": "Path",
    "azureKeyVaultConfig": {
      "url": "Azure Key Vault url"
    },
    "keyData": [
      {
        "config": {
          "data": {
            "aopts": {
              "variant": "Enum : id,d or i",
              "memory": "int",
              "iterations": "int",
              "parallelism": "int"
            },
            "bytes": "String",
            "snonce": "String",
            "asalt": "String",
            "sbox": "String",
            "password": "String"
          },
          "type": "Enum: argon2sbox or unlocked. If unlocked is defined then config data is required. "
        },
        "privateKey": "String",
        "privateKeyPath": "Path",
        "azureVaultPrivateKeyId": "String",
        "publicKey": "String",
        "publicKeyPath": "Path",
        "azureVaultPublicKeyId": "String"
      }
    ]
  },
  "alwaysSendTo": [
     "String..."
  ],
  "unixSocketFile": "Path"
}
```