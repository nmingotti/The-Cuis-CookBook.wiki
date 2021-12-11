**Problem**. You want to quit Cuis, you press World->Quit and you get asked if you want to save. When want to save I save, when I want to quit I quit. So, the answer for me is default no and this menu gets in my way.

**Solution**. 
Place this into you startup script file. 
```Smalltalk                                            
Preferences disable: #checkLostChangesOnStartUp.                                                         
Preferences disable: #askConfirmationOnQuit.        
```

---------
Dr. Nicola Mingotti updated on 06-Sep-2021. Tested in Cuis5.0-4834.image
