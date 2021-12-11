### Problem

Search a sub string of some String.

### Solution

Use the `String>>findString:` methods variations:

- `findString: subString` : Answers the index of `subString` within the receiver, starting at start. If the receiver does not contain `subString`, answers 0.
- `findString: subString startingAt: anIndex`: Same as `findString`, but starting at index.
- `findString: subString startingAt: anIndex caseSensitive: aBoolean` : case sensitive version.

For example:

```Smalltalk
'foobarbaz' findString: 'foo'. "=> 1" 
'foobarbaz' findString: 'bar'. "=> 4" 
'foobarbaz' findString: 'baz'. "=> 7"
```

And returns 0 if substring is not found:

```Smalltalk
'foobarbaz' findString: 'hello'  "=> 0" 
```