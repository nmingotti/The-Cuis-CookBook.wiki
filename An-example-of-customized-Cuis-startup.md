**Problem**. Having to deal with a configuration file to run Cuis is a bit boring. It is easier if the configuration is embedded in the startup script. 

### Best solution found
* **CAVEAT**. This works only in *Linux* and other *Unix* like systems. In *Windows* probably only if you have *Cygwin* or something equivalent.
* This code comes from a BeableBone-AI, which is an ARM and uses a 32-bit image, **remember to adapt** at least the last line of the script.
* There are a few nice things with this approach:
  * In comparison to the standard strategy of defining an **.st** for the the Smalltalk code and an **.sh** script to lunch Cuis, you define only one file which contains both the Smalltalk and the Shell code. Which is really cool because like that all your Cuis script logic is inside the runnable script itself.
  * In comparison to passing a string to the command line, with this method you are completely free to type in your Smalltalk code: i.e. you can use all the nice caracters like: $,',`,{ which would otherwise create trouble to the Unix shell.

```
#!/bin/sh

# WHAT: This is a Cuis startup script that define in itself
#       a Smalltalk configuration file. It has the following benefits:
# 
# . You script logic is inside the same file you use to run Cuis, i.e. you
#   don't need two separate files: '.sh' and '.st' .
# 
# . Using the quoted HereDocuments 'FEOF' we are free to use characters
#   $, ', `, { etc. inside our Smalltalk code script.
# 

# . where to put the script file which we are going to type below
SCRIPT_FILE='/tmp/cuis-boot-script.st'

# . write your scriptfile between 'FEOF' and FEOF, as done below
# 
(
cat <<'FEOF'

"-] suggested by Hilaire on the mailing list. 
     without this the existing morph on boot do not get cancelled.
"
self runningWorld doOneCycle.


"-] get rid of all the morph except taskbar "
list _ UISupervisor ui submorphs.
list do: [ :x | x delete ] .


Preferences standardFonts.
Preferences disable: #checkLostChangesOnStartUp. 
Preferences disable: #askConfirmationOnQuit. 
Utilities setAuthorName: 'Nicola Mingotti' initials: 'NM'.

".To avoid aving a lot of log files   "
Preferences disable: #autoNumberUserChanges.
Preferences disable: #logDebuggerStackToFile.

"-] open a Workspace "
Workspace openWorkspace. 

FEOF

) > $SCRIPT_FILE

# . run Cuis with our configuration script file 
# . CAVEAT, adapt this line to your VM and image file ! 
# 
./sqcogspur32linuxhtRPi/squeak Cuis-Smalltalk-Dev/Cuis5.0-4885-32.image -s $SCRIPT_FILE
```
