# Migration Utilities
Two utilities are included to help with migrating existing Constellation configurations and datastores for use with Tessera.

## Configuration Migration Utility
This utility will generate a `.json` format configuration file compatible with Tessera from an existing `.toml` Constellation config file.  The `.json` file will be saved locally to be used when running Tessera.  Specific condfiguration items can be overridden during the migration process if required.

First create an `alias` to make running the utility commands simpler:

```
alias tessera-config-migration="java -jar /path/to/config-migration-${version}-cli.jar
```

Most of the Constellation configuration command line parameters are supported.  For details of the Constellation configuration see the [Constellation documentation](https://github.com/jpmorganchase/constellation,"Constellation docs").

To see the CLI help with details on overriding specific configuration items from a `.toml` file, run:
```
tessera-config-migration help
```

To migrate a `.toml` file to `.json` with no overrides, run:
```
tessera-config-migration /path/to/constellation-config.toml
```