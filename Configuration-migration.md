## Configuration Migration Utility
This utility will generate a Tessera compatible `.json` format configuration file from an existing Constellation `.toml` configuration file.  The `.json` file will be saved locally to be used when running Tessera.  Individual configuration parameters can be overridden during the migration process if required.

To make running the utility commands simpler, you can first create an `alias`:

```
alias tessera-config-migration="java -jar /path/to/tessera/config-migration/target/config-migration-${version}-cli.jar"
```

Most of the Constellation configuration command line parameters are supported.  For details of the Constellation configuration see the [Constellation documentation](https://github.com/jpmorganchase/constellation).

To see the CLI help which provides details on overriding specific configuration items from a `.toml` file, run:
```
tessera-config-migration help
```

To migrate a `.toml` file to `.json` with no overrides, run:
```
tessera-config-migration --tomlfile="/path/to/constellation-config.toml"
```

By default, the generated `.json` config will be printed to the console and saved to `./tessera-config.json`.  To save to another location/with a different filename use the `--outputfile <PATH>` CLI option.

#### Note about `ipwhitelist`
Unlike Constellation, Tessera does not use a separate `ipwhitelist`.  If `useWhiteList` is set to `true` in the `.json` config then the `peers` list will be used as the whitelist.  

If `ipwhitelist` is provided in an existing `.toml` config file then this will only be used to set `useWhiteList: true`; any nodes included in this list will not be added by default to the Tessera config.  Make sure to add any nodes that were only included in `ipwhitelist` to `peers` after using the utility.

#### Validation
Validation is applied to the generated config. Messages will be printed to the terminal if the validation identifies issues.  For example, if a `hostname` is not provided then the following message will be printed:
```
Warning: may not be null on property serverConfig.hostName
```
Any validation violations will have to be addressed before the config can be used with Tessera.