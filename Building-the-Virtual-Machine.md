
## Before you start
* **ATTENTION**, If you have issues building the VM, in general, you should ask help in the VM mailing list! 
* You should read, also a fast read, this document, just to have an idea. [Opensmalltalk README](https://github.com/OpenSmalltalk/opensmalltalk-vm/blob/Cog/README.md)
* The procedure to build the VM depends on several factors as the hardware you are running on, the operating system, and
  last but not least the kind of VM you want to build (if this is not clear start from the first dot and do the readings).

# Case-1. Linux 

## Case-1-1. Linux Intel 64bit, Smalltalk Cog Supr 64
* Tested working on Debian 11 on 31-Oct-2021. Cloned latest VM and Cuis. 
* You may want to read this, [HowToBuild](https://github.com/OpenSmalltalk/opensmalltalk-vm/blob/Cog/building/linux64x64/HowToBuild)
* The naked procedure I used is this one, but you may need to install libraries in your system
```bash
$> cd /home/p/prog/cuis-project
$> git clone https://github.com/OpenSmalltalk/opensmalltalk-vm.git
$> cd opensmalltalk-vm
# . to run the first time the repository is cloned
$> ./scripts/updateSCCSVersions 
# . choosing this directory determines the kind of VM you will be building
$> cd build/linux64x64/squeak.cog.spur/build
# . take a look at the list of plugins that will be built 
$> less plugins.int
$> less plugins.ext
# . supposing you have all the required libraries for compiling this 
#   should build your vm and modules. 
$> ./mvm
# . if you didn't modify the mvm script your built vm will be here: 
#   cuis-project/opensmalltalk-vm/products/sqcogspur64linuxht/
# . try to run an image with your latest build vm
$> cd /home/p/prog/cuis-project
$> ./opensmalltalk-vm/products/sqcogspur64linuxht/squeak Cuis-Smalltalk-Dev/Cuis5.0-4928.image
```

## Case-2. Mac OS

## Case-3. Windows 

## Case-4. OpenBSD
### Case-4-1. OpenBSD Intel 64bit, Smalltalk Cog Supr 64
* Up to now i failed 
* Tested in OpenBSD 7.0
* It is necessary to install `bash` or rewrite the scripts that use it
```bash
root $> pkg_add bash
```
* The procedure **could** be the same listed in 'Linux Intel 64bit, Smalltalk Cog Supr 64' because
in the **mvm** script there is a special case just for `OpenBSD`.
* **mvm** runs end exits with error code zero
* **PROBLEM**. I get this error message when I try to run the VM with an image
```
Could not allocate JIT memory: not supported
```








