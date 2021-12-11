This is one of the first things to do on user input data. Remove white characters at the beginning and the end of the string. This is how to do it.
```smalltalk
'   Hello World   ' withBlanksTrimmed . "=> 'hello world' "
```