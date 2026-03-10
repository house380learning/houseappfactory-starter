vault-commands.sh
```bash
#!/usr/bin/env bash
set -euo pipefail

# Assumes VAULT_ADDR and VAULT_TOKEN are set in environment
VAULT_ADDR=${VAULT_ADDR:-http://127.0.0.1:8200}
VAULT_TOKEN=${VAULT_TOKEN:-root}

export VAULT_ADDR
export VAULT_TOKEN

# Create policy
vault policy write houseappfactory vault-policy.hcl

# Create a secret for demo
vault kv put secret/houseappfactory/db DATABASE_URL="postgres://user:pass@localhost:5432/houseapp?sslmode=disable"

echo "Vault policy and demo secret created."

```