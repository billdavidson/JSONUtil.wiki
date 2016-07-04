Things currently coming and available in the repository but not yet released:

JSONParser now takes java.io.Reader as an input, which means it takes InputStreamReader, BufferedReader and FileReader which gives you more parsing options.  It's also more memory efficient now.

There's a new class called IndentPadding which when defined and added to your JSONConfig will cause the generated JSON to be formatted with one item per line and indented.  This can be useful for debugging but it can also make your JSON a lot bigger.  It's also possible to programmatically set a default IndentPadding in JSONConfigDefaults which will put it in all new JSONConfig objects that you create.

When writing strings or identifiers when escaping bad identifier code points is enabled, Javascript escapes which are illegal in JSON will be unescaped and possibly reescaped legally if needed.  These include hex and octal character escapes and \v and \'.  This will happen even if you don't enable unescapeWherePossible.

For those that are interested in the source, JSONUtil has had a major refactoring of the code point looping code.  A package private inner class named CodePointData has been created to encapsulate the redundant code used by several methods to step through a list of code points.  For writeString() and escapeBadIdentifierCodePoints() it also does almost all of the work of handling escape pass throughs and unescaping Javascript escapes which are illegal in JSON and doing single character escapes.  This has dramatically shortened a few methods and mildly shortened the rest that are using it.