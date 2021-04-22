
## Asynchronous, command-execution Synchronized Logs

As well, the library allows you to asynchronously push messages to your shell, and optionally
to refresh the prompt strings until the next execution loop. Below are the examples.

**Note:** 
- This is entirely synchronized with the console command execution process, which is, if
an event is pushed while the console is executing a command, it will print the message normally
but it will *NOT* reprint the prompt string. On the contrary, if not currently executing a command,
the prompt will be reprinted.

```go
func (c *Console) RefreshPromptLog(log string) {
	if c.isExecuting {
		fmt.Print(log)
	} else {
		c.shell.RefreshPromptLog(log)
	}
}
```

## Example 1 - Refresh the prompt in place 

```go
console.RefreshPromptInPlace("an optional log message", "a new prompt that will only survive until the next readline loop")
```

![refresh-in-place](https://github.com/maxlandon/gonsole/blob/assets/refresh-in-place.gif)


## Example 2 - Refesh the prompt below a new message

As a general rule, for each line you want to print, add increment `offset` by 1. 
Setting clearLine to false keeps our current line.
```go
console.RefreshPromptCustom("a log message", "an optional prompt lasting until next execution", 0)
```

Note: if you use this function, it means that you have previse needs over the prompt 
refresh behavior: you will inevitably need to toy around with this to get to your ends.
The Gif below is what is produced with the call just above.

![simple-refresh](https://github.com/maxlandon/readline/blob/assets/simple-refresh.gif)


## Example 3 - Push the prompt below message

This call "pushes" the prompt just below a a few lines printed. This can be used when a log line 
arrived, that you want it printed but at the same time not bothering you while working. An example:

```go
asyncLog <-logChan

// Refresh the prompt just below.
console.RefreshPromptLog(asyncLog.String())
```

![refresh-prompt-log](https://github.com/maxlandon/readline/blob/assets/refresh-prompt-log.gif)

