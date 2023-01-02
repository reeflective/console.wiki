
We first go over how and why to access the underlying readline shell of the console.
This is mostly because those settings will apply to all menus without distinction.

This documentation only shows things that are peculiar to the console library, or what
is relevant in this context. An exhaustive documentation for readline can be found [here](https://github.com/reeflective/readline/wiki).

We will go back to accessing and binding stuff to the readline library later, for things like history sources.

## Loading and setting configuration 

The following is the function used in the example binary to gather all pre-start configuration 
calls to the readline shell. Here we have added some calls to show what can be done here and there.
```go
package main

import (
	"github.com/reeflective/console"
	"github.com/reeflective/readline"
)

func configureReadline(app *console.Console) {
    // Assuming that the user has a system-wide readline.yml configuration
    // (containing keybinds, completion behavior, etc), load it. If the file
    // does not exist, the readline shell will use default but sane settings.
    app.Shell().Config().LoadSystem()
        
    // We could also load a specific configuration
    app.Shell().Config().Load("/path/to/application/config.yml")
        
    // This is very useful when we want completions not to overflow our
    // terminal: the completion system adapts to the available space so
    // that its results, whatever they are, will not get in our way.
    app.Shell().EnableGetCursorPos = true

    // We can also modify the configuration
    config := app.Shell().Config()

    // Editing modes
    config.InputMode = readline.Vim                       // Because why not.
    config.Vim.InsertCursor = readline.CursorBlinkingBeam // Change cursors

    // User interface
    config.PromptTransient = true    // Regardless of the prompt's content.
    config.AutoComplete = true       // Asynchronous, as-you-type autocompletion.
    config.HistoryAutosuggest = true // Fish-style history autosuggestions.
}
```
