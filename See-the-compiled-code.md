**Example**
* Open the **Browser** and go to visit the code of `Float>>abs` 
* Right click on `abs` method and select *inspect CompiledMethod*
* An *Inspector window* pops up, on its left pane select *all bytecodes* and you should see something like:
```smalltalk
41 <70> self
42 <20> pushConstant: 0.0
43 <B4> send: <=
44 <9B> jumpFalse: 49
45 <20> pushConstant: 0.0
46 <70> self
47 <B1> send: -
48 <7C> returnTop
49 <78> returnSelf
```