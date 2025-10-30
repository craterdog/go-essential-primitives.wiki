[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A moment is a primitive element that represents a moment in time consistent
with the [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) standard.
character).  Each moment has the following string format:
```
$moment: '<' SIGN? YEAR ('-' MONTH ('-' DAY ('T' HOUR (':' MINUTE (':' SECOND FRACTION?)?)?)?)?)? '>'
```
Each moment consists of one or more of the following parts:
 * _year_ - the year of the moment in time
 * _month_ - the month of the moment in time
 * _day_ - the day of the moment in time
 * _hour_ - the hour of the moment in time
 * _minute_ - the minute of the moment in time
 * _second_ - the second of the moment in time

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/MomentClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of moments.	

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create some new moments in time using the module level constructor shortcuts.
	var first = pri.MomentFromSource("<2001-02-03T04:05:06.789>")
	fmt.Println(first)
	var second = pri.Moment(-451724140250000) // The moment in milliseconds.
	fmt.Println(second)

	// Find the duration between the two moments using a class method.
	var class = pri.MomentClass()
	fmt.Println(class.Duration(first, second))
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/kH-sfKTOM1T)
