```go
package config

import (
    "os"
)

type Config struct {
    VaultAddr   string
    VaultToken  string
    DatabaseURL string
    Env         string
}

func LoadFromEnv() *Config {
    return &Config{
        VaultAddr:   os.Getenv("VAULT_ADDR"),
        VaultToken:  os.Getenv("VAULT_TOKEN"),
        DatabaseURL: os.Getenv("DATABASE_URL"),
        Env:         os.Getenv("ENV"),
    }
}

```