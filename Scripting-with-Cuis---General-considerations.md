NOT COMPLETE ! ADDING THOUGHTS AS THEY COME

*   **What is a script ?**
    *   It is a program, in general a program that is not too large or complex.
*   **So Cuis can be good for that ?**
    *   Umm, yes, but Smalltalk starts to show its power when the program begins to be complex. If it can be solved in 10 bash lines, just make an ".sh" file, be practical !
*   **Again, what is a script ?** In reality a script can be two very different things:
    1.  **(type-a)** A script can be a sequence of shell commands combined with a more or less thick logic binding them.
        1.  Example-1. Computer, ssh to the vpn servers and show me the list of last 100 accesses.
        2.  Example-2. Computer, turn on a NAT for my BeagleBone connected via USB-OTG-Ethernet.
        3.  Example-3. Computer, please backup that infinite project i am working on that remote server, here and now.
        4.  Example-4. Computer, please visit all my servers and tell me if there is any systemd service not working well, do it now.
    2.  **(type-b)** A script can be just a program which does not use shell commands at all and it can also be not so short.
        1.  Example-1. The user "robot" receives all mails from the SolarLog machines reformat them in a decent way and deliver me and the maintenance guy all the messages in a bunch at 11:00 in the evening.
        2.  ....
*   **So finally, what is a script ?**
    *   A script is a program that is not compiled. When the machine runs it, it picks up the source code you wrote. It may then be pre-processed, byte-compiled and so forth, but the point here is: the machine picks up the code you wrote by hand. There seems to be a large agreement about this, a C program is hardly called a script, even if it does tiny stuff. Java, as well. C++, same business. etc.
*   **Where do we script ?**
    *   In general we script Unix like systems since most of the stuff we do there can be done writing and executing command lines (type-a). Therefore, most of the time, we would like just to pack these command lines together and give this bunch a memorable name. But we can script wherever (type-b).
*   **How do we do script in general ?**
    *   Since many times a script is just a sequence of shell command lines it is natural to write the script in the same language of your shell, that is .e.g bash, sh, ksh etc. When the script starts to become complex enough it might be more convenient to switch to a so called "scripting language", which should be a language who let us call decently shell commands but provide a better environment to describe the program logic, that is, to explain the computer what we want to do. Here comes: Perl, Ruby, Python, Tcl etc.
*   **We need a reference for comparison, I will use Python**.
    *   Python is not the greatest language to write a shell script because it was not borne to live in Unix and it does not have a super practical way to run shell command lines. On the other side, it is quite easy and a lot of people knows a bit of it, so let's focus on Python.
*   **REQUIREMENTS**. The script is supposed to run, today and tomorrow, if you don't change its code, the OS does not get a major update and your disk is not full, the script is supposed to work. This is less trivial than you might think.
    *   **problem-1**. Cuis evolves fast and it is a "rolling-release" software, kind of like Arch Linux. This is a problem in the scripting world, a majority of scripts start with `#!/bin/sh` for a reason, because `sh` does not change.  The same arguments holds for `awk` and `perl5`, you can count there will never be a python2 --> python3 problem since nobody is going to change the core of those languages.
        *   **protection**. Just download a Cuis release and use it as you scripting core language, NEVER, NEVER update it. When you update expect all of your scripts may potentially stop working.
        *   **alternative**. GNU Smalltalk (gst) is intended to be installed like Python and used like Python. it changes very slowly. There is a Debian package. There is one catch, very few people is using it.
    *   **problem-2**. The libraries, same problem as for the main programming language they change.
        *   **protection**. I don't have a real solution. Maybe just keep track of the date you download the libraries. You must be able to download the same release of of those libraries in the future.
        *   **alternative**. gst might be immune to that.
    *   **problem-3**. Script of (type-a) are mostly useful in servers which many times don't even have a screen device. Cuis is intended to work with a GUI, Smalltalk was invented as a graphical "operating system".
        *   **protection-1**. If you really think having to manage the extra burden of a fake GUI is worth, then use VNC. I do like that.
        *   **alternative**. You may try GNU Smalltalk, it is a text only version of Smalltalk.
    *   **problem-4**. Most of scripts are supposed to be able to die and maybe get restarted a few minutes later by systemd. This is not how Smalltalk thinks by default, if there is an "error" Smalltalk does not die, it shows you the debugger and it expects you to fix the problem before proceeding.
        *   **protection**. You can make Cuis die when the Debugger is called, but think it twice, this is not the way the system was conceived.
        *   **alternative**. Dunno what gst does in this case.
    *   ......
    *   **Why then should one use Smalltalk for scripting (type-a) ?**
        *   Because it forces a real object oriented way of thinking, which might be a benefit for your script clarity and future readability.
        *   (to test). It may offer the possiblity of changin a script which is running with modest difficulty. This seems really cool. But I can't say at the moment if practical.
    *   **Do you use gst for scripts ?**
        *   No, at the moment no
    *   **Why not ?**
        *   Because there is an ugly bug in the Debian package and at the moment (Debian-11 stable on 13-Jan-2022) `gst> 12.34` gives you a Zero Division exception.
    *   **Conclusion ?**
        *   At the moment I don't use Smalltalk for scripting (type-a).
        *   I use Cuis Smalltalk for scripting (type-b)
            *   when the program can be complex enough
            *   when I don't know very well what the program should do, I know there is a problem, I know I want to solve it, I know I don't want to do it by hand myself because it would be long and boring or impossible. I know i don't want a human to do it because it would be too much expensive, too much boring and the human would make a lot of mistakes. But I am also aware I don't know all the possible conditions nor I can predict them. What will happens during computations is partially open ended. You see, this is not the use case for normal programming language where when you start you should have a complete dominance of your problem. 
            *   when it must be changed several times because conditions changed.
            *   when it must be changed while it is running.
            *   when I want to inspect it while it is working.
            *   when i don't want to script to die in case of bug, i want to see what happened and fix it. (attention here, you pay for this, if the script does not restart in case of bug the users do not get the service)
            *   I don't update Cuis for services (kind of scripts that must be always running), I consider every script a little Smalltalk universe, closed and self consistent.
    *   **Should we do the same ?**
        *   I don't know, this is what i do, ask on the mailing list for other opinions.