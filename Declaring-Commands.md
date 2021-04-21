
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
		func() interface{} { return &SaveConfig{} })                                // Generator function, yielding instances of this command. RETURN A POINTER TO THE STRUCT !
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
cmd.Data = func() interface{} { return &SaveConfig{} })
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
                                        func() interface{} { return &MySubCommand })  // Again: RETURN THE POINTER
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
```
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


## Options (and groups)
