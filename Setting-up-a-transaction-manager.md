### Configuration

The configuration for the transaction manager is described in the [configuration overview](https://github.com/jpmorganchase/tessera/wiki/Configuration-overview), as well as [sample configurations](https://github.com/jpmorganchase/tessera/wiki/Sample-configuration).

### Flavours of transaction manager
For advanced users, you may decide on certain options for the transaction manager, or to disable other parts.

The default transaction manager comes with the standard options most setups will use, but other versions are as follows:
- GRPC communication (experimental)
- Non-remote only enclaves (named "tessera-simple")

These must be built from source and can be found inside the `tessera-dist` module.