# Migration Utilities
Two utilities are included to help with migrating existing Constellation configurations and datastores for use with Tessera.  These utilites are included in the Tessera project and will be available for use after building Tessera with Maven.

## Configuration Migration Utility
This utility will generate a Tessera compatible `.json` format configuration file from an existing Constellation `.toml` configuration file.  The `.json` file will be saved locally to be used when running Tessera.  Individual configuration parameters can be overridden during the migration process if required.

To make running the utility commands simpler, you can first create an `alias`:

```
alias tessera-config-migration="java -jar /path/to/config-migration-${version}-cli.jar"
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

#### Note about `ipwhitelist`
Unlike Constellation, Tessera does not use a separate `ipwhitelist`.  If `useWhiteList` is set to `true` in the `.json` config then the `peers` list will be used as the whitelist.  

If `ipwhitelist` is provided in an existing `.TOML` config file then this will only be used to set `useWhiteList: true`; any nodes included in this list will not be added by default to the Tessera config.  Make sure to add any nodes that were only included in `ipwhitelist` to `peers` after using the utility.

## Data Migration Utility
This utility migrates a Constellation datastore (BerkeleyDB or directory/file storage) to a Tessera compatible one (H2, SQLITE).  By default Tessera uses an H2 database, however alternatives can be configured.  See the [README](https://github.com/QuorumEngineering/tessera) for more details.

To make running the utility commands simpler, you can first create an `alias`:

```
alias tessera-data-migration="java -jar /somewhere/data-migration-${version}-cli.jar"
```

CLI help can be accessed by running:
```
tessera-data-migration help

usage: tessera-data-migration
-exporttype <TYPE>   Export DB type i.e. h2, sqlite
-inputpath <PATH>    Path to input file or directory
-outputfile <PATH>   Path to output file
-storetype <TYPE>    Store type i.e. bdb, dir
```

#### Migrating BerkeleyDB (bdb)
To migrate a BerkeleyDB (bdb) database for use with Tessera you must first export your existing store using `db_dump`:
```
db_dump -f exported.txt c1/cn§.db/payload.db
```

Then run the following command to perform the migration:
```
tessera-data-migration -storetype bdb -inputpath exported.txt
```

#### Migrating Directory/File (dir) storage
For dir storage: 
```
tessera-data-migration -storetype dir -inputpath /path/to/dir
```