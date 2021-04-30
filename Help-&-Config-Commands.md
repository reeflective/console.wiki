
## Help 

If your console has the default `help` command available, you have 2 ways of printing command help:
Both method work with any level of command nesting, and completions.

* `help <command> <subcommand> <subcommand>` 
* `command subcommand subsubcommand -h / --help`.
* `help` alone will give you the list of all available commands in the current menu.

In addition, the `LongDescription` field of the command you registered  will be printed below the list of flags and commands.


## Config

As well, if you have the default `config` command, here is an overview of its usage and effects on the current console application:

![config-demo-gif](https://github.com/maxlandon/gonsole/blob/assets/)
