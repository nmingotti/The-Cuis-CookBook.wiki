*   Open a Transcript window and a the Process Browser, keep them open and run what's next.
*   We create a process that every seconds print a random number in the Transcript window, like this:  

```smalltalk
pr1 _ [ [true] whileTrue: [ 
		Transcript log: 'process runnning -- id: ', (100 atRandom asString) .
		 (Delay forDuration: (Duration seconds: 1)) wait.
		] ] newProcess.
```

*   You should see it already in the ProcessBrowser, but let's give it a name so you will see it better

```smalltalk
pr1 name: 'test --- pr1'. 
```

*   In the Transcript window you still see no output, of course indeed the process is by default in a suspended state

```smalltalk
pr1 isSuspended .       "=> true "
```

*   c
*   d
*   e
*   f
*   g

pr1 \_ \[ \[true\] whileTrue: \[   
 Transcript log: 'process runnning -- id: ', (100 atRandom asString) .  
  (Delay forDuration: (Duration seconds: 1)) wait.  
 \] \] newProcess.