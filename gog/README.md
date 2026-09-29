# gog configuration

`icon gog -c` copies `config.json` into the configuration path reported by
`gog config path`. The file selects the encrypted file keyring for use in
containers and headless sessions. It is copied because gog updates its own
configuration.

Keep OAuth client credentials, account tokens, and keyring files local. Provide
`GOG_KEYRING_PASSWORD` through the runtime environment or a secret manager for
unattended use; never add passwords or credentials to this repository. Authorize
accounts separately with `gog auth credentials` and `gog auth add`.
