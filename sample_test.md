houseappfactory-starter/sample_test.go
```go
package cli_test

import (
    "bytes"
    "testing"

    "github.com/example/houseappfactory/internal/cli"
    "github.com/spf13/cobra"
    "github.com/stretchr/testify/assert"
)

func executeCommand(root *cobra.Command, args ...string) (output string, err error) {
    buf := new(bytes.Buffer)
    root.SetOut(buf)
    root.SetErr(buf)
    root.SetArgs(args)
    err = root.Execute()
    return buf.String(), err
}

func TestCreateAppCommandRequiresName(t *testing.T) {
    root := cli.NewRootCommand()
    out, err := executeCommand(root, "create-app")
    assert.Error(t, err)
    assert.Contains(t, out, "required flag")
}

func TestVersionCommand(t *testing.T) {
    root := cli.NewRootCommand()
    out, err := executeCommand(root, "version")
    assert.NoError(t, err)
    assert.Contains(t, out, "houseappfactory v0.1.0")
}

```