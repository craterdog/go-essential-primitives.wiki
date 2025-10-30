[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A glyph is a primitive element that represents one 32 bit `rune` (Unicode
character).  Each glyph has the following string format:
```
$glyph: "'" (ESCAPE | ~[CONTROL]) "'"
```
![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/GlyphClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of glyphs.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create some new glyphs using the module level constructor shortcuts.
	var glyph = pri.Glyph('😊')
	fmt.Println(glyph)
	glyph = pri.GlyphFromInteger(30028)
	fmt.Println(glyph)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/siSffPZcqBo)
