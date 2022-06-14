**Problem**. We want Cuis to run a certain Smalltalk command when it boots, not big stuff. That can go into a string.

**Solution**. By example. Here I tell Cuis to startup with my favourite font. 
```bash
$> ./sqcogspur64linuxht/squeak ./Cuis-Smalltalk-Dev/Cuis5.0-4738.image 
                               -d "Preferences veryBigFonts." 
```

**Note**. We will see in another recipe how we can lever this string feature to boot
Cuis with a very big chunk of configuration code without defining and extra script file. 

-----
NM 15-Aug-2021. Tested in Cuis5.0-4738.image.
