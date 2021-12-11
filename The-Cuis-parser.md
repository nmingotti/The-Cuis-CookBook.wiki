**Example**. 
```smalltalk
p _ Parser new.
". explore the output of this message send (Cltr+Shift+i, in Linux) "
p parse:  (ReadStream on: '1 + 2 * 3')  
	class:  UndefinedObject 
	category:  nil
	noPattern: true
	doIt:  false
	context: nil  
	notifying: nil 
	ifFail: [^ nil].
```