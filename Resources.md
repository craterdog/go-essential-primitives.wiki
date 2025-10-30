[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A resource is a primitive element that represents a
[uniform resource identifier](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) (aka URI).
Each resource has the following string format:
```
$resource: '<' SCHEME ':' ("//" AUTHORITY)? PATH ('?' QUERY)? ('#' FRAGMENT)? '>'
```
![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/ResourceClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of resources.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create some new resources using the module level constructor shortcuts.
	var email = pri.Resource("mailto:craterdog@google.com")
	fmt.Println("Resource:", email)
	var craterdog = pri.Resource("https://craterdog.com/About.html?sourceId=123#History")
	fmt.Println("Resource:", craterdog)

	// Retrieve the parts.
	fmt.Println("Scheme:", craterdog.GetScheme())
	fmt.Println("Authority:", craterdog.GetAuthority())
	fmt.Println("Path:", craterdog.GetPath())
	fmt.Println("Query:", craterdog.GetQuery())
	fmt.Println("Fragment:", craterdog.GetFragment())
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/dWAXvW9t15j)
