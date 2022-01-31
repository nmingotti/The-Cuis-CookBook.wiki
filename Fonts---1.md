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

*   Get a list of font family available to you. 

```smalltalk
FontFamily availableFamilies .        "=> a Dictionary('DejaVu Bitmap'->a StrikeFontFamily ) "
```

*   As you see, by default you have not much choice. Things improve radically if you can use VectorGraphics  
*   Get a list of available font size you can use in a given family

```smalltalk
(FontFamily familyNamed: 'DejaVu Bitmap') pointSizes.      "=>  #(5 6 7 8 9 10 11 12 14 17 22) "
```

*   Get a specific font by name and size

```smalltalk
f1 _ FontFamily familyName: 'DejaVu Bitmap' pointSize: 22.
```

*   a
*   b
*   c
*   d
*   e
*   f

### With VectorGraphics

*   If you install **VectorGraphics** the number of fonts you have available grows a lot