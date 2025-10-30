[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A binary string is a sequence of bytes encoded with the base 64 character set:
```
['A'..'Z' 'a'..'z' '0'..'9' '+' '/']
```

Each binary string has the following string format:
```
binary$: "'>" (BASE64 | SPACE | EOL)* "<'"
```
![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/BinaryClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of binary strings.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create some new binary strings using the module level constructor shortcuts.
	var binary = pri.BinaryFromSource(
		`'>
    ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz
    0123456789+/ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmn
    opqrstuvwxyz0123456789+/
<'
`,
	)
	fmt.Println(binary)
	binary = pri.Binary([]byte{0, 1, 2, 3, 4, 5})
	fmt.Println(binary)
	fmt.Println()

	// Iterate through the bytes for the binary string.
	var iterator = binary.GetIterator()
	for iterator.HasNext() {
		var next = iterator.GetNext()
		fmt.Println(next)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/neStRK8HvlQ)
