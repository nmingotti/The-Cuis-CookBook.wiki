= Welcome to the Cuis-Smalltalk-Dev wiki!= 

Here you find technical information and notes about Cuis-Smalltalk.

For a gentle and structured introduction to Cuis-Smalltalk, you should visit its [https://github.com/Cuis-Smalltalk/Learning-Cuis Learning-Cuis] web page and/or read [https://github.com/Cuis-Smalltalk/TheCuisBook The Cuis Book].

* The content of this Wiki is **open**, in the sense that every article is **independent** and may be written by a different author. 
* Authors are invited to **sign** their document, at the end. Maybe to write also the date and the Cuis image the precedure was tested on.
* Being all this **experimental** Nicola asks you not to change the chapter structure nor the articles order. This will be changed by Nicola or Hilaire, or Ken and whoever may want to do it, but let's agree about it in the mailing list. Chaos lurks behind the corner.
* **Reliability**. Nicola (me) is writing this notes while learning Cuis. Some of what I write may not be the best way to solve the problem or it may not even be correct. Be patient, double check! Since I use these recipes myself I am going to improve them in time. 
* **Sorting principles**. Topics order is intended to go from easy to difficult. From frequently necessary to rarely used. From needed at the beginning of the programming experience to needed by black belts. These three forces, as the 3 laws of robotics, regulate what chapter goes toward the top of the document. They hold also for sub-chapters and articles. 
* **Exercises**. Authors are invited to leave a set of exercises at the end of  each page. Where it makes sense.


= Install, start up... Cuis and its environment = 

== Installation and start up ==
* [[Install and run Cuis in Windows]]
* [[Install and run Cuis in the Mac]]
* [[Install and run Cuis in Linux]]
* [[Run Cuis in the Web Browser. (SqueakJS)]]
* [[Run Cuis in a ARM platform, RPi, BeagleBone and similar. (Linux)]]
* [[Run Cuis in a remote server. (Linux) ]]
* [[Run Cuis on the metal: without Operating System]]
* [[How to keep Cuis updated]]
* [[How to load the most recent changes Juan made to Cuis-Smalltalk-Dev]]

== Cuis in its environment ==

* [[What is a .image file?]]
* [[What is a .changes file?]]
* [[What is a .user.changes file?]]
* [[What is a .log file?]]
* [[What is release of the image and VM I am running?]]

=== Scripting ===

* [[Do ENV variables affects cuis ?]]
* [[How do I pass a string to be executed by Cuis when it boots ?]]
* [[How do I pass a file to be executed by Cuis when it boots ?]]

= Programming Cookbook=  

== Things unique to Cuis and/or Smalltalk ==

Here are all the things that are totally unknown for anybody who never programmed in any Smalltalk.

* [[How can I make X ? Learn to fish in Smalltalk ]]
* [[First things first: 1+1 and "Hello World"]]
* How can I type in a basic object ? Know the [[literals]] !
* [[You want something to get done? Ask an object to do it!]]
* [[How do I define a function?]]
* [[How do I create my own Class with some methods inside it?]]
* [[What is a package? How do I create, load and unload one?]]
* [[My project needs to add a method to somebody else Class, how do I do it ?]]
* [[Learn how to use the Transcript]] . This is really important, better you take a peek.
* [[Interaction tricks]] . Those little keyboard/mouse shortcut you may find useful.
* [[Traps and pitfalls for polyglot developers]] . If you know more programming languages this page is for you.

== About a general Class and Object ==

* [[Create automatically all accessor for your new Class]]
* [[Change the way an Object is printed]]
* [[Find all objects referencing anObject]]
* [[How to dump and restore an Object]] -- STARTED
* [[How to manage a Class who should have only one instance]]
* [[Discover in what package a Class lives]]
* [[Follow step bye how a method call gets resolved. Example-1]]

== Data Structures ==

* Fundamentals: [[numbers, strings and symbols]]

=== Strings ===
* [[What Strings are made of and how]]
* [[String escape]]
* [[Automatically escape a complex string]]
* [[String formatting with format:]]
* [[String formatting with printf:]]
* [[A thousand ways to say new line]] . Newline, to text find it fast
* [[Trim white chars]]
* [[String joining]]  
* [[String splitting]]
* [[String search]]
* [[String replace]]
* [[Show me the string, but max N. characters]]
* [[Dump and restore JSON data strings]]
* [[How to hash a string]]
* [[Convert to Base64]]
* [[Convert strings from/to Utf8]]
* [[Jump to the next level of power, use Regex]] . Last in the list for complexity, but should be first for power, don't overlook this.

=== Collections ===
* [[The things you may call a List]] -- STARTED
* [[Array]] 
* [[Dictionary a.k.a. Hash Table]]

== Streams ==

* [[Make a stream from a string]], for reading.
* [[Write a long String with a Stream]]


== Date and time == 

* [[Get the current date and time]]
* [[Format date and time as you like most]]
* [[Date and time algebra]]
* [[Get the current time with the highest precision]]
* [[Get date and time as Unix epoch]]
* [[Get date and time in a different country]]
* [[Measure how much time it takes to run a code block]]


== Files and directories ==

You should keep in mind that Smalltalk uses files but it is not based on files. I copy here
part of a *Juan* mail to mailing list: "... The essential idea you need to be aware of when learning about all this is that Smalltalk uses files, but it is not file-based. What this means is that all the tools in the Smalltalk image (with the only exception of FileList and FileContentsBrowser) are NOT showing files, but **live objects**. The way them relate to files is usually not really important ...".

* [[How to Read or Write a text file]] (no streams, only strings)
* [[How to Read or Write a text file with a Stream]]
* [[Read a file line by line]] . Or any general delimiter. 
* [[Find the current directory, list it and move in the directory tree]]
* [[Filename extensions: .txt, .csv, .json ... ]]
* [[Check things on a pathname. Is there anything? Is it a file? Is it writable? ... ]]
* [[Delete files and directories]]
* [[Read/Write a binary file]]
* [[Create a new non-existing file name]]
* [[Using file locks]] -- TODO
* [[Get the list of open files]]
* [[Get the directory where a Class (its Package) is stored]]
* [[Where is the image file? Where is the VM?]]

== Processes ==

* [[Smalltalk processes are not Unix processes]]
* [[See the list of running processes]]
* [[Run a new process]]
* [[Kill a process]]

== .... ==

== Uncategorized useful features ==

* [[Quick exception handling]], equivalent of Python `try ... except`
* [[Assertions]]
* [[Errors, raise and catch signals]]
* [[Run a method every 2 hours or every day at 15:00]], equivalent to Unix cron
* [[Zip and unZip files and directories]] --- TODO, miss zipping
* [[Convert a file to/from Base64]]
* [[Deal with XML files]] -- STARTED 
* [[About Random]] 
* [[How to invoke the garbage collector]]
* [[Adapt newline characters to Cuis standard]]  

== Run external programs ==

If you run Cuis in Linux/Unix, at to some extent also in the Mac, you can use thousands of already written shell 
programs that solve the most diverse issues. Do you want to know how much free space is available on the disk? 
How many wireless networks your computer can see? Run a R script to make a fantastic plot? These and thousands
other things are possible once you are able to leverage the power of Unix from Cuis. 

You can perform this kind of operations with the module `OSProcess` included in Cuis or with the external package 'CommandShell`. The second is easier the first is more lower level.

* [[Traps and pitfalls specific to running external programs]]
* [[Run a program with OSProcess]]
* [[Run a program with CommandShell]]


== Networking and the Web ==

* [[How to ping a computer]]
* [[How to discover the IP of a given hostname]]
* [[How to get a webpage content]]


== Databases ==

* [[Talk to PostgreSQL]]
* [[Talk to MongoDB]]
* [[Talk to SQlite]] 

== .... ==

== Scripting Cuis  ==

This section is about setting Cuis to start up in the way you like it, on any image you may want to boot.

* [[Author name and initial programmatically]]
* [[Set your preferred font size]]
* [[Stop the system from asking to save the image on pressing Cuis World->Quit]]
* [[An example of customized Cuis startup]] Requires only one executable script file ! 

== Scripting with Cuis ==

Is it possible to make Unix scripts with Cuis? Does it makes sense? This section explores these subject.

== Delivering an application written in Cuis ==

This sections explores ways in which you can have other people, non programmers, use the 
your latest application. 


= Morphic Cookbook= 

* [[ Basic operations with Morphs ]]
* [[ Kill a Morph ]] . A few ways to do destroy a Morph.
* [[ Place Morphs in World as you wish, automatically ]]
* [[ Drawing and pictures with the ImageMorph ]]
* [[ Application. Convert a color image to black and white ]]
* [[ Application. Show contours in an image ]]

= The compiler =
This notes are taken reading the wonderful document "The HitcHiker's guide to the Smalltalk Compiler" by Vassili Bykov,  [here](https://github.com/Cuis-Smalltalk/Cuis-Smalltalk-Dev/blob/master/Documentation/HitchHikersCompiler.md) .
* [[The Cuis scanner]]. 
* [[The Cuis parser]].
* [[See the compiled code]]. 

= Virtual Machine=
* [[Building the Virtual Machine]] 
* Building the [[VectorGraphcis plugin]]
* [[Choosing between FFI and plugin]]

= Applications built on Cuis =
* [[DrGeo]] 

= Essays =
* Essays are documents that explore a subject in a level of depth greater than a typical cookbook recipe. 
* Any author feel free to add their title here. Please sign the essay with your name, possibly also in the title. Ex. *Understanding the random number generator by Mr.J.White*.
* The essay is your little book, I [NM] am not going to modify your text. 
* We may find a better and standard position for this kind documents in the future.
== List of essays == 
* [[Understanding FFI by.XXX.]] This eassay ... is about ... 

= TODO =

These are reminders for [NM] about things to do in the Cookbook

* Page about ';' -- '::' -- 'yourself'.
* Video about installation of Cuis, not so easy the first time
* Video about updating Cuis, not obvious
* Video about using the Transcript efficiently
* Video about creation of a minimal GUI
* Video about creation of a minimal application, runnable from Linux command line
* Video about creation of a minimal application, runnable from Windows GUI
* Video about making Tests, and discovering how to use existing classes with them
* Video-or-page about variables, especially class variables

