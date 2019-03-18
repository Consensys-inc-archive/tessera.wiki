## Configuration

The configuration for the enclave is designed to the same as for the Transaction Manager.

The configuration required is minimal, and only requires the following from the main config:
```json
{
    "serverConfigs": [{
            "app": "ENCLAVE",
            "enabled": true,
            "serverAddress": "http://localhost:8080",
            "communicationType": "REST",
            "bindingAddress": "http://0.0.0.0:8080"
        }],
    "keys": {
        "keyData": [{
            "privateKey": "yAWAJjwPqUtNVlqGjSrBmr1/iIkghuOh1803Yzx9jLM=",
            "publicKey": "/+UuD63zItL1EbjxkKUljMgG8Z1w0AJ8pNOR4iq2yQc="
        }]
    },
    "alwaysSendTo": []
}
```

The keys are the same as the Transaction Manager configuration, and can use all the key types including vaults.