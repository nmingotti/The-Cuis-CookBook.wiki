  
pr1 \_ \[ \[true\] whileTrue: \[   
 Transcript log: 'process runnning -- id: ', (100 atRandom asString) .  
  (Delay forDuration: (Duration seconds: 1)) wait.  
 \] \] newProcess.