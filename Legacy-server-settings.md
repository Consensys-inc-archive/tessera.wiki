**Important**

Legacy server settings were part of Tessera v0.5, v0.6 and v0.7. They have deprecated for, but still work with, v0.8 and v0.9 and may be removed for any future versions.

---

The server settings are defined as following:

```
"server": {
  "hostName":       "<Hostname to advertise. Includes url scheme but not port e.g. http://myhost.com>",
  "port":           "<Port that will be used to expose Tessera services>",
  "bindingAddress": "<Full interface to bind. Includes URL scheme and port. e.g. http://0.0.0.0:9999>"
  "sslConfig":      <...>
}
```

<br>
<br>

If the address to advertise keys on is the same as the address you wish to bind to, then the `bindingAddress` may be omitted, for example:
```
"server": {
  "hostName": "http://myhost.com",
  "port": "9999",
  "sslConfig": <...>
}
```
