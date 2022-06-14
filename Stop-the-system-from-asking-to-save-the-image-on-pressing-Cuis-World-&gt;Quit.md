**Problem**. Frequently when you are testing you would like to quit your Cuis fast and without being asked for any confirmation. How to do that ?

**Solution**. Run these two commands, either from the Workspace or from a startup script. 

```smalltalk
Preferences disable: #checkLostChangesOnStartUp. 
Preferences disable: #askConfirmationOnQuit. 
```