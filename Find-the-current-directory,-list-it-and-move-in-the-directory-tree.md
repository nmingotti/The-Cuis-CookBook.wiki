**CAVEAT**. This recipe is cooked in a Linux system. In a different OS pathnames can look different.

* Where are we? What is the *current working directory* ?
```smalltalk
DirectoryEntry currentDirectory .      "=> /home/p/prog/smalltalk "
```
This means that if I now ask Cuis to write a file telling it a *relative pathname* e.g. `myTest.txt` it will be written
into `/home/p/prog/smalltalk/myTest.txt`. 

* **Move UP**. Let's get the directory `/home/p/` father
```smalltalk
'/home/p' asDirectoryEntry parent.      "=> /home "
```

* **Move DOWN**. Observe you can start the child directory name with or without trailing '$/'. 
```smalltalk
'/home/p' asDirectoryEntry / '/prog'     "=> /home/p/prog"
'/home/p' asDirectoryEntry / 'prog'     "=> /home/p/prog"
```

* Let's see what is inside a certain directory, say it is my home '/home/p/'
```smalltalk
'/home/p' asDirectoryEntry children.
```

* Let's see only the directories inside `/var/log`
```smalltalk
'/var/log' asDirectoryEntry directories .     
"=> #(/var/log/hp /var/log/samba /var/log/apt /var/log/postgresql /var/log/unattended-upgrades ... 
/var/log/installer /var/log/exim4) "
```

* Let's see only files inside `/var/log` 
```smalltalk
'/var/log' asDirectoryEntry files.      
"=> #(/var/log/messages.3.gz /var/log/lpr.log.3.gz /var/log/debug.4.gz /var/log/vmware-network.log ... 
/var/log/user.log.1) "
```

**Exercise-1**. Determine if you have more files or directories inside your `/var/log`.

**Exercies-2**. Count how many directories you have under your home and all its sub-directories. 

---------
NM on 11-Aug-2021. Tested in Cuis5.0-4738.image.