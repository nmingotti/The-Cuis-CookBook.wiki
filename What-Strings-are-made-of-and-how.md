
* Strings Smalltalk and many other languages are a sequence of Characters.

* A Character is typed in like this:
```smalltalk
$a class .    "=> Character "
$b class.     "=> Character "
```

* Therefore you can make a string converting strictly from a sequence of Characters as in 
```smalltalk
#($h $e $l $l $o) as: String .      "=> 'hello' "
```
or also 
```smalltalk
String newFrom: #($a $b $c). " 'abc' "
```

* The most common way to type in a String literal is this one
```smalltalk 
s1 _ 'hello world'. 
s1 class. " String "
```

* You can the convert from a String to an sequence of charaters as 
```smalltalk
s1 asArray .       "=> #($h $e $l $l $o $  $w $o $r $l $d) "
```

* By default String in CuisSmalltalk as sequence of **Latin1** characters, each of them is encoded in 1 byte.
You can see the raw byte representation of the Characters in a string as 
```smalltalk
s1 asByteArray . "=>  #[104 101 108 108 111 32 119 111 114 108 100] "
```



