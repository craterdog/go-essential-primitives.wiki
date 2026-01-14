[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A identifier string is a sequence of UTF8 characters that references the value
of a symbol with the same name.
```
$identifier: LETTER ('-'? (LETTER | DIGIT))*
```
![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/IdentifierClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of identifier strings.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create a new identifier string using the module level constructor shortcut.
	var identifier = pri.IdentifierFromSource(`file-name`)
	fmt.Println(identifier.AsSource())
	fmt.Println()

	// Iterate through the characters that make up the identifier.
	var iterator = identifier.GetIterator()
	for iterator.HasNext() {
		var character = iterator.GetNext()
		fmt.Println(character)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/uaJ89g3DThH)
