houseappfactory-starter/internal/cli/commands.go
```go
package cli

import (
    "fmt"

    "github.com/spf13/cobra"
)

func NewRootCommand() *cobra.Command {
    root := &cobra.Command{
        Use:   "houseappfactory",
        Short: "Orchestrate secure application ecosystems",
    }

    root.AddCommand(newCreateAppCommand())
    root.AddCommand(newVersionCommand())

    return root
}

func newCreateAppCommand() *cobra.Command {
    var name string
    cmd := &cobra.Command{
        Use:   "create-app",
        Short: "Create a new application in the ecosystem",
        RunE: func(cmd *cobra.Command, args []string) error {
            // Implementation should be TDD-driven; placeholder returns nil
            fmt.Printf("create-app called with name=%s\n", name)
            return nil
        },
    }
    cmd.Flags().StringVar(&name, "name", "", "Application name")
    _ = cmd.MarkFlagRequired("name")
    return cmd
}

func newVersionCommand() *cobra.Command {
    return &cobra.Command{
        Use:   "version",
        Short: "Print version",
        Run: func(cmd *cobra.Command, args []string) {
            fmt.Println("houseappfactory v0.1.0")
        },
    }
}

```