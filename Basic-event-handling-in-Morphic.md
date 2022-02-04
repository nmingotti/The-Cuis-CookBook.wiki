**ATTENTION**. This example was prepared in Cuis6.0, there were important changes in Morphic from Cuis5.0 to Cuis6.0. E.g. many class names were changed.

### Part 1 - Manage a mouse click event 

*   **Objective**. We want something to happen when we click a Morph.
*   The best way to understand how this works it to make a new Morphic object, let's call it an **ActiveBoxMorph**. It will be simple a rectangle, but when you click on it or press a keybord key and it has focus something happens.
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

*   (CHECK IF NOW OR LATER) Try to click and drang around **ab1**, you will notice you can't! Why that? Well, you told Cuis that for objects of class .... (CHECK)
*   Now we are going to tell Cuis that when a click happens on an object of class ActiveBoxMorph we want to print in the **Transcript**  'Hey, an ActiveBoxMorph was clicked !' . We do that by defining the method mouseButton1Down:localPosition:

```smalltalk
ActiveBoxMorph >> mouseButton1Down: aMouseEvent localPosition: localEventPosition
   Transcript log: 'Hey, an ActiveBoxMorph was clicked !'.
```

*   Open a Transcript window, and try to click ab1, you will see the message in the transcript.
*   **Exercise**. When the Morph is clicked we want it change color to say purple.
*   **Exercise**. When the Morph is clicked we want it to self destroy.
*   **Exercise**. Give this Morph a nice name, from the Workspace, after you create it. Then we want that when the ActiveBoxMorph is click it prints its name in the Transcript. So we know not only that an ActiveBoxMorph as been clicked, but also which one. 
*   z
*   m

### Part 2 -  Manage a keyboard event 

*   a
*   b
*   c
*   d
*   e
*   f
*   g