[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A tag string is a sequence of bytes encoded with the base 32 character set which
excludes the vowels 'E', 'I', 'O', and 'U' to avoid confusion with '1' and '0'
and avoid inadvertent offensive phrases being generated:
```
['0'..'9' 'A'..'D' 'F'..'H' 'J'..'N' 'P'..'T' 'V'..'Z']
```

Each tag string has the following string format:
```
$tag: '#' BASE32{13..}
```
There must be at least eight bytes (13 base 32 characters) in a tag to allow it
to generate a cryptographically secure 64 bit hash code.

![UML Diagram](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/TagClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of tag strings.

```go
package main

import (
	fmt "fmt"
	pri "github.com/craterdog/go-essential-primitives/v8"
)

func main() {
	// Create a new random tag string using the module level constructor shortcut.
	var tag = pri.TagWithSize(20) // 20 bytes -> 8 * 20 / 5 = 32 characters.
	fmt.Println("Tag:", tag)

	// Generate a hash code for the tag string.
	fmt.Println("Hash:", tag.GetHash())
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/-zPWwyej3Ou)
