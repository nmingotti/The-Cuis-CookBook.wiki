* Running Cuis on ARM (BeagleBone, RPi etc.) isn't any different that on your pc, but there are a few details to know.

* **ATTENTION**. This information is valid on 19-Oct-2021. Things should change in better in the next months.

* The only two things you need to know are:

1. You must use a 32 bit image, like this, for example:
```
./sqcogspur32linuxhtRPi/squeak Cuis-Smalltalk-Dev/Cuis5.0-4834-32.image
``` 
  2. You would rightfully try to use as VM **squeak.cog.spur_linux32ARMv6_202003021730.tar.gz**, but this
    is broken unfortunately. I had success using the **latest build**, [here](https://github.com/OpenSmalltalk/opensmalltalk-vm/releases/download/latest-build/squeak.cog.spur_linux32ARMv6.tar.gz).

* Here is a runnability proof:

<img src="https://euriscom.it/data/cuis-cookbook/cuis-running-in-BBB.png" width=80%>




----------------------
Dr. Nicola Mingotti wrote this on 19-Oct-2021. 
