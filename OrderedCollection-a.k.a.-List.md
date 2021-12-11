If you come from other programming languages as Python, Ruby, Lisp etc. you will be familiar
with the concept of a **List**. A wonderful data structure where you can add and remove stuff
of very different kind. The nearest class we have in Cuis for that is the **OrderedCollection**.

**CAVEAT**. In the sequel, to make things easier will use a sloppy language. I will say always
**list** but there is not concept of list in Cuis. It will be in any case always a subclass
of **SequenceableCollection**.

### Make an ordered collection way-1
```smalltalk
oc1 _ OrderedCollection new.  "=>  an OrderedCollection() "
```
### Put some data into the OrderedCollection
```smalltalk
oc1 add: 1.
oc1 add: 'foo bar'. 
oc2 _ OrderedCollection new. 
oc2 add: 'tizio' . 
oc2 add: 'caio'. 
oc2 add: 'sempronio'. 
" now add a list to a list ! "
oc1 add: oc2. 
oc1         "=> an OrderedCollection(1 'foo bar' an OrderedCollection('tizio' 'caio' 'sempronio')) "
```
### Explore what is inside `oc1`, the print is really ugly, leverage Smalltalk power.
```smalltalk
oc1 explore. 
```
### When you want to make a quick 'list' of things for experiment you can do
```smalltalk
v _ #(1 2 3).    "=>  #(1 2 3) "
v class. " Array "
```
or 
```smalltalk
v _ {1+2. 123. 7/2. 'hello'.}. " #(3 123 7/2 'hello') "
v class. " Array "
```
This last way permits you to make a list with the result of the evaluation of a *sequence of commands*.

**Attention**. Observe `v` now is an **Array**, not an **OrderedCollection**. 

**Exercise**. Go the the Browser and convince yourself **Array** and **OrderedCollection** have a common ancestor
**SequenceableCollection** so we can expect to do some common operation. 

**Exercise**. From the Browser get an idea of the messages you can send to a **SequenceableCollection**.

### Check if a list contains an element 

### Iterate over all the elements of a list, side effective 

### map. That is, apply an operation to all elements of a list and build a new list of elements 

### Get the first element in a list satisfying a property

### Get all elements in a list satisfying a property 

### Count how many elements in a list do satisfy a property




-------
NM Started on 15-Aug-2021. Tested in Cuis5.0-4738.image




 
