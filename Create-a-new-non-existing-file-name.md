**Problem** It often happens it is necessary to make a new filename. For example a new log file name, or 
a new temporary file to contain the output of a Unix program. How to do it?

**Solution**. The method to use use `DirectoryEntry >> nexNameFor: extension:`. In the example below
I create a new filename to be into the directory */tmp*. Observe well the output is a `String`,
not a *FileEntry*, the file is not created, just a name for it. 
```smalltalk
('/tmp' asDirectoryEntry ) nextNameFor: 'stdout' extension: 'txt'.        "=>  'stdout.001.txt' "
```

**Solution 2**. Use `#assureExistence` on the `FileEntry` or `DirectoryEntry`.

```smalltalk
'/tmp/stdout.001.txt' asFileEntry assureExistence.`"=>  /tmp/stdout.001.txt"
```
--------
Dr. Nicola Mingotti first wrote this page on 20-Sep-2021. Tested in Cuis5.0-4834.image. 