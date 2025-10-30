[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
A sequence is a primitive component type that consists of a sequence of intrinsic
data values that may be iterated over and extracted.  Like all primitive
component types, a sequence is immutable.

⚠️  Note, the Go intrinsic string data type is really a sequence of characters,
which is a specific type of sequence with an overly general name.  Our use of the
term sequence refers to a general classification of string types containing the
following different types of sequences:
 * `Binary` - A binary string is a sequence of base 64 encoded bytes representing
 arbitrary data.
 * `Bytecode` - A bytecode string is a sequence of base 16 encoded 16 bit positive
 integers representing assembled machine instructions.
 * `Name` - A name string is a sequence of identifiers used to define a name
 in a global namespace.
 * `Narrative` - A narrative string is a sequence of Go strings that form a
 multiline text string.
 * `Pattern` - A pattern string is a sequence of runes that captures a
 [regular expression](https://en.wikipedia.org/wiki/Regular_expression) textual
 pattern or a composite component template pattern that can be used to match
 other components.
 * `Quote` - A quote string is a sequence of runes that form a singleline text
 string.
 * `Symbol` - A symbol string is a sequence of runes that represents the name of
 a variable rather than its value.
 * `Tag` - A tag string is a sequence of bytes encoded using base 32 that
 defines a unique identifier that can guarantee that there will be no collisions
 between it and other tags, and makes the tags impossible to guess.
 * `Version` - A version string is a sequence of ordinal numbers `[1..)` that
 represents a hierarchical versioning scheme (e.g. `v1.2.3`) in a way that makes
 it easy to access specific version levels.

To view the details of a particular sequence type click on the links listed
in the side bar in the upper right corner [↗️](Home) of this page.

### Class Model
The following UML diagram shows the `ClassLike` interfaces (shown in blue)
that are defined for each sequence class.  The `ClassLike` interfaces define
the _constructors_ that are used to create new instances of each class.

![UML Class Model](https://raw.githubusercontent.com/wiki/craterdog/go-essential-primitives/docs/images/SequencesClassModel.jpg)

The `sequence` package itself defines global functions (shown in orange) for
accessing each class interface.  The global functions are the only concrete
functions defined in the package—everything else is either an abstract type or
an interface.  This is in accordance with the Crater Dog Coding Conventions
defined
[here](https://github.com/craterdog/go-development-tools/wiki/Coding-Conventions).
