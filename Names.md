[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A name string is a sequence of identifiers that defines a hierarchical namespace.
Each name string has the following string format:
```
$name: ('/' segment)+

$segment: LETTER (('-' | '.')? (LETTER | DIGIT))*
```
![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/NameClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of name strings.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create some new name strings using the module level constructor shortcuts.
	var name = pri.NameFromSource("/bali-nebula")
	fmt.Println(name)
	name = pri.Name(
		[]pri.Folder{
			"bali-nebula",
			"types",
			"elements",
			"Angle",
		},
	)
	fmt.Println(name)
	fmt.Println()

	// Iterate through the identifiers for the name string.
	var iterator = name.GetIterator()
	for iterator.HasNext() {
		var identifier = iterator.GetNext()
		fmt.Println(identifier)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/vEBCgLQ1zfw)
