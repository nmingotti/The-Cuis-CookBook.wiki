*   The best way to understand how this work it to make a new Morphic object, let's call it an **ActiveBoxMorph**. It will be simple a rectangle, but when you click on it or press a keybord key and it has focus something happens.
*   So, first, go to the Browser, into your test package, make the new class **ActiveBoxMorph**, which is a subclass of **BoxedMorph**.
*   XXX put code 
*   Make and instance of ActiveBox, we are going to **develop interactively**, Notice here this is not the classic way you write a computer program!

```smalltalk
ab _ ActiveBoxMorph new. 
ab openInHand. 
```

*   Try co click on your new object ab ... nothing happens, we are going to change that.
*   The first thing to do is to tell ActiveBoxMorph that we want to manage the mouse click button. This you do by saying that you answer true to the message `handlesMouseDown:`

```smalltalk
ActiveBoxMorph >> handlesMouseDown: aMouseEvent
^ true
```

*   h
*   i
*   l
*   m