# Migration Utilities
Two utilities are included to help with migrating existing Constellation configurations and datastores for use with Tessera.  These utilites are included in the Tessera project and are available for use after building Tessera with Maven.

A full migration workflow would be as follows:
1. Shut down the Constellation/Quorum nodes
2. Perform [database migration](https://github.com/jpmorganchase/tessera/wiki/Data-migration)
3. Perform [configuration migration](https://github.com/jpmorganchase/tessera/wiki/Configuration-migration)
4. Start Tessera/Quorum nodes