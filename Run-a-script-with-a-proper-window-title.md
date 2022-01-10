**CAVEAT**. This recipe has been cooked only in Linux.

**Problem**. You made a little (or big) Cuis program and you want to run it as a standalone application, just one thing is wrong, the X Windows title must contain your application name. How do we do it ? 

**Solution**. See the discussion [here](https://github.com/OpenSmalltalk/opensmalltalk-vm/issues/605#ref-commit-3401617) if you wish. The recipe is 

```
$> sqcogspur64linuxht/squeak -vm-display-X11 -title 'Test title'
./Cuis-Smalltalk-Dev/RenameFileAppImage.image
```