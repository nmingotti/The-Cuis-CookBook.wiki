**Problem** He want to get a page from the Web and maybe run some task with its data content.

**Solution**. Examaple-1. Get Google Web page content as a string. 
```smalltalk
Feature require: 'WebClient'. 
(WebClient httpGet:'http://www.google.com') content. 
"=> '<!doctype html><html itemscope="" itemtype="http://schema.org/WebPage" lang="it">
<head><meta content="text/html; charset=UTF-8" http-equiv="Content-Type">
<meta content="/images/branding/googleg/1x/googleg_standard_color_128dp.png" itemprop="image">
<title>Google</title><script ... " 
```

-------
NM on 15-Aug-2021. Tested in Cuis5.0-4738.image.