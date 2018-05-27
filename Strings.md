Strings are currently just using the underlying python strings.
If I get my wish then they will be re-implemented as lists of char with
special-case i/o, and for that reason I haven't added any string operations
beyond equality testing, as they'd likely all have to change.