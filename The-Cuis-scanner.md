**Example**
```smalltalk
s _ Scanner new. 
s scanTokens: '1 + 2'.                      "=> #(1 #+ 2) "
s scanTokens: '1 asString'.                 "=> #(1 #asString) "
s scanTokens: '1 asString toFooBar'.        "=> #(1 #asString #toFooBar) "
```