# scope_mapping.yml

This YAML-Formatted file specifies contains key-value pairs where

- each key is a scope a client might request access to
- the corresponding value is an array containing several claims

During authorization, clients are only granted scopes where if the user contains at least one of the corresponding claims as a key in their attributes.

Issued access tokens, where a scope listed here is granted, will include the user/client attributes with keys equal to the claims.

---