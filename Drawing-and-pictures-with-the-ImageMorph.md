
## Open an existing image

* A morph that let you see bitmap images in Cuis is the **ImageMorph**. When you open it it shows by default
our mascotte, the *cuis*. 
```smalltalk
im _ ImageMorph new.
im openInHand . 
```

<img src="https://euriscom.it/data/cuis-cookbook/cuis-draw-cuis.png" width=20%>

* The object where you actually do the drawing a **Form**. An ImageMorph contains a Form. 

* **Exercise**. Use the Browser, locate where the Cuis image is stored, is it in a file?

* You can load other images into an ImageMorph, here the classic *Lena* image. I have 
*Lena* image as a `.png` file. Cuis needs an external package to be able to read this 
and other graphical file formats **Graphics-Files-Additional**, be sure to load it. 
*Post Scriptum*. My image is in `/root`, I know, this is bad, I am testing *Cuis* in the 
*BeagleBone Black*, it does not really matter it I am using `root` here ;)
```smalltalk
Feature require: 'Graphics-Files-Additional'. 
ImageMorph new image: (Form fromFileNamed: '/root/lena.png'); openInHand .
```

<img src="https://euriscom.it/data/cuis-cookbook/cuis-draw-lena.png" width=20%>

## Build your own bitmap image 

* Build an empty ImageMorph 
```smalltalk	
". prepare an all White form "
f0 _ Form extent: 200@200 depth: 16. 
1 to: 200 do: [ :x |
	1 to: 200 do: [ :y | f0 colorAt: x@y put: Color white ] ].
". Make an image with that Form "
i0 _ ImageMorph new image: f0. 
". Open the ImageMorph and your hand and put it where you like "
i0 openInHand . 
```

<img src="https://euriscom.it/data/cuis-cookbook/cuis-draw-1.png" width=20%>


* let's draw a black rectangle, pixel by pixel. We draw in the **Form** and then we ask an update on the **ImageMorph**.
```smalltalk
". draw a black rectangle "
1 to: 200 do: [ :x |
	1 to: 200 do: [ :y | 
		((x < 50) and: [y < 50]) ifTrue: [ 
		f0 colorAt: x@y put: Color black ] ] ].
i0 redrawNeeded .	
```

<img src="https://euriscom.it/data/cuis-cookbook/cuis-draw-2.png" width=20%>

* now let's draw a red circle, in the center of the Form, again, pixel by pixel.
```smalltalk
1 to: 200 do: [ :x |
	1 to: 200 do: [ :y | 
		((x - 100) squared + (y - 100) squared) < (10 squared)  ifTrue: [ 
		f0 colorAt: x@y put: Color red ] ] ].
i0 redrawNeeded .	
```
<img src="https://euriscom.it/data/cuis-cookbook/cuis-draw-3.png" width=20%>


* **Exercise**. Make a black diagonal line running from the top left corer to the bottom right of the previous image.
* **Exercise**. Convert all white points in the previous image to gray.

------
Dr. Nicola Mingotti wrote this on 16-Sep-2021 in Cuis5.0-4834-32.image running in BeagleBone Black. 

