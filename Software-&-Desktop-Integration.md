### Preface

Getting Wine, Proaudio apps and VSTs nicely integrated into your Desktop is important and can be a real PITA, if you
don't put thought into how to accomplish this. People use customized scripts, app developers are coming up with all sorts 
of tricks and tailoring solutions to solve all kinds of issues; related to ease-of-use and Desktop integration.

I cannot possibly cover all workflows and use-cases, but I can give a few tips from my own usage. I keep things fairly simple,
as I don't like a lot of complexity or hassles... First, lets cover some useful software;

### Software

* Jack Audio Connection Kit: https://jackaudio.org/

I've been using Jack2 for years and years. Yes, Pipewire also may be an option for some. But I do not use or 
test Wine-NSPA with Pipewire, due to lack luster performance and bugs that I hit. It may be the future of linuxaudio (and 
that's great), but at the moment; I personally recommend using Jack2. 

* WineASIO: https://github.com/wineasio/wineasio

ASIO driver for Wine. Personally, I don't use standalone applications in Wine-NSPA. However, sometimes, I may still need to 
launch one and having the WineASIO driver installed and available is a good thing. Why don't I use Standalone apps? recent 
versions of Wine are a bit finicky with them. There can be some issues with locking and also due to gcc's stack smashing 
detector; I've bumped into issues running multiple standalone proaudio applications. -- On top of this, you really want to 
be running Winelib applications, because threading is handled differently, in some cases.

* Yabridge: https://github.com/robbert-vdh/yabridge

The best winelib VST bridge/host, IMHO. Actively developed, maintained and Yabridge integrates well with DAWs and other 
applications. I highly recommend Yabridge; I use it to host my VSTs. 

* Carla: https://github.com/falkTX/Carla

Another Excellent Plugin Host. Personally, I don't use it for hosting Windows VSTs (at least not directly). My favorite
part of this application suite is `carla-single`; which allows hosting/launching a single plugin. In my workflow, I use 
`carla-single` to host yabridge'd plugins, as standalone apps. -- Something I refer to as "VST-as-Standalone". It works 
quite well for this purpose and provides excellent Desktop Integration.

note: I suggest building from the git branch, as well. 

* Kushview Element: https://kushview.net/ && https://github.com/kushview/Element

Kushview Element is a personal favorite of mine. I run the Windows version of Element in Wine; VST-as-Standalone style. 
This gives me a nice Sand-boxed VST host, where I can have flexible routing and connectivity, and I can also save/recall 
sessions and all of that jazz. Sometimes, it's advantageous to host VSTs in a Windows-based host. In particular, 
performance can be better and it can be helpful in keeping your VSTs isolated from your DAW.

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