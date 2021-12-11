\*.user.\*.changes files are saved to recover your code in case of a crash. By default Cuis creates a \*.user.\*.changes file every time you start the image, but you can disable that:
```smalltalk
Preferences disable: #autoNumberUserChanges
```