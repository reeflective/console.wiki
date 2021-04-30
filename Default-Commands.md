
# Why default commands ?

Some default commands might be useful if you want:
- To manage the console configuration on the fly, and export/save it
- Print help for commands or menus, without passing `-h` options to commands.

These commands are not automatically bound to the console.


# Binding default commands

### Help

To add a `help` command:
```go
// We add the help command in the "core" group.
console.AddHelpCommand("core")
```

You can then use this command like this:
```
$ help <command> <subcommand> <sub-subcommand> ...
```

### Config

To add the `config` command and all its builtin subcommands, available in **all** menus:
```go
// The command will be used with `config` (so you can avoid collisions with your owns), in the "core" group.
console.AddConfigCommand("config", "core")
```


# Adding subcommands to the config command

Because you might want to add specialized subcommands to the config command (a prime example 
would be that you want to save the client configuration remotely, not just as file), you can 
bind any number of specialized commands to it.

Below is such an example of a command, that takes the current configuration and sends it 
to a server. (Details on the command declaration and binding are found in the next page):

```go
// SaveConfig - Save the current console configuration.
type SaveConfig struct{}

// Execute - Save the current console configuration.
func (c *SaveConfig) Execute(args []string) (err error) {

        // Get the configuration from the console
	currentConf := console.ExportConfig()
	confBytes, err := json.Marshal(currentConf)
	if err != nil {
		fmt.Printf(util.Error+"Error marshaling config: %s\n", err.Error())
	}

	req := &clientpb.SaveConsoleConfigReq{
		Config: confBytes,
	}
	res, err := transport.RPC.SaveUserConsoleConfig(context.Background(), req, grpc.EmptyCallOption{})
	if err != nil {
		fmt.Printf(util.RPCError+"%v\n", err)
		return
	}

	if res.Response.Err != "" {
		fmt.Printf(util.Error+"Error saving config: %s\n", res.Response.Err)
	} else {
		fmt.Printf(util.Info + "Saved console config\n")
	}
	return
}
```

And then, once declared, binding this command to the config root command:

```go
	console.AddConfigSubCommand("save",
		"save the current console configuration on the server, to be used by all clients of this user",
		"",
		"user-added config commands",
		[]string{""},
		func() interface{} { return &SaveConfig{} })
```

Any level of nesting is possible on this subcommand as well: the function above returns 
a `*Command` type to which you can attach everything like in other commands.

![config-save-pic](https://github.com/maxlandon/gonsole/blob/assets/config-save.png)
