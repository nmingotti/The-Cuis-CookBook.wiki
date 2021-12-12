NOT COMPLETE -- ACCUMULATING MATERIAL

It would be easy here to fill 10 pages of abstract concepts, I don't want to do that. We will compare Smalltalk with another language, a popular one, a good one: Python. If you know already Python why should you learn Smalltalk? 

Let's start from a fundamental concept, almost all popular programming languages can solve almost all existing problems. So why to learn more than one? Well, quoting _Wittgenstein_  "My language is my world", this holds true also for programming languages, when you choose a programming language you actually don't choose what it is possible to do, but what it will be easy to achieve, the computer view of the World, what it will be easy to talk about. For example, in C you can access directly memory locations, in Python and Smalltalk you can't easily do it, therefore if you are working very low level, e.g. you are writing a driver, C is just a more fit tool. Then, suppose your problem is to take all files in your hard drive and find the 10 largest. Well, in C to do this it will take about 1 hour, minimum. In Python and Smalltalk you can do it in a few minutes. 

Factors useful in deciding the programming language for your next task.

*   **execution speed**. How fast can your code run? Here the fastest are C, Fortran, C++, . Python and Smalltalk can't even compare to them. TODO COMPARE Python and Smalltalk speed. 
*   **cross OS portability**. Can you run your code in a Mac, Windows, Linux, BSD ? Here Python and Smalltalk are very good and C is very bad, your code is going to run on the major OS without changes or with little changes. For example in Windows the root directory is 'C:\\' in Unix like systems it is '/'. This little things must always be fixed. In C you would need to compile a specific version of the program for every OS. 
*   **cross architecture portability**. Can you run your code in an normal PC as well as in a RPi, in a BeagleBone Black, in a Web browser ? In C this is a problem, Python is quite portable, Smalltalk is the king it can run in XXX 
*   library availability for your task. 
*   community size.
*   develpoment speed. 
*   software maitainability.
*   developer happiness. 

 There is a first factor which is very important which is **execution** **speed**. Some languages are faster than others for example C is faster than Python and Smalltalk, so if speed is your paramount interest, let's say you are writing a new matrix multiplication algorithm it is better you just do it in C. 

**Pure v.s. Mixed languages**. Python is an imperative programming language which borrow some Object Orientation principles, some functional style and tryies to make everybody happy. Consider this `l = [1,2,3]` you made a list, you can't say `l.len()` as it should be if Python was reasonable object oriented, no, no, you must do `len(l)`. This is just arbitrary. There is not a global plan in the Python language, it grows to accomodate new fashions. Smalltalk is completely different. In Smalltalk there is a plan, a view of the world and it is unescapeable, everything is an object and the only thing you can do is to send and object a message. Therefore if i tell you that the format to send a message to an object is `OBJECT MESSAGE` then you can know already that if `L` is some kind of list object and `size` is an available messsage for it, for sure, you just do `L size`. Do you want to upcase a string? what if `S` is a string you just to `S upcase`. 

**A prgramming lanuage v.s. an operating system**. ... 

**Closed languages v.s. Open languages**. Suppose you want to teach a Python string how to do something. That is for example you red a CSV file or receiveing data from a web form, you are parsing fields and you have one for phone numbers. You may have prepared a proper PhoneNumber class to deal with this kid of data but when you read the CSV it will arrive you as a String. So you would like to do something like this: `'+39425805040'.toPhoneNumber() `  well, you can forget about it, you can't do it in Python, built in data structures are untouchable. In Smalltalk instead it is a silly business you add the `toPhoneNumber` to the String class and that's it, your program now knows how to transform String into PhoneNumbers. 

**Chained v.s. unchained languages**. Suppose you are dealing with a very special problem and you need to redefine a builtin method.... no tail call regression ...

**Live programming environment v.s. Write-Run-Stop-Write-Run loop**. This will seem magic to you, it was for me. The way we are used to program computer is this. We write a program, run it, see what does not work, stop it (it does not dies by itself for a bug) write in a correction, run again. Repeat the loop, this is your programmer day. If you are unlucky there is also the compile step, if you are really unlucky add the reboot step. Well, forget about this horrible situation, the Smalltalk programming environment is always active! Smalltalk never stops, when a strange condition happens a debugger pops up and asks you 99% of the time "This object does not know how to answer to the message you sent him, what do we do?" . It is nothing dramatic, you teach the object how to answer the message and the programs goes on. It seems unreal, but it is just like that. Your programmer day is now building nice objects which are able to undestand messages. It could be that you are a scientific programmer and you need to teach the object `Matrix` how to deal with a message `eigenvalues`, it could be you are into web programming and your `WebServer` object has received a message `getPriceItemWithCode:231231231` it does not matter what you need to teach your computer, the scheme is fixed, it is just object and messages. 

**HackableSystems v.s. LockedSystems**. Suppose one day you want to change your control structures, for example, in your application, you would like to define a different kind of for loop, let's call it the `forgettyFor`, that on each loop if forgets to iterate over one element taken at random. That is not going to be easy in Python. In Smalltalk it is trivial, because the for loop is achieved with a message, you want to define `forgettyFor` it is just matter of defining a new message.

**Maintainability**. The order spurs from the object system. ... 

**Live inspectable and changeable objects**. This concept does not exist in python. 

**The magic of the event system**. 

**Programming by simulation**.