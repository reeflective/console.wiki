
# Input Modes

Two input modes are available in this console: Vim or Emacs. Choosing one of them is as simple as changing the value:
- In the config JSON struct: `"InputMode": "vim"` or `"InputMode": "emacs"`
- Programmatically: `config.InputMode = gonsole.InputVim` or `gonsole.InputEmacs`

See the [Vim Keys & Shortcuts](https://github.com/maxlandon/gonsole/wiki/Vim-Keys-&-Shortcuts) 
user page for the list of supported Vim features. Also contains the few Emacs bindings.


# Feeding Prompts with Callbacks (before start)

Before changing things in the configuration, you must know that each menu prompt can be fed with its own callback functions.
For instance, to bind elements to our server menu, we do:
```go
serverPrompt := serverMenu.Prompt
```

Two types of callbacks can be populated for each prompt. Both are optional, i.e you don't 
have to populate them. The Go code is documented with how to populate, check your editor.
- `serverPrompt.Callbacks` - Your own domain-related items (like an address, a hostname, whatever)
- `serverPrompt.Colors`    - color/effects callbacks (the console gives a list as default)


# Modifying Prompt Strings

Then, you can set the prompt strings through the configuration, using any of the available callbacks. Any string that does not
include them will still be used as the prompt string, but no dynamic evaluation will take place. If you still have your console 
config at hand, you can set the prompt strings directly in it, for each menu you have created:
```go
// The prompt settings for our server menu
serverPrompt := config.Prompts[serverMenu.Name]

// We want a 2-line prompt, a classic Unix '$' sign, and both left-side and right-side prompts, 
serverPrompt.Multiline = true                   // A two-line prompt.
serverPrompt.MultilinePrompt = " $ "            // In Vim Editing, will be appended to the Vim Mode status
serverPrompt.Left = "my left prompt, in {cwd}"  // you might have add a current working directory callback with a "{cwd}" key.
serverPrompt.Right = "{fw}{timestamp}{reset}"   // An eventual timestamp callback, with white color and reset.
```


# Modifying prompts on the fly

All of these values can be modified on the fly by your users, like in the following picture. However, once there changes are done,
they can only export their newly changed configuration to a file or to STDOUT. 
Go to the [Default Commands](https://github.com/maxlandon/gonsole/wiki/Default-Commands) page to see how to enhance/enlarge these 
possibilities.

![modify-prompt-on-the-fly-gif](https://github.com/maxlandon/gonsole/blob/assets/modify-prompt-on-the-fly.gif)
