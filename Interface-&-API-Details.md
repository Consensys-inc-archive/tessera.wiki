## Interface Details

### HTTP (Public API)

Tessera nodes communicate with each other for:

- Node/network discovery
- Sending/Receiving encrypted payloads

The following endpoints are advertised on this interface:

- `/version`
- `/upcheck`
- `/push`
- `/resend`
- `/partyinfo`
- `/delete`

### Unix Domain Socket (Private API)

Quorum uses this API to:
- Check if the local Tessera node is running.
- Send and receive details of private transactions(hash).

The following endpoints are advertised on this interface:
- `/version`
- `/upcheck`
- `/sendraw`
- `/receiveraw`

## API Details

**`version`** - _Get Tessera version_

- Returns the version of Tessera that is running.

**`upcheck`** - _Check Tessera node is running_

- Returns the text "I'm up!"

**`push`** - _Push transactions between nodes_

- Persist encrypted payload received from another node.

**`resend`** - _Resend transaction_

- Resend all transactions for given key or given hash/recipient.

**`partyinfo`** - _Retrieve details of known nodes_

- Request public keys/url of all known peer nodes.

**`sendraw`** - _Send transaction bytestring_

- Send transaction payload bytestring from Quorum to Tessera node. Tessera sends the transaction hash in the response back. 

**`receiveraw`** - _Receive transaction bytestring_ 

- Receive decrypted bytestring of the transaction payload from Tessera to Quorum for transactions it is party to.

**`delete`** - _Delete a transaction_ 

- Delete hashed encrypted payload stored in Tessera nodes.

For more interactions with the API see the [Swagger documentation](https://quorumengineering.github.io/tessera-swagger/index.html).