[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A version string is a sequence of ordinal numbers [1..) that defines a
hierarchical version space.
Each version string has the following string format:
```
$version: 'v' ORDINAL ('.' ORDINAL)*
```
![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/VersionClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of version strings.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create some new version strings using the module level constructor shortcuts.
	var v1 = pri.VersionFromSource("v1")
	fmt.Println(v1)
	var v5 = pri.Version([]uint{5, 21, 3})
	fmt.Println(v5)

	// Call some class methods.
	var class = pri.VersionClass()
	fmt.Println("Next version:", class.GetNextVersion(v5, 2))
	fmt.Println("Is valid next version:", class.IsValidNextVersion(v5, v1))
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/EHxIcWxP-h9)
