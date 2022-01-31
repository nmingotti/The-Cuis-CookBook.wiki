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

*   Get a list of available font for a given family

```smalltalk
FontFamily familyNamed: 'DejaVu Bitmap'.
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