houseappfactory-starter/cmd/houseappfactory/main.go

```go
package main

import (
    "fmt"
    "os"

    "github.com/example/houseappfactory/internal/cli"
)

func main() {
    rootCmd := cli.NewRootCommand()
    if err := rootCmd.Execute(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}

```