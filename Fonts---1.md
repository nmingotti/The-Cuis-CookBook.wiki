*   One thing you must be well aware before you start is that there is a way to **increase/decrease globally the font size** of your Cuis environment. You can do it graphically with    `RightClick-the-World->Preferences->SetSizeOfGUIElements` . Or, from code with

```smalltalk
Preferences standardFonts . 
Preferences bigFonts . 
```

*   In the same menu `RigthClick-the-World->Preferences` you may have seen `Set System Font`. Please **do not toggle that** right now, if you did, restart your Cuis, or what you will read below will not be valid. Indeed, if you change the system font you will load automatically **VectorGraphics** which is very powerful but we want to discuss its capabilities in a next section.
*   When you make a Morph that contains some text, e.g. a **LabelMorph**, the text comes with a **default font**

```smalltalk
l1 _ LabelMorph new.
l1 openInHand .
l1 font.                 "=> a StrikeFont(DejaVu Bitmap 22 34) "
```

*   Change the font interactively on a GUI with:

```smalltalk
l1 changeFont .
```

*   Get a list of font families available to you.

```smalltalk
FontFamily availableFamilies .        "=> a Dictionary('DejaVu Bitmap'->a StrikeFontFamily ) "
```

*   As you see, by default you have not much choice, there is only one family. Things improve radically if you can use VectorGraphics
*   Get a list of available font sizes you can use in a given family

```smalltalk
(FontFamily familyNamed: 'DejaVu Bitmap') pointSizes.      "=>  #(5 6 7 8 9 10 11 12 14 17 22) "
```

*   Get a specific font by name and size

```smalltalk
f1 _ FontFamily familyName: 'DejaVu Bitmap' pointSize: 22.
```

*   Give a specific font to your LabelMorph

```smalltalk
l1 font: (FontFamily familyName: 'DejaVu Bitmap' pointSize: 17).
```

*   b
*   c
*   z

### With VectorGraphics

*   If you install **VectorGraphics** the number of fonts you have available grows a lot
*   a
*   b
*   c