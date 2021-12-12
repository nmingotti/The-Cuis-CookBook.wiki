*   You absolutely need the package `OSProcess`
*   Then watch these interactions it should be all clear to you

```smalltalk
UnixProcess env.  " => a Dictionary(#CLUTTER_IM_MODULE->'ibus' #COLORFGBG->'0;15' 
#COLORTERM->'truecolor' #DBUS_SESSION_BUS_ADDRESS->'unix:path=/run/user/1000/bus' .... 
#DESKTOP_SESSION->'plasma' #DISPLAY->':0.0' ) " 

UnixProcess arguments . 
"=>  #('Cuis-Smalltalk-Dev/Cuis5.0-4975.image' '-d' 'Preferences veryBigFonts.') "

UnixProcess programName . 
"=> './sqcogspur64linuxht/lib/squeak/5.0-202003021730/squeak' "

UnixProcess stdOut nextPutAll: 'Hello world ! '. 
UnixProcess stdErr nextPutAll: 'Hello world ! '. 
```