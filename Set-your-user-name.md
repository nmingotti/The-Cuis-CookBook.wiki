**Problem**. The first time you try to save something in the image you will be asked who you are. This is quite annoying so it is better to script it out. 

**Solution**. Put this in a startup file. 
```smalltalk
Utilities setAuthorName: 'Nicola Mingotti' initials: 'NM'.
```