### Is an Enclave required by Tessera?

A **remote** enclave is not required by Tessera, which is what this question usually means. If an `ENCLAVE` server type is not specified in the Transaction Manager configuration, then it will create a local, in memory enclave, just as prior versions did before the remote enclave was an option.