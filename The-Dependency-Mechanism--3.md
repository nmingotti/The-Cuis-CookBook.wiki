*   In Cuis the dependency is handled with the  [Observer pattern](https://en.wikipedia.org/wiki/Observer_pattern)
*   In the observer pattern an object called **subject** \[maintains a list of **observers**. Whe **subject** notifies its **observers** when it changes.
*   In Cuis the Parent-Dependent pattern is implemented with the Subject-Observer this way

<table><tbody><tr><td>connection making. <strong>objB</strong> wants to be informed of changes in <strong>objA</strong>.</td><td><code>objA addDependent: objB</code></td><td><code>objA when: #changed send: #param to: objB</code></td></tr><tr><td><strong>objA</strong> tells the objects who are watching it that it changed state.</td><td><code>objA changed: #param</code></td><td><code>objA triggerEvent: #changed with: #param</code></td></tr><tr><td><strong>objB</strong> reacts to <strong>objA</strong> state change running a method</td><td><code>objB update: #param</code></td><td>&nbsp;</td></tr><tr><td>we want <strong>objB</strong> to stop watching <strong>objA</strong></td><td><code>objA removeDependent: objB</code></td><td><code>objA removeActionWithReceiver: objB forEvent: #changed</code></td></tr></tbody></table>

*   Observe that the parameter `#changed` is used explicitly in Cuis to build Parent-Dependent pattern, better not to use it if not for that.
*   asdf