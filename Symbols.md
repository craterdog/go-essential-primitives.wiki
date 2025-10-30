[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A symbol string is a sequence of characters that defines the name of a variable
rather than its value.
Each symbol has the following string format:
```
$symbol: '$' identifier*
$identifier: LETTER (LETTER | DIGIT | '-')*
```
![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/SymbolClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of symbol strings.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create a new symbol string using the module level constructor shortcut.
	var symbol = pri.SymbolFromSource(`$file-name`)
	fmt.Println(symbol.AsSource())
	fmt.Println()

	// Iterate through the characters that make up the symbol.
	var iterator = symbol.GetIterator()
	for iterator.HasNext() {
		var character = iterator.GetNext()
		fmt.Println(character)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/uaJ89g3DThH)
