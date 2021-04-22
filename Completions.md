
The library is also made so that you can easily write and bind completers for:
- Command arguments
- Command option arguments

There are two types of completions functions:
- `CompletionFunc`, which only requires you to return zero or more completion groups
- `CompletionFuncDynamic` which requires you to manage the prefix returned to the shell.

A seen in the last section, [Default Completers](https://github.com/maxlandon/gonsole/wiki/Completions#default-completers), 
some default completers are available to you for binding to your commands, like a path completer (really cumbersome to write).


# Writing a Completer

For each completion function types, an example is given below.


## CompletionFunc

A few notes on the example below:
- We don't test for the prefix, we just populate the candidates into the group.
- We can access all the settings of the group (display type, max printed suggestions, etc)
- We can return multiple groups for this completer, in case you want more structure.


```go
// ClientInterfaceAddrs - All addresses (IPv4/v6) of the console-running host.
func (c *CommandCompleter) ClientInterfaceAddrs() (comps []*readline.CompletionGroup) {

	// Completions
	comp := &readline.CompletionGroup{
		Name:        "client addresses",
		MaxLength:   5,
		DisplayType: readline.TabDisplayGrid,
	}
	var suggestions []string

	ifaces, _ := net.Interfaces()
	for _, i := range ifaces {
		addrs, err := i.Addrs()
		if err != nil {
			continue
		}

		for _, a := range addrs {
			ip, _, err := net.ParseCIDR(a.String())
			if err != nil {
				continue
			}
			suggestions = append(suggestions, ip.String())
		}
	}

	comp.Suggestions = suggestions

	return []*readline.CompletionGroup{comp}
}
```

## CompletionFuncDynamic 

Dynamic prefix completers are also accepted, although you should not need those very often. Some default completers
provided with this library are such dynamic prefix completers, like `LocalPath` and `LocalPathAndFiles`. Below
is an example URL completer. A few notes:

- The example belows shows how you can use console state introspection (what current menu are we in ?)
- You can see that we return the prefix depending on where we are in the URL string.
- All other settings of the completion groups are still available to you for customization.
- The `NoSpace` boolean is used to ensure inserting the scheme (http://) will not automatically add a space after.


```go
func CompleteURL(last string) (prefix string, completions []*readline.CompletionGroup) {

        var urlShemes = []string{ "tcp", "http", "https" }

	// Normally, when we enter the function the last input should be nil
	// because we don't "append" a URL to anything  without a space (usually).
	// If its the case, just return schemes with ://
	// Also, we ask the shell not to add a space when inserting the completion
	// because we are not done with the URL yet.
	if last == "" || last == " " {
		completion := &readline.CompletionGroup{
			Name:        "stager protocol",
			MaxLength:   5,
			DisplayType: readline.TabDisplayGrid,
			NoSpace:     true,
		}
		for _, sch := range urlShemes {
			completion.Suggestions = append(completion.Suggestions, sch+"://")
		}
		return last, []*readline.CompletionGroup{completion}
	}

	// If not empty, and the last is suffixed by ://
	// return a list of hosts like for other completions.
	if strings.Contains(last, "://") {

		// Trim the input from the scheme://, otherwise no hosts will match
		parts := strings.Split(last, "://")
		var host string
		if len(parts) > 1 {
			host = parts[1] // Just keep the host, if empty its not a problem.
		}

		if Console.CurrentContext().Name == "server" {
			// Client IPv4/IPv6 interfaces
			comp := Console.Completer.ClientInterfaceAddrs()
			for _, grp := range comp {
				var suggs []string
				for _, sugg := range grp.Suggestions {
					if strings.HasPrefix(sugg, host) {
						suggs = append(suggs, sugg)

					}
				}
				grp.Suggestions = suggs
			}
			completions = append(completions, comp...)

			return host, completions
		}

		if Console.CurrentContext().Name == "sliver" {
			// Else we are starting a handler, or something like. Separate group for active session
			comp := ActiveSessionIfaceAddrs()
			for _, grp := range comp {
				var suggs []string
				for _, sugg := range grp.Suggestions {
					if strings.HasPrefix(sugg, host) {
						suggs = append(suggs, sugg)

					}
				}
				grp.Suggestions = suggs
			}
			completions = append(completions, comp...)

			return host, completions
		}
	}

	return
}
```


# Binding Completions

Once you have written completions for either a command argument or an option argument, 
you can bind them to your command. Building on our previous command examples, and a few notes:

- Notice, when we bind the completers, that we use **the case sensitive name of the field we want to complete.**
- Notice that the function used to bind is different if we want to bind dynamic prefix completers.

```go

// Declaring the command
type MyCommand struct {
        // Arguments
        Args struct {
                Path string         `description:"path the file we want to copy"`
                Iterations uint64   `description:"number of times we will copy"`
                OtherFiles []string `description:"at least 2 other to files to copy" required:"2"`

        } `positional-args:"yes" required:"yes"` // required, here makes all arguments required by default

        // Options
	CoreOptions struct {
		Format   string `long:"format" short:"f" description:"output formats (exe, shared (DLL), service (see 'psexec' for info), shellcode (Windows only)" default:"exe" value-name:"stage formats"`
		Save     string `long:"save" short:"s" description:"directory/file where to save binary"`
		Debug    bool   `long:"debug" short:"d" description:"enable debug features (incompatible with obfuscation, and prevailing)"`
	} `group:"core options"`
}

        // Binding the command
	myCommand := serverMenu.AddCommand("mycommand",                                     // The name by which you invoke the command
		"a short description that will be used by completions and hints",           // Short description
		"a longer description, printed when -h flags or help commands are invoked", // Long description
		"core",                                                                     // The group of the command (for logical structuring purposes)
		[]string{""},                                                               // Any filters which might hide/show the command
		func() interface{} { return &MyCommand{} })                                // Generator function, yielding instances of this command. RETURN A POINTER TO THE STRUCT !


        // Binding completions to some of the Command arguments
        myCommand.AddArgumentCompletionDynamic("Path", console.Completer.LocalPathAndFiles) // Dynamic path completion
        myCommand.AddArgumentCompletion("OtherFiles", console.Completer.ClientInterfaceAddrs) // simple completion
        
        // Binding completions to some of the Option arguments
        myCommand.AddOptionCompletionDynamic("Save", console.Completer.LocalPathAndFiles)
        myCommand.AddOptionCompletion("Format", console.Completer.ClientInterfaceAddrs) // Not logical, just for demo.
```


# Default Completers

As you saw in the example above, some of the completers we bound are accessed via the `console.Completer`.
This is because this library offers a few completers that will (should ?) work out of the box. The list
of these is the following:

- `LocalPath` - Completion of directory paths
- `LocalPathAndFiles` - Completion of directory and files paths
- `ClientInterfaceAddrs` - All IPv4/v6 addresses found on the host.
- `ClientInterfaceNetworks` - All IPv4/v6 networks (CIDR notation) found on the host.
- `EnvironmentVariables` - All environement variables found on the host with `os.GetEnv()`

You can bind these completers to any command argument or option.
