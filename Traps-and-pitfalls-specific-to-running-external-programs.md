
* I run most of my extrenal commands in **Linux**, sometimes in **xBSD**. These procedures may work in the Mac, since it is a descendant of BSD but they will not work in Windows.

* In different Unix-like systems the same command can be in different positions in the filesystem. For example in Linux Debian `date` is in `/usr/bin/date`. In the Mac it is in `/bin/date/`.

* **TODO** . If you run your external command synchronously your code will be easier to read but ... 

* If you run commans through the `bash` or `sh` and pass pathnames to it, they should be quoted or a white space can bring you unexpected results.

* In Smalltalk we write strings with `'...'` and in the Bash shell the same character is used
for quoting without interpolation, you will soon discover escaping your command can be not trivial. This fact is worsened by the escape character in Smalltalk being again `$'`. 

* Given the previous points I recommend you never to run `rm` or any destructive command. Mistakes and the
unexpected do happen.

* If part of your shell command is taken from user input (e.g. a web page form)
consider **bad guys exist** and they try to inject executable code in the forms. Imagine this scenario, you asked the user to give you a mail address and you would like to give that string to the `mail` command. But the user instead wrote `$(cd ; rm -rf *)`, say farewell to your home directory.
 
