
# Console & Menu configuration

The console can load, use, modify and export parts of its state through a `Config` type:
```go
// Config - The console configuration (prompts, hints, modes, etc)
type Config struct {
	InputMode           readline.InputMode       `json:"input_mode"`
	Prompts             map[string]*PromptConfig `json:"prompts"`
	Hints               bool                     `json:"hints"`
	MaxTabCompleterRows int                      `json:"max_tab_completer_rows"`
	Highlighting        map[string]string        `json:"highlighting"`
}
```
As explained below, this configuration stores state that might apply accross all menus,
or be specific to each.


# Global settings

### Simple settings
These settings apply to all menus:
- `InputMode` is the editing mode of the console (Vim or Emacs)
- `Hints` indicates whether or not the console should print command/option/argument hints.
- `MaxTabCompleterRows` gives the maximum number of completion rows to be printed.

### Syntax highlighting
- `Highlighting` is a map containing some tokens that the console knows (commands, options, arguments, variables, etc).
These tokens can be highlighted with a given color/escape, and its the value for each key. Note, in the following picture,
that we have added user-provided expansion variables (env vars) for a given context. These are tokens for which you can also
choose the color.

![syntax-highlighting-config](https://github.com/maxlandon/gonsole/blob/assets/syntax-highlighting-config.gif)


# Per-menu settings

Each menu has its own Prompt settings and values:
- `Prompts` is a map in which each menu is a key, and the value is a prompt configuration. For each created menu there is a 
default configuration created and bound: look below on how to programmatically declare a configuration and load it.

This is a prompt configuration. Note that this is neither the prompt itself, nor the entirety of the settings you can use.
Please see the [Prompts & Input Modes](https://github.com/maxlandon/gonsole/wiki/Prompts-&-Input-Modes) page for setting 
prompt callbacks and, optionally, colors/effects.

```go
// PromptConfig - Contains all the information needed for the PromptConfig of a given menu.
type PromptConfig struct {
	Left            string `json:"left"`
	Right           string `json:"right"`
	Newline         bool   `json:"newline"`
	Multiline       bool   `json:"multiline"`
	MultilinePrompt string `json:"multiline_prompt"`
}
```

- `Left` is the left-side part of the menu prompt.
- `Right` is the right-side part of it. 
- `Newline` indicates whether to leave a newline BEFORE redrawing the prompt (thus, AFTER command output)
- `Multiline` indicates whether we want a 2 line prompt. If true, the `Right` prompt string is useless.
- `MultilinePrompt` is the prompt string for the 2nd line (the one of the cursor).


# Declaring & Loading a configuration

Users who would like to programmatically setup a configuration (ex: stock configurations that your app would load by default)
shoud use the following function to create it, before any modification:
```go
config := gonsole.NewDefaultConfig()
```
Then you can modify any of its fields, but beware of a few things:
- You should not have to **add** keys to the `Highlighting` field. 
- You might add as many `PromptConfig` as you like, as long as the ones for existing menus are not deleted

You can then load the configuration in the console application with the call below. An example of why you'd 
want to use this function, is if you have a server able to pass configurations to its connected clients.
```go
console.LoadConfig(config)
```


# Command for management & on-the-fly changes

The library includes a default "config" command, that allows the user to manipulate its configuration on the fly.
Some settings apply to all menus, and some others (prompt settings), are specific to each. Below a demonstration
of the settings applying on the fly. Note that:
- Each menu has a default set of color/effect callbacks you can use.
- You can use non-redundant spaces in your prompt strings, all redundances will be deleted at parsing time.

![config-commands-pic](https://github.com/maxlandon/gonsole/blob/assets/modify-prompt-on-the-fly.gif)

Go to the next page, ["Default Commands"](https://github.com/maxlandon/gonsole/wiki/Prompts-&-Input-Modes), to see
how to declare this command on the console.


# Exporting the configuration

The current configuration, spanning all available menus, can be exported either to a file, or printed to STDOUT.

![config-export-pic](https://github.com/maxlandon/gonsole/blob/assets/config-export.gif)

Or programmatically accessible:
```go
config := console.Config()
```
