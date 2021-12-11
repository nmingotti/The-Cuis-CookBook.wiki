
* **Objective**. Convert a color image in black and white. 

<img src="https://euriscom.it/data/cuis-cookbook/cuis-applic-convert-bw-1.png" width=40%>

* You are invited to do it alone and then, maybe, to watch what follows. It is really a nice 
and simple exercise. 

* First load a couple of images, we will work with the one on the right side. 
```smalltalk
". this is needed to load the ".png" file "
Feature require: 'Graphics-Files-Additional'. 

". first image, just for comparison"
ImageMorph new image: (Form fromFileNamed: '/root/lena.png'); openInHand .

". make a second image, where i want to work"
im2 _ ImageMorph new image: (Form fromFileNamed: '/root/lena.png'); openInHand .
```
<img src="https://euriscom.it/data/cuis-cookbook/cuis-applic-convert-bw-2.png" width=40%>

* Then we need to make a bit of experience with Colors and define a strategy
```smalltalk
Color blue. " (Color r: 0.012 g: 0.263 b: 0.875) "
Color blue red. " 0.0117647061124444 "
Color black . " (Color r: 0.000 g: 0.000 b: 0.000) "
Color white. "(Color r: 1.000 g: 1.000 b: 1.000)" 
```
Ok, it seems all pretty easy, a color strength on each pixel is a value between 0 and 1 of reg, green and blue.
So we will take the average strength of red, green and blue and convert it to a white strength value (a grey level).
Observe that white will remain white. 

* Let's take out the Form, remember, you work pixel by pixel on Forms. Also we need to know the bitmap dimensions.
```smalltalk
". extract the form " 
f2 _ im2 form.
". extract the form dimensions"
f2 extent . " 225@225 "
```

* Finally let's do the conversion
```smalltalk
1 to: 225 do: [ :x  |
	1 to: 225 do: [ :y | |c gr|
		c _ f2 colorAt: x@y . 
		". gray level "
		gr _ (c red + c green + c blue) / 3.0.
		f2 colorAt: x@y put: (Color r: gr g: gr b: gr).
		] ].
```

* And let's force an update on the ImageForm
```smalltalk
im2 redrawNeeded .
```
... voila' the result. It is quite surprising a such trivial approach produced a decent outcome!

<img src="https://euriscom.it/data/cuis-cookbook/cuis-applic-convert-bw-1.png" width=40%>

<pre>
.
.
</pre>

<p style="margin-top:50px"> <b>Exercise</b>. Make it in a red filter, like this: </p>

<img src="https://euriscom.it/data/cuis-cookbook/cuis-applic-convert-bw-3.png" width=40%>


--------
Dr. Nicola Mingotti wrote this page on 16-Sep-2021. Run in Cuis5.0-4834-32.image in a BeagleBone Black.

