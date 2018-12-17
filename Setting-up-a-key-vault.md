The private/public key pairs used by Tessera can be [stored](Generating-&-securing-keys) in and [retrieved](Keys) from a key vault, preventing the need to store the keys locally.  The following vaults are currently supported:
* [Microsoft Azure Key Vault](https://azure.microsoft.com/en-gb/services/key-vault/)
* [Hashicorp Vault](https://www.vaultproject.io/)

This page details how to set up and configure a key vault for use with Tessera.

## Microsoft Azure Key Vault

The Microsoft Azure documentation provides much of the information needed to get started.  The information in this section has been taken from the following pages of the Azure documentation:
* https://docs.microsoft.com/en-us/azure/key-vault/quick-create-node
* https://docs.microsoft.com/en-us/azure/key-vault/key-vault-get-started

### Creating the vault
The Key Vault can be created using either the [Azure Web Portal](https://azure.microsoft.com/en-gb/features/azure-portal/) or the [Azure CLI](https://docs.microsoft.com/en-gb/cli/azure/install-azure-cli?view=azure-cli-latest).
#### Using the portal
1. Login to the Azure Portal
1. Select `Create a resource` from the sidebar
1. Search for, and select, `Key Vault`
1. Fill out the necessary fields, including choosing a suitable name and location (the list of possible locations can be found using the Azure CLI, see below), and click `Create`

#### Using the CLI
1. Login to Azure using the [Azure CLI](https://docs.microsoft.com/en-gb/cli/azure/install-azure-cli?view=azure-cli-latest)
    ```
    az login
    ```
    
1. Create a resource group, choosing a suitable name and location 

    ```
    az group create --name <rg-name> --location <location>
    ``` 
    
    To view a list of possible locations use the command 
    
    ```
    az account list-locations
    ```  

1. Create the Key Vault, choosing a suitable name and location and referencing the resource group created in the previous step
    ```
    az keyvault create --name <kv-name> --resource-group <rg-name> --location <location>
    ```
A Key Vault has now been created that can be used to store secrets.

### Configuring the vault to work with Tessera
Azure uses an Active Directory system to grant access to services.  We will create an 'application' that we will authorise to use the vault.  We will provide the credentials created as a result of this to authenticate our Tessera instance to use the key vault.  

In order for the vault to be accessible by Tessera, the following steps must be carried out:
1. Log in to the Azure Portal
1. Select `Azure Active Directory` from the sidebar 
1. Select `App registrations`, `New application registration` and complete the registration process. **Make note of the `Application ID`**.
1. Once registered, click `Settings`, `Keys`, and create a new key with a suitable name and expiration rule. **Once the key has been saved make note of the key value - this is the only opportunity to see this value!**

To authorise the newly registered app to use the Key Vault complete the following steps:
1. Select `All services` from the sidebar and select `Key vaults`
1. Select the vault 
1. Select `Access policies` and `Add new`
1. Search for and select the newly registered application as the `Principal`
1. Enable the `Get` and `Set` secret permissions 

### Enabling Tessera to use the vault
If using an Azure Key Vault, Tessera requires two environment variables to be set:
1. `AZURE_CLIENT_ID`: The `Application ID`
1. `AZURE_CLIENT_SECRET`: The application registration `key`

Both of these values can be retrieved during the application registration process as outlined above. 

## Hashicorp Vault
 The [Hashicorp Vault Getting Started documentation](https://learn.hashicorp.com/vault/) provides much of the information needed to get started.  The following section goes over some additional considerations when running Tessera with Vault.

### Configuring the vault

#### TLS
When running in production situations it is advised to configure the Vault server for 2-way (mutual) TLS communication.  Tessera also supports 1-way TLS and unsecured (no TLS) communications with a Vault server.

An example configuration for the Vault listener to use 2-way TLS is shown below.  This can be included as part of the `.hcl` used when starting the Vault server:

```
listener "tcp" {
        tls_min_version = "tls12"
        tls_cert_file = "/path/to/server.crt"
        tls_key_file = "/path/to/server.key"
        tls_require_and_verify_client_cert = "true"
        tls_client_ca_file = "/path/to/client-ca.crt"
}
```

#### Auth methods
Tessera directly supports the [AppRole](https://www.vaultproject.io/docs/auth/approle.html) auth method.  If required, other auth methods can be used by logging in outside of Tessera (e.g. using the HTTP API) and providing the resulting vault token to Tessera.  See the *Enabling Tessera to use the vault* section below for more information.

When using AppRole, Tessera assumes the default auth path to be `/approle`, however this value can be overwritten.  See [Keys](Keys) for more information.

#### Policies
To be able to carry out all possible interactions with a Vault, Tessera requires the following policy capabilities: `["create", "update", "read"]`.  A subset of these capabilities can be configured if not all functionality is required.

#### Secret engines
Tessera can read and write keys to the following secret engine type:

- [K/V Version 2](https://www.vaultproject.io/docs/secrets/kv/kv-v2.html)

The K/V Version 2 secret engine supports versioning of secrets, however only a limited number of versions are retained.  This number can be changed as part of the Vault configuration process.

### Enabling Tessera to use the vault
If using a Hashicorp Vault, Tessera requires certain environment variables to be set depending on the auth method being used.

- If using the AppRole auth method, set:
    1. `HASHICORP_ROLE_ID`
    2. `HASHICORP_SECRET_ID`

  These credentials are obtained as outlined in the [AppRole documentation](https://www.vaultproject.io/docs/auth/approle.html).  Tessera will use these credentials to authenticate with Vault.

- If using the root token or you already have a token due to authorising with an alternative method, set:
  1. `HASHICORP_TOKEN`

If using TLS, additional environment variables must be set.  See [Keys](Keys) for more information as well as details of the Tessera configuration required to retrieve keys from a Vault.