## Running Tessera
The only mandatory parameter for running a minimal Transaction Manager is the location of the configuration file to use.
Use the `-configfile <path>` argument to specify the location of the config file.

Other CLI arguments can be passed, and details of these commands can be found in their respective pages - particularly around key vaults and key generation.

### Databases
By default, Tessera uses an H2 file-based database, but any JDBC compatible database can be used.

To do this, add the necessary drivers to the classpath, and run the `com.quorum.tessera.Launcher` class, like the following:

```
java -cp some-jdbc-driver.jar:/path/to/tessera-app.jar:. com.quorum.tessera.Launcher
```

For example, to use Oracle database: 
```
java -cp ojdbc7.jar:tessera-app.jar:. com.quorum.tessera.Launcher -configfile config.json
```

Some DDL scripts have been provided for more popular databases, but feel free to adapt these to whichever database you wish to use.

### Configuration

The configuration for the transaction manager is described in the [configuration overview](https://github.com/jpmorganchase/tessera/wiki/Configuration-overview), as well as [sample configurations](https://github.com/jpmorganchase/tessera/wiki/Sample-configuration).

### Flavours of transaction manager
For advanced users, you may decide on certain options for the transaction manager, or to disable other parts.

The default transaction manager comes with the standard options most setups will use, but other versions are as follows:
- GRPC communication (experimental)
- Non-remote only enclaves (named "tessera-simple")

These must be built from source and can be found inside the `tessera-dist` module.