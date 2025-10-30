[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A quote string is a sequence of characters that defines a quoted string.
Each quote string has the following string format:
```
$quote: '"' CHARACTER* '"'
```
It has the same format as the intrinsic Go string type but is more specialized
in its purpose.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/QuoteClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of quote strings.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create a new quote string using the module level constructor shortcut.
	var quote = pri.QuoteFromSource(`"Hello, 世界!"`)
	fmt.Println(quote.AsSource())
	fmt.Println()

	// Iterate through the characters that make up the quote.
	var iterator = quote.GetIterator()
	for iterator.HasNext() {
		var character = iterator.GetNext()
		fmt.Println(character)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/IMTkcLFqHnQ)
