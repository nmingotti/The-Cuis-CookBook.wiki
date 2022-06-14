
## Remarks

* Attention, to **quote** on the Windows Command Shell you need to use `"`
* We suppose we don't want to **compile**, we want to solve the problem with just **CommandShell** and **PowerShell**
* An application in the simplest case is just an **image** ready to be run by the VM.
* In more demanding scenarios we may want to pass to the VM also a Smalltalk **command string** or a smalltalk **script file** to 
  be run after the image has been loaded. 
* The main complication in Windows is not to have **unwanted black screen or other windows popping up** and polluting the screen. 
* In Windows as of today [14-jun-2022] it is not possible to run an application **headless**. see [here](https://github.com/OpenSmalltalk/opensmalltalk-vm/issues/639#event-6801545731).
* In Windows as of today it is clear what happens when **command line parameter** inserted are wrong. The VM does not complain alwyas and not in the same way. It does not print a list of currently accepted parameters. 

## The simplest case, just run an application with a GUI

* We want to click on an file name and run the application
* We need to prepare a `.bat` file
```
----- foo.bat ------------ 
@echo off 
start /B C:\CUIS\squeak.cog.spur_win64x64\Squeak.exe C:\CUIS\borghiSerialExpoter.image
--------------------------
```
* The `start /B` is for avoiding the popping up of the Windows `cmd` black screen
* Just double click the `foo.bat` file and your Cuis image `borghiSerialExporter.image` will be run.


## TODO. An application that produce some output in a Command Shell 

## TODO. An application that runs in background as a minimized Window