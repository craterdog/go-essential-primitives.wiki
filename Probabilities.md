[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A probability is a primitive element that represents a mathematical probability
in the range [0..1].
Each probability has the following string format:
```
$probability: 'p' ('0' FRACTION? | "1")
```
The probability values support the standard logical operations plus a missing
one<sup>*</sup>:
 * `NOT p` - has the value of `1 - p`
 * `p AND q` - has the value of `pq`
 * `p SAN q` - has the value of `p(1 - q)` (<sup>*</sup>sans)
 * `p IOR q` - has the value of `p + q - pq` (inclusive)
 * `p XOR q` - has the value of `p + q - 2pq` (exclusive)

These operations assume that `p` and `q` are the probabilities of independent
events.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/ProbabilityClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of probabilities.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create some new probabilities using the module level constructor shortcuts.
	var p = pri.Probability(0.6)
	fmt.Println(p)
	var q = pri.ProbabilityFromSource("p0.35")
	fmt.Println(q)

	// Call the logical class methods.
	var class = pri.ProbabilityClass()
	fmt.Println(class.Not(p))
	fmt.Println(class.And(p, q))
	fmt.Println(class.San(p, q))
	fmt.Println(class.Ior(p, q))
	fmt.Println(class.Xor(p, q))
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/p6rwoAa9OM_-)
