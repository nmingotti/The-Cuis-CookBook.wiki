**Problem**. Cuis may startup by default with a font size which for you it is too small or too large. You can change this by hand in ```World->Preferences->Font Sizes```. But, once you established that your favorite font size is e.g. 'Very Big Fonts' then you want that to be the default when your Cuis starts up. 

**Solution**. Put this in your script file.
```Smalltalk
Preferences veryBigFonts.
```

To see how to set other available sizes explore the Class Preferences. 

-------
NM on 7-Aug-2021. Cuis image Cuis5.0-4738.