## Generating keys
 
Key generation can be used in multiple ways:

1. Generate a key pair and save in new files `.pub` and `.key`:  
    ```
    tessera -keygen
    ```

    The `-filename` option can be used to specify alternate filepaths.  Multiple key pairs can be generated at the same time by providing a comma-separated list of values:
    ```
    tessera -keygen -filename /path/to/key1,/path/to/key2
    ```

1. Generate a key pair and save to an Azure Key Vault as secrets with IDs `Pub` and `Key`:
    ```
    tessera -keygen -keygenvaulturl <url>
    ```
    
    The `-filename` option can be used to specify alternate IDs.  Multiple key pairs can be generated at the same time by providing a comma-separated list of values:
    ```
    tessera -keygen -keygenvaulturl <url> -filename id1,id2
    ```

1. Generate a key pair, save to files and then start Tessera using a provided config
    ```
    tessera -keygen -configfile /path/to/config.json
    ```
    ```
    tessera -keygen -filename key1 -configfile /path/to/config.json 
    ```
    Tessera loads `config.json` as usual includes the newly generated key data before starting.  
    
    An updated `.json` configfile is printed to the terminal (or to a file if using the `-output` CLI option).  No changes are made to the `config.json` file itself.

### Securing private keys
Generated private keys can be encrypted with a password.  This is prompted for on the console during key generation.  The password is not saved anywhere but must be added to the configuration else the key will not be able to be decrypted.  Passwords can be added to the json config either inline using `"passwords":[]`, or stored in an external file that is referenced by `"passwordFile": "Path"`.  Note that the number of arguments/file-lines provided must equal the total number of private keys.  For example, if there are 3 total keys and the second is not password secured, the 2nd argument/line must be blank or contain dummy data.

Tessera uses Argon2 in the process of encrypting private keys. If you wish to alter the default Argon2 configuration, an override file can be provided:
```
tessera -keygen -filename /path/to/key1 -keygenconfig /path/to/argonoptions.json
```

The default Argon2 options are shown below.  Any override file must have the same format and all options must be provided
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

## Updating password protected private keys
It may become necessary to update the password that is used to lock a private key.

### Points to note
* A private key can only have it's password changed if the key is located on the filesystem (i.e. inline keys cannot be changed).
* You can update a password protected key, lock a previously unlocked key, or unlock a previously locked key.
* You cannot start the application directly after updating private key passwords. The application will exit after the updating operation is completed.

### CLI options
The basic option that must be specified is the location of the private key.
```
tessera --keys.keyData.privateKeyPath <path to keyfile>
```

If the key has been locked previously, then a password must be supplied to unlock it. This can be provided directly on the command line, or you can specify a file for extra security, e.g.
```
tessera --keys.keyData.privateKeyPath <path to keyfile> --keys.passwords <password>
```
or
```
tessera --keys.keyData.privateKeyPath <path to keyfile> --keys.passwordFile <path to password file>
```

If you wish to use different Argon2 options from the defaults, then they can be specified individually (although all are specified here), e.g.
```
tessera --keys.keyData.privateKeyPath <path to keyfile> --keys.keyData.config.data.aopts.algorithm <algorithm> --keys.keyData.config.data.aopts.iterations <iterations> --keys.keyData.config.data.aopts.memory <memory> --keys.keyData.config.data.aopts.parallelism <parallelism>
```
You can read what the varying options mean on the [Argon2 Github page](https://github.com/P-H-C/phc-winner-argon2).
