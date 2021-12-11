* This page collects a few snippets I find useful to pick up this topic

* You make an error object like this:
```smalltalk
Error new messageText: 'fooerr' 
```
* For the Error to generate an 'error signal' you do
```smalltalk
Error new messageText: 'fooerr' ; signal
```
* You can define your own errors subclassing `Error` and maybe 
adding a default `messageText` and `tag`. 

* Example of catching a risen Error signal
```smalltalk
[ Error new messageText: 'fooerr' ; signal  ] on: Error do: [ 
	Transcript log: 'foobar'. 
	].
```

