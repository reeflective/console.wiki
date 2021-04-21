
One advantage of this library is that you can still query the go-flags Command API from within
your commands implementation, because at the point in the program where your command is executed,
everything in the library is instantiated and working.

Below is an example of the things you might want to check, but most of the time you won't need these.

```go
```go
// MyCommand - A go-flags compatible command

// Your current console instance, accessed however you wish
var console *gonsole.Console 

type MyCommand struct {
        // Arguments
        Args struct {
                Path string         `description:"path the file we want to copy"`
                Iterations uint64   `description:"number of times we will copy"`
                OtherFiles []string `description:"at least 2 other to files to copy" required:"2"`

        } `positional-args:"yes" required:"yes"` // required, here makes all arguments required by default

        // Options
	CoreOptions struct {
		Platform string `long:"platform" short:"O" description:"os/arch target platform (completed)" default:"windows/amd64" value-name:"target platform"`
		Format   string `long:"format" short:"f" description:"output formats (exe, shared (DLL), service (see 'psexec' for info), shellcode (Windows only)" default:"exe" value-name:"stage formats"`
		Profile  string `long:"profile-name" description:"implant profile name to use (use with generate-profile)"`
		Name     string `long:"name" short:"N" description:"implant name to use (overrides random name generation)"`
		Save     string `long:"save" short:"s" description:"directory/file where to save binary"`
		Debug    bool   `long:"debug" short:"d" description:"enable debug features (incompatible with obfuscation, and prevailing)"`
	} `group:"core options"`
}

// Execute - The actual command implementation. The args parameter is not the args
// of the command itself, but any aditional arguments that go-flags could not have 
// parsed into the command struct fields.
func (m *MyCommand) Execute(args []string) (err error) {

        myGoFlagCommand := console.CommandParser().Find("myCommand")

        // Check that the user has set an option
        isSet := myGoFlagCommand.FindOptionByLongName("platform").IsSet

        if isSet {
                fmt.Println("The go-flags lib tells us that the user has set the plaform option")
        }

        // You can query contexts, change their values, add commands, etc...

        return
}
```
