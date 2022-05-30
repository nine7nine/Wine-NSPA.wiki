### Desktop Integration

![](https://github.com/nine7nine/Wine-NSPA/blob/main/examples/images/VST-As-Standalone-dock.png)

As discussed above, I like to have nice integration with my (Gnome) Desktop. My primary way of doing so is to setup my
Wine-NSPA Environment Variables system-wide / globally. Have a look here for more info;

* https://github.com/nine7nine/Wine-NSPA/wiki/Wine-NSPA:-Environment-Variables-&&-Feature-Setup

The next step is tailor some .desktop files and integrate them into my system. After customizing my applications' 
.desktop files, I move them into /usr/share/applications. At this point, they will now be seamlessly integrated into 
system menus or a Dock... Using my VST-as-Standalone method; you can get my VSTs running like normal desktop apps too. 

Check out some .desktop examples that I have in this repo, found here:

* https://github.com/nine7nine/Wine-NSPA/tree/main/examples/system

Specifically, have a look in the VST2/3-As-Standalone Folders. These are in use on my system and provide a nice seamless
experience, using VSTs as Standalone apps. You may also notice that for VSTs that I didn't have icons for; I simply 
created them myself. 

NOTE: Sometimes VST3's can have issues that the VST2 version of a plugin may not have. For example, I prefer to use 
Kushview Element as VST2-as-Standalone; the VST3 plugin has some stability + resize issues. (luckily though, the VST2 
plugin version can still load VST3 plugins itself).