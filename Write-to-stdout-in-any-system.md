**Problem**. We are developing a shell script but we are not in a Unix like system, suppose we are in Windows. How do we write to the console? 

**Solution**. Get the equivalent of `stdout` and write into it as
```smalltalk
stdout _ StdIOWriteStream stdout.  
stdout nextPutAll: 'Hello World' ; newLine. 
```