*   TODO. I'am going to make a video associated to this page tutorial, i think it will be much more wowing than reading what follows.
*   So, first of all, **resources** you could use to enrich this text
    *   Read the Cuis **Terse Guide**, at the sections "Layout Morph" and "Layout Spec"
    *   Also, this is a transition moment in Cuis interface, we just came into Cuis 6.0 and there is a lot of class renaming going on. So, instead of pointing you to a link which may be old in a few weeks I recommend you to Google "**Ken Dickey** Cuis" or go to see this guy GitHub repositories. I could get started reading his documents. Or, if you feel strong enough, just see the Cuis implementation of itself in the Browser. Again, there is also some of **Juan** documents around, but they tend to be terse.
*   Let's start !
*   Ensure you updated Cuis to Cuis6.0, better safe than sorry.
*   make a layout Morph, which is just a container for other morphs

```smalltalk
lay1 _ LayoutMorph new.
lay1 openInHand .
```

*   Change the layout color

```smalltalk
lay1 beRow :: borderWidth: 1 :: borderColor: (Color black) .
lay1 color: (Color gray) .
```

*   Let's add in image morph, which by default contains the Cuis logo.

```smalltalk
im1 _ ImageMorph new.
lay1 addMorph: im1.
```

*   Add a Label, which is just a text container, this text is not changeable by the user.

```smalltalk
lab1 _ LabelMorph new.
lab1 contents: 'Example'.
lay1 addMorph: lab1.
lab1 borderWidth: 1 :: borderColor: (Color black).
lab1 layoutSpec
```

*   Let's add a second label

```smalltalk
lab2 _ LabelMorph new.
lab2 contents: 'Example 2'.
lay1 addMorph: lab2.
lab2 borderWidth: 1 :: borderColor: (Color red).
```

*   Let's add  a **BoxedMorph**, which is just a morph with rectangular shape. This is what you may call a widget in other UI toolking where basically everything has a rectangular border. Well, Cuis is more advanced than that and has gone beyond the year 1990.

```smalltalk
rec1 _ BoxedMorph new.
lay1 addMorph: rec1.
rec1 color: (Color cyan).
rec1 borderWidth: 3 :: borderColor: (Color orange).
```

*   **Exercise**. Open the Browser and go to check who is the superclass of  LabelMorph
*   We choose a bad name for the last variable .... let's **delete the morph**

```smalltalk
rec1 delete.
```

*   ... and re do it

```smalltalk
box1 _ BoxedMorph new.
lay1 addMorph: box1.
box1 color: (Color cyan).
box1 borderWidth: 3 :: borderColor: (Color orange).
```

*   enlarge the layout with the mouse ...  nothing happens to the submorphs, they stay still
*   swap the **row or column placement** of the submorphs

```smalltalk
lay1 beColumn .
lay1 beRow.
```

*   Set **separation space between the morphs**, note that it makes space also from the layout border

```smalltalk
lay1 separation: 30.
```


*   ". attracting side  "

```smalltalk
lay1 axisEdgeWeight: 1.0 .      " left side "
lay1 axisEdgeWeight: 0.0 .      " right side, the default "
lay1 axisEdgeWeight: 0.5 .      " in the middle "
```


*   "EXRCISE: layout and vertical direction (beColumn) and re-run the last 3 lines  
. some space has been added by previous operation and you should  
rerun all lines from the beginning the get the 'real' result.  
"


*   ". let's expand individual widgets "

```smalltalk
lab2 layoutSpec explore .   ". to have an idea of what we can change "
```

*   foo

```smalltalk
lab2 layoutSpec proportionalWidth: 1.0.  " take all posibble extra x-space "
" -> change lay1 size manually to see it "
```


*   foo 

```smalltalk
lab2 layoutSpec proportionalWidth: 0.5.  " take half of the available extra x-space "
" -> again, toggle size manually to see the difference "
```


*   foo  ". now lab1 and lab1 share the extra space equally "  

lab1 layoutSpec proportionalWidth: 0.5.


*   fooo " . these are valid for boxed morphs  "

```smalltalk
lab2 morphWidth . " 487.0 "
lab2 morphHeight . " 36 "
```


*   ". displace the widget from its naturali alignment axis "

```smalltalk
lab2 layoutSpec offAxisEdgeWeight: 0.
lab2 layoutSpec offAxisEdgeWeight: 1.
lab2 layoutSpec offAxisEdgeWeight: 0.5.
```


*   ". change the vertical size of the contained Morphs "

```smalltalk
lab2 layoutSpec proportionalHeight: 0.8.
lab1 layoutSpec proportionalHeight: 0.6.
```


*   " . to the image nothing happens ? Well, the image is defined in pixel size so if we increase the size "

```smalltalk
im1 layoutSpec proportionalHeight: 0.9.
im1 borderWidth: 1 :: borderColor: (Color purple).
```


*   " . what will happen to the box? ... we expect it to resize fully in a bix cyan area since this is just the common sense operation. "

```smalltalk
box1 layoutSpec proportionalHeight: 0.2 .
```