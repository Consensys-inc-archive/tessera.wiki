Tessera provides different types of Enclaves to suit different needs:

### Local enclave

#### What?
The local enclave is the classical option that was included in versions of Tessera prior to v0.9. This includes the enclave inside the same process and the transaction manager. This is still an option, and requires all the enclave configuration to be inside the same configuration file and the Transaction Manager configuration.

#### How to use?

In order to use the local enclave, you simply need to not specify an Enclave server type in the configuration. don't forget to specify the enclave config in the Transaction Manager config file.

See [an example](https://github.com/jpmorganchase/tessera/wiki/Setting-up-an-enclave#local-enclave).

### HTTP Enclave

#### What?
The HTTP Enclave is a remote enclave that serves RESTful endpoints over HTTP. This allows a clear separation of concerns for between the Enclave process and Transaction Manager (TM) process. The enclave must be present and running at TM startup as it will be called upon for initialisation.

#### How to use?
The HTTP enclave can be started up by specifying an `ENCLAVE` server app type, with REST as the communication type. This same configuration should be put into the TM configuration so it knows where to find the remote enclave. Remember to set TLS settings as appropriate, with the TM being a client of the Enclave.

#### Advantage?
The HTTP enclave could be deployed in a completely secure environment away from local machine where TM process runs and it adds this additional layer of security for private keys which is only accessible from HTTP enclave.

See [an example](https://github.com/jpmorganchase/tessera/wiki/Setting-up-an-enclave#remote-enclave).

### In development
Other enclave types are being worked on, including:
- Websocket
- Hardware