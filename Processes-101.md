*   Open a **Transcript** window and a the **ProcessBrowser**, keep them open and run what's next.
*   We **create a process** that every seconds print a random number in the Transcript window, like this:

```smalltalk
pr1 _ [ [true] whileTrue: [ 
        Transcript log: 'process runnning -- id: ', (100 atRandom asString) .
         (Delay forDuration: (Duration seconds: 1)) wait.
        ] ] newProcess.
```

*   You should see it already in the ProcessBrowser, but **let's give it a name** so you will see it better

```smalltalk
pr1 name: 'test --- pr1'. 
```

*   You should also see in the ProcessBrowser, on the left side the priority of the process is 40. As the Morhipc UI. We don't like that, we want our processes to have inferior priority in general, just to be sure they are not going to starve our user interface.
*   We **change the priority** process with:

```smalltalk
pr1 priority: 30. 
" or, with more readability and no magic numbers "
XXX
```

*   In the Transcript window you still see no output, indeed the process is by default in a **suspended state**

```smalltalk
pr1 isSuspended .       "=> true "
```

*   let's **start the process** sending it the `resume` message.

```
pr1 resume. 
```

*   now you see stuff in the transcript
*   try to **freeze it** sending the `resume` message

```smalltalk
pr1 resume. 
```

*   When you are sick of the thing and you want to get rid of the process, **just kill it** with:

```smalltalk
pr1 terminate. 
```

*   Observe that after this you can't see the process in ProcessBrowser.
*   **Exercise**. The 'bomb', a process that will make you loose control of Cuis. Be sure you have nothing to loose in your running Cuis. Redefine **pr1** without the 1 second delay. Make pr1 of priority 30, then run it. You will see line+numbers getting printed  quite fast in the Transcript but still, you have control of the user interface. Suspend pr1, give it priority 50, higher than the UI, resume it ... bam ! You are almost fried now. You may be able to recover pressing `Alt+.` .