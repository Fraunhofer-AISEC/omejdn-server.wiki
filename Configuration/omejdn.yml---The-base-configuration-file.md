# Omejdn.yaml

`omejdn.yaml` is a YAML-Formatted configuration file consisting of the following configurable options

---

```
host: http://localhost:4567
```

**REQUIRED** The Omejdn host. Change this to your hostname. _No default value_

```
path_prefix: /auth/v1
```

A path prefix. The Endpoints should be mounted under this path. _Default value: empty_

```
bind_to: 0.0.0.0
```

An IP address to bind to. _Default value: 0.0.0.0_

```
allow_origin: http://localhost:4200
```

A value for the Allow Origin Header. _Default value: '*'_

```
app_env: debug
```

Can take the following values:

- `production` Do not output debug information
- `debug` Be more verbose
- `test` For testing purposes

_Default value: debug_

```
openid: true
```

This option enables the OpenID connect functionality of the application.
Note that unless this is set to true, the authorization endpoint will reject any request. _Default: false_

```
token:
  expiration: 3600
  signing_key: omejdn_priv.pem
  algorithm: RS256
  audience: TestServer
  issuer: http://localhost:4567
```

**Required** Parameters affecting the issued access tokens. Specified are

- `expiration` The token lifetime in seconds
- `signing key` The location of a PEM Key used for signing access tokens, relative to the Omejdn root folder.
- `algorithm` The signature algorithm to use.
- `audience` The default audience contained in the access token. Clients may request other audiences by sending one or more `resource` arguments with their query.
- `issuer` The issuer included in the access token. This will usually match the host URI.

_No default value_

```
id_token:
  expiration: 3600
  signing_key: omejdn_priv.pem
  algorithm: RS256
  issuer: http://localhost:4567
```

**REQUIRED IF `openid: true`** Parameters affecting the issued identity tokens. See `token` except that no audience is given.
_No default value_

```
user_backend: [yaml]
```

**REQUIRED** The enabled user backends. User backends must be configured in `user_backend.yml`. _No default value_

```
user_backend_default: yaml
```

**REQUIRED** The default user backend for users created via the Admin API. Must match one of the values specified in `user_backend`
_No default value_

```
user_selfservice:
  enabled: true
  allow_deletion: true
  allow_password_change: true
  editable_attributes: [name, family_name]
```

Options for the User Selfservice API. Specified are:

- `enabled` API Master Switch, set to true to enable the API
- `allow_deletion` Whether users may delete themselves
- `allow_password_change` Whether users may change their password
- `editable_attributes` A whitelist of attributes editable via the API.

_Default: Not enabled_

```
no_password_login: false
```

Hide the password login when authorizing. Users may still use other Providers. _Default: false_