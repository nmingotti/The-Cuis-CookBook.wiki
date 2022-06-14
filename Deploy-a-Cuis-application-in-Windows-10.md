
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


## An application that produce some output in a Command Shell 
* We want Cuis to compute something, print it out and the shell and quit
* We load a basic image
* We say was to want to print out with a Smalltalk string command passed as parameter
```
----- foo.bat ---------------
@echo off  
C:\CUIS\squeak.cog.spur_win64x64\SqueakConsole.exe C:\CUIS\borghiSerialExpoter.image 
              -d "StdIOWriteStream stdout nextPutAll: 'hello world'; newLine." 
              -d "Smalltalk quit."
pause 
-------------------------------
```
* **ATTENTION**. Observe well that if you want to write to the WindowsCommand shell you need to run `SqeuakConsole.exe` instead of `Squeak.exe`.  
* Observe that newlines were added for clarity, the line starting with `C:` and lasting with `quit."` is a single long line.
* Observe that Cuis gets terminated by the `Smalltalk quit` command.
* Observe that the `pause` command is needed to keep the CommandShell black window open after Cuis has finished running.

## An application that runs in background as a minimized Window
* We want to run an application that must run in background for a while, still terminate when it has finished doing its job.
* This is **not a service**. It is not an application that must be on for a long time. 
* One way to make the application run minimized is to make PowerShell script
* The PowerShell script by default is not runnable so we make also a Batch script to run the PowerShll script.
```
---- foo.ps1 -------------------
Start-Process .\squeak.cog.spur_win64x64\Squeak.exe -ArgumentList .\borghiSerialExpoter.image 
                                                    -WindowStyle Minimized
--------------------------------
```
* It is supposed here that `foo.ps1`, `borghiSerialExporter.image` and the directory `squeak.cog.spur_win64x64` are contained in the same directory. For this reason we use relative file positions in the script. 
```
---- foo.bat -------------------
@echo off 
cmd /c start /min "" powershell -WindowStyle Hidden -ExecutionPolicy Bypass 
                                -File "C:\CUIS\foo.ps1"
--------------------------------
```
* Double clicking on `foo.bar` the Cuis program (that is the image `borghiSerialExporter.image`) runs.
* The Cuis GUI is minimezed by default, we can see it only if we click it
* We see no black screen associated to the Batch file
* We see on blue screen associated to the PowerShell file
* This image does not terminate alone, we need to close it by hand. 
