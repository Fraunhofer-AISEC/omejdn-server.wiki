# clients.yml

`clients.yml` consists of a list of clients, each of which may have the following parameters. All attributes are **required** and, unless otherwise specified, have _no default value_.

---

```
client_id: exampleClient
```

The unique identifier for the client.

```
name: This is an example Client name
```

A human-readable name for the client.

```
allowed_scopes: [omejdn:write,openid]
```

A whitelist of scopes the client may request via the token and authorization endpoints. Upon Below a few reserved scopes:

- `openid` Required to receive identity tokens and use the userinfo endpoint
- `omejdn:*` Reserved for Omejdn APIs. 

```
allowed_resources: [http://example.org]
```

**OPTIONAL** A whitelist of resources to request. Note: To access the Omejdn API and userinfo endpoints, the allowed resources should include the Omejdn hostname specified in `omejdn.yml` concatenated with `/api` and `/userinfo` respectively.
If the default audience specified in `omejdn.yml` is not included, a client MUST explicitly request resources contained in this list.
_Defaults to allow arbitrary resources_

```
redirect_uri: http://example.org
```

The redirect URI for the client, must be specified to use the authorization endpoint.

```
attributes:
  - key: omejdn
  - value: admin
```

A list of attributes. Each attribute can have the following parameters:

- `key` **REQUIRED** the parameter name
- `value` a default value
- `dynamic` set this to true to allow requesting a value in the claims parameter when requesting a token.

Scopes of the form `a:b` may be granted for a client only if said client has an attribute with key `a` and value `b`,
while scopes of the form `a` can be granted as long as an attribute with key `a` exists.

```
import_certfile: path/to/cert
```

**OPTIONAL** One-time instruction for Omejdn to import a certificate. Can be used to set or overwrite the current client certificate.
The overwrite will be automatically removed once the certificate was imported.