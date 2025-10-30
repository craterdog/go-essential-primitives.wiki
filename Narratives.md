[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A narrative string is a sequence of text lines.
Each narrative string has the following string format:
```
$narrative: '"' '>' (ANY | EOL)* '<' '"'
```
![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/NarrativeClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of narrative strings.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create a new narrative string using the module level constructor shortcut.
	var haiku = pri.NarrativeFromSource(
		`">
    Cascading Water
    Shimmering in the Moonlight
    Sweet Serenity
        -Derk Norton
<"
`,
	)
	fmt.Println(haiku)
	fmt.Println()

	// Iterate through the lines of the narrative string.
	var iterator = haiku.GetIterator()
	for iterator.HasNext() {
		var line = iterator.GetNext()
		fmt.Println(line)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/K-ZlTsHBvHZ)
