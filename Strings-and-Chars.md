Strings are currently just using the underlying python strings.
If I get my wish then they will be re-implemented as lists of char with
special-case i/o, and for that reason I haven't added any string operations
beyond equality testing, as they'd likely all have to change.

To that end, chars are a separate type from strings, and I use the C convention
of single quotes (`'a'`) to delimit chars and double quotes (`"hello!"`) to delimit strings.

Up: [Home](Home)

Next: [Boolean Operations](Boolean-Operations)