
You should now have a few created menus, prompts setup for each, default commands bound.
We can now go on and look at how to declare commands and bind them to the console, and other details.


# Explanations of commands and libraries 

As said in the README, this library a wrapper around a readline console library, and the useful
[go-flags] command library. The latter uses reflection and struct fields to transform pretty much
**any** struct with **any** fields of **any** type into commands, their arguments, and their options.

However, go-flags is thought to be used in a cobra-like style, which is commands invoked from a system
shell, with a single execution lifetime, therefore with only one instance of each command struct.

Therefore, this library requires to pass these structs, but through a very simple function that will
yield such an instance at **every** console execution loop, so that options and argument values are reset.

We first start by looking at these structs, without care for the fields you can use, and later on we add 
them (with a direct link to the go-flags documentation, and a reminder of all struct tags that you can find below)


# Writing a command struct

At the simplest, declaring a command is just declaring a struct type, and a method:
```go
// MyCommand - A go-flags compatible command
type MyCommand struct {
        // We'll put arguments and options in there
}

// Execute - The actual command implementation. The args parameter is not the args
// of the command itself, but any aditional arguments that go-flags could not have 
// parsed into the command struct fields.
func (m *MyCommand) Execute(args []string) (err error) {

        return
}
```

Note that because the struct implements the `Execute(args []string) error` function, it thus implements
the `Commander` type, which is an interface that defines what is a valid command. You will/have noticed,
the `func() Commander { return &MyCommand{} }` assignments each time we bind a new command.


# Binding the command

Now that we have the command implementation stub, we need to bind it to the console. You can either bind it 
to the console itself, in which case the command is bound to the "" context, or to a given menu. 
We use our server context example here. This can be done in two ways:

- Bind it directly through a function.
- Declaring a `gonsole.Command` wrapper type and populating its fields as you wish, then bind it.


### Functions

```go
	myCommand := serverMenu.AddCommand("mycommand",                                     // The name by which you invoke the command
		"a short description that will be used by completions and hints",           // Short description
		"a longer description, printed when -h flags or help commands are invoked", // Long description
		"core",                                                                     // The group of the command (for logical structuring purposes)
		[]string{""},                                                               // Any filters which might hide/show the command
		func() Commander { return &SaveConfig{} })                                // Generator function, yielding instances of this command. RETURN A POINTER TO THE STRUCT !
```

**Notes:** 
- The `myCommand` variable that this function returns is the actual 
`gonsole.Command` wrapper, to which we will bind some completions later.
- You **MUST return a pointer** to the struct in the function generator.
- No errors are returned from this binding, because 1) if there is an error, 
the returned command will be nil, and 2) the console will print at each execution
loop the detected error, which will help you quickly debug your program.


### Command Wrapper

You can also declare and bind the command the following way:
```go
// The constructor is used to ensure no nil maps are left.
cmd := gonsole.NewCommand()

cmd.Name = "myCommand"
cmd.ShortDescription = "a short description that will be used by completions and hints"
cmd.LongDescription = "a longer description, printed when -h flags or help commands are invoked"
cmd.Group = "core"
cmd.Filters = []string{""}
cmd.Data = func() Commander { return &SaveConfig{} })
```

And then, bind it:
```go
serverMenu.Add(cmd) // The command returned is the same object.
```


# Adding Subcommands

As well, there are two ways to declare subcommands to this root `myCommand`:
- By embedding a struct marked with some fields (see below for this fields)
- By declaring a new, separated struct, and binding it to the command returned by `serverMenu.AddCommand()`


### Embedding struct fields

Building on the command struct of the beginning:

```go
// MyCommand - A go-flags compatible command
type MyCommand struct {

        // Arguments and options of the root command come here

        MySubCommand struct {

                // Arguments and options of the subcommand come here

        } `command:"mysubcommand"` // Indicates that this is struct is a subcommand, with name "mysubcommand"
}
```

Binding the `MyCommand` type will automatically bind its subcommand. However, I don't recommand using this approach,
because if you want to bind completions to this subcommands, you will have to find it in the tree later, which is 
boring and cumbersome. The next way of declaring it allows for simpler usage/modifications/addings.


### Declaring a separate command

Just declare your subcommand as you declared the root command, in a separate struct type:
```go
// MySubCommand - A go-flags compatible subcommand
type MySubCommand struct {
        // We'll put arguments and options in there
}

// Execute - The subcommand implementation.
func (m *MySubCommand) Execute(args []string) (err error) {

        return
}
```

And bind it to the root `myCommand` variable like this (or with a `Command` wrapper type as seen above):
```go
mySubCommand := myCommand.AddCommand("mySubCommand", 
                                        "short description", 
                                        "long description", 
                                        "core",
                                        []string{""},
                                        func() Commander { return &MySubCommand })  // Again: RETURN THE POINTER
```


# Command filters

In addition to contexts, you might want to make some commands only available when certain conditions are met
(for instance, Windows commands being available only if the host is on Windows, or anything else)
This what the `[]string{""}` field parameter above is used for. You can add as many filters as you need.


By default, all these filters are inactive, i.e these commands are generated and made available at each loop.
To hide all commands marked with the "filter" value, until further notice:
```go
console.HideCommands("filter")
```

And to make them available again:
```go
console.ShowCommands("filter")
```


-----
# Go-Flags struct tags

Below is a list of the available go-flags struct tags you can use, separated for commands, arguments and options.
For each subsection, an example is given for our `myCommand` and `mySubCommand` examples above.


## Commands (and subcommands)

The following struct tags can be attached to structs so that they become commands/subcommands:
```
command:              when specified on a struct field, makes the struct
                      field a (sub)command with the given name (optional)
subcommands-optional: when specified on a command struct field, makes
                      any subcommands of that command optional (optional)
alias:                when specified on a command struct field, adds the
                      specified name as an alias for the command. Can be
                      be specified multiple times to add more than one
                      alias (optional)
```

**Example**

```go
type MyCommand struct {

        // Arguments and options of the root command come here

        MySubCommand struct {

                // Arguments and options of the subcommand come here

        } `command:"mysubcommand" alias:"myalias" subcommands-optional:"yes"` 
}
```


## Arguments

**Tags**

The following struct tags can be attached to **struct** fields that are meant to be arguments. 
The arguments themselves are described below, in the example.
```
positional-args:      when specified on a field with a struct type,
                      uses the fields of that struct to parse remaining
                      positional command line arguments into (in order
                      of the fields). If a field has a slice type,
                      then all remaining arguments will be added to it.
                      Positional arguments are optional by default,
                      unless the "required" tag is specified together
                      with the "positional-args" tag. The "required" tag
                      can also be set on the individual rest argument
                      fields, to require only the first N positional
                      arguments. If the "required" tag is set on the
                      rest arguments slice, then its value determines
                      the minimum amount of rest arguments that needs to
                      be provided (e.g. `required:"2"`) (optional)

required:         if non empty, makes the option required to appear on the command
                  line. If a required option is not present, the parser will
                  return ErrRequired (optional)
```

**Example**

```go
type MyCommand struct {

        // All positional arguments used by this command
        Args struct {

        } `positional-args:"yes" required:"yes"`
}
```

**Tags**

Then, you can declare fields in this argument struct, like this:
```
positional-arg-name:  used on a field in a positional argument struct; name
                      of the positional argument placeholder to be shown in
                      the help (optional)
 
required:             The "required" tag can be set on the individual rest argument
                      fields, to require only the first N positional
                      arguments. If the "required" tag is set on the
                      rest arguments slice, then its value determines
                      the minimum amount of rest arguments that needs to
                      be provided (e.g. `required:"2"`). You can also specify
                      a range (e.g. `required:"1-3"`)(optional)

description:        the description of the argument (optional)
```

**Example**

```go
type MyCommand struct {
        Args struct {
                Path string         `description:"path the file we want to copy"`
                Iterations uint64   `description:"number of times we will copy"`
                OtherFiles []string `description:"at least 2 other to files to copy" required:"2"`

        } `positional-args:"yes" required:"yes"` // required, here makes all arguments required by default
}
```

Or an alternative, where `Values` has minimum 1 arg required and 3 maximum. 
All following arguments will be parsed into the `OtherFiles` field.

```go
type MyCommand struct {
        Args struct {
                Path string         `description:"path the file we want to copy"`
                Values []uint64     `description:"a series of uint64 values" required:"1-3"`
                OtherFiles []string `description:"at least 2 other to files to copy"`

        } `positional-args:"yes"` 
}
```


## Options (and groups)

Go-flags options are structured by groups, and therefore a struct marked with some of the 
following fields will be considered a valid group of options.

**Tags**

```
group:                when specified on a struct field, makes the struct
                      field a separate group with the given name (optional)
namespace:            when specified on a group struct field, the namespace
                      gets prepended to every option's long name and
                      subgroup's namespace of this group, separated by
                      the parser's namespace delimiter (optional)
env-namespace:        when specified on a group struct field, the env-namespace
                      gets prepended to every option's env key and
                      subgroup's env-namespace of this group, separated by
                      the parser's env-namespace delimiter (optional)
```

**Example**

```go
type MyCommand struct {

        BaseOptions struct {
                
        } `group:"base options"`

        AdvancedOptions struct {

        } `group:"advanced options"`
}
```

Then, you can populate these groups with fields, the same way as for arguments, 
except that you have way more possibilities.


**Tags**

```
short:            the short name of the option (single character)
long:             the long name of the option
required:         if non empty, makes the option required to appear on the command
                  line. If a required option is not present, the parser will
                  return ErrRequired (optional)
description:      the description of the option (optional)
long-description: the long description of the option. Currently only
                  displayed in generated man pages (optional)
no-flag:          if non-empty, this field is ignored as an option (optional)

optional:       if non-empty, makes the argument of the option optional. When an
                argument is optional it can only be specified using
                --option=argument (optional)
optional-value: the value of an optional option when the option occurs
                without an argument. This tag can be specified multiple
                times in the case of maps or slices (optional)
default:        the default value of an option. This tag can be specified
                multiple times in the case of slices or maps (optional)
default-mask:   when specified, this value will be displayed in the help
                instead of the actual default value. This is useful
                mostly for hiding otherwise sensitive information from
                showing up in the help. If default-mask takes the special
                value "-", then no default value will be shown at all
                (optional)
env:            the default value of the option is overridden from the
                specified environment variable, if one has been defined.
                (optional)
env-delim:      the 'env' default value from environment is split into
                multiple values with the given delimiter string, use with
                slices and maps (optional)
value-name:     the name of the argument value (to be shown in the help)
                (optional)
choice:         limits the values for an option to a set of values.
                Repeat this tag once for each allowable value.
                e.g. `long:"animal" choice:"cat" choice:"dog"`
hidden:         if non-empty, the option is not visible in the help or man page.

base: a base (radix) used to convert strings to integer values, the
      default base is 10 (i.e. decimal) (optional)

ini-name:       the explicit ini option name (optional)
no-ini:         if non-empty this field is ignored as an ini option
                (optional)
```

**Example**

The following example illustrates many cases. We could as well separate every struct, etc...

```go
// StageOptions - All these options, regrouped by area, are used by any command that needs full
// configuration information for a stage Sliver implant.
type StageOptions struct {
	// CoreOptions - All options about OS/arch, files to save, debugs, etc.
	CoreOptions struct {
		Platform string `long:"platform" short:"O" description:"os/arch target platform (completed)" default:"windows/amd64" value-name:"target platform"`
		Format   string `long:"format" short:"f" description:"output formats (exe, shared (DLL), service (see 'psexec' for info), shellcode (Windows only)" default:"exe" value-name:"stage formats"`
		Profile  string `long:"profile-name" description:"implant profile name to use (use with generate-profile)"`
		Name     string `long:"name" short:"N" description:"implant name to use (overrides random name generation)"`
		Save     string `long:"save" short:"s" description:"directory/file where to save binary"`
		Debug    bool   `long:"debug" short:"d" description:"enable debug features (incompatible with obfuscation, and prevailing)"`
	} `group:"core options"`

	// TransportOptions - All options pertaining to transport/RPC matters
	TransportOptions struct {
		MTLS      []string `long:"mtls" short:"m" description:"mTLS C2 domain(s), comma-separated (ex: host:port)" env-delim:","`
		DNS       []string `long:"dns" short:"n" description:"DNS C2 domain(s), comma-separated (ex: mydomain.com)" env-delim:","`
		HTTP      []string `long:"http" short:"h" description:"HTTP(S) C2 domain(s)" env-delim:","`
		NamedPipe []string `long:"named-pipe" short:"p" description:"Named pipe transport strings, comma-separated" env-delim:","`
		TCPPivot  []string `long:"tcp-pivot" short:"i" description:"TCP pivot transport strings, comma-separated" env-delim:","`
		Reconnect int      `long:"reconnect" short:"j" description:"attempt to reconnect every n second(s)" default:"60"`
		MaxErrors int      `long:"max-errors" short:"k" description:"max number of transport errors" default:"10"`
	} `group:"transport options"`

	// SecurityOptions - All security-oriented options like restrictions.
	SecurityOptions struct {
		LimitDatetime  string `long:"limit-datetime" short:"w" description:"limit execution to before datetime"`
		LimitDomain    bool   `long:"limit-domain-joined" short:"D" description:"limit execution to domain joined machines"`
		LimitUsername  string `long:"limit-username" short:"U" description:"limit execution to specified username"`
		LimitHosname   string `long:"limit-hostname" short:"H" description:"limit execution to specified hostname"`
		LimitFileExits string `long:"limit-file-exists" short:"F" description:"limit execution to hosts with this file in the filesystem"`
	} `group:"security options"`

	// EvasionOptions - All proactive security options (obfuscation, evasion, etc)
	EvasionOptions struct {
		Canary      []string `long:"canary" short:"c" description:"DNS canary domain strings, comma-separated" env-delim:","`
		SkipSymbols bool     `long:"skip-obfuscation" short:"b" description:"skip binary/symbol obfuscation"`
		Evasion     bool     `long:"evasion" short:"e" description:"enable evasion features"`
	} `group:"evasion options"`
}
```

Then, we add these options into a command, as simple as that:

```go
type MyCommand struct {
        StageOptions 
}
```

