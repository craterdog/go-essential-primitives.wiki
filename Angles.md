[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
An angle is a primitive element that represents a mathematical angle measured
in radians.  Each angle has the following string format:
```
$angle: '~' ('0' | AMPLITUDE)
```
The angle is normalized to the range `[0..τ)` where `τ = 2π`.
[Why tau?](https://tauday.com/tau-manifesto)
Notice that tau is outside the specified range and will be normalized to zero.
The angle values support the standard trigonometric operations.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/AngleClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of angles.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Retrieve the class reference.
	var class = pri.AngleClass()

	// Retrieve a class constant.
	var pi = class.Pi()
	fmt.Println(pi)

	// Create some new angles.
	var angle = pri.Angle(1.23)
	fmt.Println(angle)
	var tau = pri.AngleFromSource("~τ") // Will be normalized to zero.
	fmt.Println(tau)

	// Call some trigonometric operations.
	fmt.Println(class.Cosine(pi))
	fmt.Println(class.Sine(tau))
	fmt.Println(class.Tangent(angle))
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/r6M8Nn3Ydvc)
