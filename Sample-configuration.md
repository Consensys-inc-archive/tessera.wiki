Below is a sample configuration json documenting the datatypes for each attribute.  Examples of config files can also be found in the codebase. 
#Legacy settings
```json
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
    "communicationType": "enum REST,GRPC",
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
    "hashicorpKeyVaultConfig": {
        "url": "Hashicorp Vault url",
        "approlePath": "String (defaults to 'approle' if not set)",
        "tlsKeyStorePath": "Path to jks key store",
        "tlsTrustStorePath": "Path to jks trust store"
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
        "azureVaultPrivateKeyVersion": "String",
        "publicKey": "String",
        "publicKeyPath": "Path",
        "azureVaultPublicKeyId": "String",
        "azureVaultPublicKeyVersion": "String",
        "hashicorpVaultSecretEngineName": "String",
        "hashicorpVaultSecretName": "String",
        "hashicorpVaultSecretVersion": "Integer (defaults to 0 (latest) if not set)",
        "hashicorpVaultPrivateKeyId": "String",
        "hashicorpVaultPublicKeyId": "String"
      }
    ]
  },
  "alwaysSendTo": [
     "String..."
  ],
  "unixSocketFile": "Path"
}
```

#Modular settings
```json
{
  "useWhiteList": "boolean",
  "jdbc": {
    "url": "String",
    "username": "String",
    "password": "String"
  },
  "serverConfigs":[
        {
            "app":"ThirdParty",
            "enabled": true,
            "serverSocket":{
                "type":"INET",
                "port": 9081,
                "hostName": "http://localhost"
            },
            "communicationType" : "REST"
        },
        {
            "app":"Q2T",
            "enabled": true,
            "serverSocket":{
                "type":"UNIX",
                "path":"/Users/peter/IdeaProjects/quorum-examples/examples/7nodes/qdata/c1/tm.ipc"
            },
            "communicationType" : "UNIX_SOCKET"
        },
        {
            "app":"P2P",
            "enabled": true,
            "serverSocket":{
                "type":"INET",
                "port": 9001,
                "hostName": "http://localhost"
            },
            "sslConfig": {
                "tls": "OFF",
                "generateKeyStoreIfNotExisted": true,
                "serverKeyStore": "/Users/peter/IdeaProjects/quorum-examples/examples/7nodes/qdata/c1/server1-keystore",
                "serverKeyStorePassword": "quorum",
                "serverTrustStore": "/Users/peter/IdeaProjects/quorum-examples/examples/7nodes/qdata/c1/server-truststore",
                "serverTrustStorePassword": "quorum",
                "serverTrustMode": "TOFU",
                "knownClientsFile": "/Users/peter/IdeaProjects/quorum-examples/examples/7nodes/qdata/c1/knownClients",
                "clientKeyStore": "/Users/peter/IdeaProjects/quorum-examples/examples/7nodes/qdata/c1/client1-keystore",
                "clientKeyStorePassword": "quorum",
                "clientTrustStore": "/Users/peter/IdeaProjects/quorum-examples/examples/7nodes/qdata/c1/client-truststore",
                "clientTrustStorePassword": "quorum",
                "clientTrustMode": "TOFU",
                "knownServersFile": "/Users/peter/IdeaProjects/quorum-examples/examples/7nodes/qdata/c1/knownServers"
            },
            "communicationType" : "REST"
        }
    ],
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
    "hashicorpKeyVaultConfig": {
        "url": "Hashicorp Vault url",
        "approlePath": "String (defaults to 'approle' if not set)",
        "tlsKeyStorePath": "Path to jks key store",
        "tlsTrustStorePath": "Path to jks trust store"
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
        "azureVaultPrivateKeyVersion": "String",
        "publicKey": "String",
        "publicKeyPath": "Path",
        "azureVaultPublicKeyId": "String",
        "azureVaultPublicKeyVersion": "String",
        "hashicorpVaultSecretEngineName": "String",
        "hashicorpVaultSecretName": "String",
        "hashicorpVaultSecretVersion": "Integer (defaults to 0 (latest) if not set)",
        "hashicorpVaultPrivateKeyId": "String",
        "hashicorpVaultPublicKeyId": "String"
      }
    ]
  },
  "alwaysSendTo": [
     "String..."
  ],
  "unixSocketFile": "Path"
}
```