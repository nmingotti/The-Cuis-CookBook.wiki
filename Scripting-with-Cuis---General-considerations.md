NOT COMPLETE ! ADDING THOUGHTS AS THEY COME ... 

*   **What is a script ?** It is a program, in general a little program, where we want to run from time to time. 
*   **Again, what is a script ?** In reality a script can be two very different things:
    1.  **(type-a)** A script can be a sequence of shell commands combined with a more or less thick logic binding them. 
        1.  Example-1. Computer, ssh to the vpn servers and show me the list of last 100 accesses.
        2.  Example-2. Computer, turn on a NAT for by BeableBone connected via USB-OTG-Ethernet. 
        3.  Example-3. Computer, please backup that infinite project i am working on that remote server, here and now. 
        4.  Example-4. Computer, please visit all my servers and tell me if there is any systemd service not working well, do it now.
    2.  **(type-b)** A script can be just a program which does not use shell commands at all and it can also be not so short.
        1.  Example-1. The user "robot" receives all mails from the SolarLog machines reformat them in a decent way and deliver me and the maintenance guy all the messages in a bunch at 11:00 in the evening.  
*   **So finally, what is a script ?** A script is a program that is not compiled. When the machine runs it, it picks up the source code you wrote. It may then preprocess, bytecompile and so forth, but the point here is: the machine picks up the code you wrote by hand. There seems to be a large agreement about this, a C program is hardly called a script, even if it does tiny stuff. Java, as well. C++, same stuff. etc. 
*   **Where do we script ?** In general we script Unix like systems since most of the stuff we do there can be done writing and executing command lines (type-a). Therefore, most of the time, we would like just to pack these command lines together and give this bunch a memorable name. But we can script wherever (type-b).
*   **How do we do script in general ?** Since many times a script is just a sequence of Shell command lines it is natural to write the script in the same language of your shell, that is .e.g bash, sh, ksh etc. When the script start to become complex enough it might be more convenient to switch to a so called "scripting language", which should be a language who let us call decently shell commands but provide a better environment to describe the program logic, that is, to explain the computer what we want to do. Here comes: Perl, Ruby, Python, Tcl etc.
*   **We need a reference for comparison, I will use Python**. Python is not the greatest language to write a shell script because it was not borne to live in Unix and it does not have a super practical way to run shell command lines. On the other side, it is quite easy and a lot of people know a bit of it, so let's focus on Python.