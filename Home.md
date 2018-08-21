This is the wiki for Tessera, a stateless Java system that is used to enable the encryption, decryption, and distribution of private transactions for Quorum.  

Quorum is an Ethereum-based distributed ledger protocol with transaction privacy. For Quorum-related information see the [Quorum project repository](https://github.com/jpmorganchase/quorum).

## Notation used in this Wiki
### JAR Paths
The execution of JARs is referenced in a summarised form in this wiki.  For example:
```
tessera <OPTIONS>
```
can be interpreted as executing the Tessera jar, i.e.:
```
java -jar path/to/tessera-app-{version}-app.jar <OPTIONS>
```

As described in the [README](https://github.com/jpmorganchase/tessera), an alias can be created to achieve this on your machine.

The Tessera, Config Migration Utility and Data Migration Utility JARs can each be downloaded from the [releases page](https://github.com/jpmorganchase/tessera/releases), or they can be built from source using Maven (see the [README](https://github.com/jpmorganchase/tessera) for details on how to do this).

### File Paths
File paths are often referenced in this wiki as:
```
/path/to/file
```
where a specific path is not provided to account for your particular preferences and directory structure.

## Wiki Contents
### [Configuration](https://github.com/jpmorganchase/tessera/wiki/Configuration)
* #### [Sample Configuration](https://github.com/jpmorganchase/tessera/wiki/Sample-Configuration)

### [How Tessera works](https://github.com/jpmorganchase/tessera/wiki/How-Tessera-works)

### [Interface & API Details](https://github.com/jpmorganchase/tessera/wiki/Interface-&-API-Details)

### [Migrating from Constellation to Tessera](https://github.com/jpmorganchase/tessera/wiki/Migrating-from-Constellation-to-Tessera)

### [Monitoring](https://github.com/jpmorganchase/tessera/wiki/Monitoring)

### [What's next](https://github.com/jpmorganchase/tessera/wiki/What's-next)

### [Developer Notes](https://github.com/jpmorganchase/tessera/wiki/Developer-Notes)