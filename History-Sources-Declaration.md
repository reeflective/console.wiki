
# Implementation

You can also implement and bind command history sources for a given menu.
Below is the `History` interface, as well as an implementation:

```go
type History interface {
	// Append takes the line and returns an updated number of lines or an error
	Write(string) (int, error)

	// GetLine takes the historic line number and returns the line or an error
	GetLine(int) (string, error)

	// Len returns the number of history lines
	Len() int

	// Dump returns everything in readline. The return is an interface{} because
	// not all LineHistory implementations will want to structure the history in
	// the same way. And since Dump() is not actually used by the readline API
	// internally, this methods return can be structured in whichever way is most
	// convenient for your own applications (or even just create an empty
	//function which returns `nil` if you don't require Dump() either)
	Dump() interface{}
}
```

The following code shows how to write a history satisfying the `History` interface, that I wrote for
sending history to a gRPC server, which would store and filter commands for a given user.

```go
// ClientHistory - Writes and queries only the Client's history
type ClientHistory struct {
	LinesSinceStart int // Keeps count of line since session
	items           []string
}

// Write - Sends the last command to the server for saving
func (h *ClientHistory) Write(s string) (int, error) {

	res, err := transport.RPC.AddToHistory(context.Background(),
		&clientpb.AddCmdHistoryRequest{Line: s})
	if err != nil {
		return 0, err
	}

	// The server sent us back the whole user history,
	// so we give it to the user history (the latter never
	// actually uses its Write() method.
	UserHist.cache = res.Lines

	h.items = append(h.items, s)
	return len(h.items), nil
}

// GetLine returns a line from history
func (h *ClientHistory) GetLine(i int) (string, error) {
	if len(h.items) == 0 {
		return "", nil
	}
	return h.items[i], nil
}

// Len returns the number of lines in history
func (h *ClientHistory) Len() int {
	return len(h.items)
}

// Dump returns the entire history
func (h *ClientHistory) Dump() interface{} {
	return h.items
}
```

# Binding

Once implemented, you can bind this history source to any of you menus. For each, two sources can be bound:
```go
// The client history is the main history source when in the server menu
serverMenu.SetHistoryCtrlR("main history source", &ClientHistory)

// And it becomes the alternative history source in the remote menu
remoteMenu.SetHistoryAltR("alternative history source", &ClientHistory)
```

![history-source-across-menus-gif](https://github.com/maxlandon/gonsole/blob/assets/history-source-across-menus.gif)
