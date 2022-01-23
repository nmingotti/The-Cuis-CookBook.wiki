*   In Cuis the dependency is handled with the  [Observer pattern](https://en.wikipedia.org/wiki/Observer_pattern)
*   In the observer pattern an object called **subject** maintains a list of **observers**. The **subject** notifies its **observers** when it changes.
*   In Cuis the Parent-Dependent pattern is implemented with the Subject-Observer this way

<table><tbody><tr><td>&nbsp;</td><td><strong>Parent-Dependent</strong></td><td><strong>Subject-Observer</strong></td></tr><tr><td>connection making. <strong>objB</strong> wants to be informed of changes in <strong>objA</strong>.</td><td><code>objA addDependent: objB</code></td><td><code>objA when: #changed send: #update to: objB</code></td></tr><tr><td><strong>objA</strong> tells the objects who are watching it that it changed state.</td><td><code>objA changed: #param</code></td><td><code>objA triggerEvent: #changed with: #param</code></td></tr><tr><td>when &nbsp;<strong>objA</strong> state changes the message <code>update</code> is sent to <strong>objB</strong> with a parameter.</td><td><code>objB update: #param</code></td><td><code>objB update: #param</code></td></tr><tr><td>we want <strong>objB</strong> to stop watching <strong>objA</strong></td><td><code>objA removeDependent: objB</code></td><td><code>objA removeActionWithReceiver: objB forEvent: #changed</code></td></tr></tbody></table>

*   Observe that the parameter `#changed` is used explicitly in Cuis to build Parent-Dependent pattern, but that is actually a free parameter in the Observer model.
*   In Cuis6 **Model** is substituted by **ActiveModel**, if you look into the implementation of the Parent-Dependent pattern you will see that dependencies between objects go by default stored in class variable **ActionMaps** of **ActiveModel** . This instead of using class variable **DependentsFields** of class **Object**, as done in the classic implementation, for example in VisualWorks and Squeak.
*   **Exercise**. Use `ActiveModel actionMaps` to explore the **ActionMaps** class variable content.
*   Mirroring our previous example in the Parent-Dependent model, we impolement of two simple classes (in the Subject-Observer model) **MyActiveNumber** and **MyObserverNumber** for objects **objA** and **objB**, where **objB** is observer for **objA**. We want to keep the dependency mechanism localized so **MyActiveNumber** will be subclass of **ActiveModel** (instead of **Object**). When **objA** changes we want **objB** to receive the message `update`, we don't want to pass any parameter, **objB** will ask what it need to **objA**. You can get the fileout here: [MyActiveNumber.st](https://github.com/nmingotti/The-Cuis-CookBook/blob/main/code/MyActiveNumber.st) and [MyObserverNumber.st](https://github.com/nmingotti/The-Cuis-CookBook/blob/main/code/MyObserverNumber.st) .

```smalltalk
ActiveModel subclass: #MyActiveNumber
    instanceVariableNames: 'value'

MyActiveNumber >> initialize
    value := 0. 
    ^ self 

MyActiveNumber >> value 
        ^ value 

MyActiveNumber >> value: aNumber        
        value := aNumber
        self triggerEvent: #iChanged 

Object subclass: #MyObserverNumber
    instanceVariableNames: 'value model'  

MyObserverNumber class >> newWithModel: anObject
    ^ super new initializeWithModel: anObject

MyObserverNumber >> initializeWithModel: anObject
    value := 0.
    model := anObject . 
    model when: #iChanged send: #update  to: self .  
    ^ self     

MyObserverNumber update
    |vPar vMe |
     vPar := model value. 
     vMe := vPar * 2.
     value := vMe.
     Transcript show: ('my MODEL value is:{1} and mine is value:{2}' format: {vPar. vMe} ). 

MyObserverNumber value
         ^ value                                            
```

*   Then try everything works with a little interaction from the Workspace

```smalltalk
objA := MyActiveNumber new. 
objB := MyObserverNumber newWithModel: objA. 

objA value .  "=> 0"
objB value.   "=> 0"

objA value: 10.  

objB value. "=> 20" 
```

*   **Exercise**. explore **objA** and convince your self it contains the map toward object **objB**.