**Problem**. We are developing a shell command but we are not in a Unix like system. How do we write to the console? 

**Solution**. Get the equivalent of `stdout` and write into it as
```
stdout _ StdIOWriteStream stdout.  
stdout nextPutAll: 'Hello World' ; newLine. 
```