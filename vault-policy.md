vault-policy.hcl
```hcl
# Policy: houseappfactory-app
path "secret/data/houseappfactory/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

path "auth/token/create" {
  capabilities = ["create", "read"]
}

```
