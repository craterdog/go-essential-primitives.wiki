[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A percentage is a primitive element that represents the normal meaning of a
percentage, a decimal times 100.
Each percentage has the following string format:
```
$percentage: REAL '%'
```
![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/PercentageClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of percentages.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create some new percentages using the module level constructor shortcuts.
	var percentage = pri.Percentage(25)
	fmt.Println(percentage)
	percentage = pri.PercentageFromSource("50%")
	fmt.Println(percentage)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/YueqnFjdJmN)
