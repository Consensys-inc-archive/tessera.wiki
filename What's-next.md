Development on Tessera will continue and will include performance and resiliency improvements.  Targets for the next release include:

  * Providing an internal cluster of Tessera nodes for heightened recoverability

  * Integration with key management tools for password protection (private/public keys, key store/trust store) or
    use jasypt for password encryption and storing the key securely.
  
  * Continue with transaction processing even if the recipient node is down
  
  * Automatically recover private transactions from peer nodes after data loss
  
  * Healthcheck - Implement monitoring of nodes heartbeat, network availability, throughput, peer connections etc.
                  
  * End to End performance profiling.

  * Providing Windows support 