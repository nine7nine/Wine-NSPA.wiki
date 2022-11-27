## Software Suggestions

![](https://github.com/nine7nine/Wine-NSPA/blob/main/examples/images/ace_knobs-banner.png)

### Jack Audio Connection Kit: 

https://jackaudio.org/

I've been using Jack2 for years and years. Yes, Pipewire also may be an option for some. But I do not use or 
test Wine-NSPA with Pipewire (at all), due to lack luster performance and bugs that I hit using it. It may be the future 
of linuxaudio (and that's really great), but at the moment; I personally recommend using Jack2. 

### Yabridge: 

https://github.com/robbert-vdh/yabridge

Currently, Yabridge is by far _the_ best winelib VST bridge/host for linux, IMHO. It's ctively developed, maintained and 
Yabridge integrates very well with DAWs and other applications. I highly recommend Yabridge; I use it to host my VSTs.  

### Carla:

https://github.com/falkTX/Carla

Another Excellent Plugin Host. Personally, I don't use it for hosting Windows VSTs (at least, not directly). My favorite
part of this application suite is `carla-single`; which allows hosting/launching a single plugin. In my workflow, I use 
`carla-single` to host yabridge'd plugins, as standalone apps. -- Something I refer to as "VST-as-Standalone". It works 
quite well for this purpose and provides excellent Desktop Integration.

note: I suggest building from the git branch, as well. 

### Kushview Element:

https://kushview.net/ && https://github.com/kushview/Element

Kushview Element is a personal favorite of mine. I run the Windows version of Element in Wine; VST-as-Standalone style. 
This gives me a nice Sand-boxed VST host, where I can have flexible routing and connectivity, and I can also save/recall 
sessions and all of that jazz. Sometimes, it's advantageous to host VSTs in a Windows-based host. In particular, 
performance can be better and it can be helpful in keeping your VSTs isolated from your DAW.

### Non/New Session Manager

https://github.com/jackaudio/new-session-manager

NSM is super handy for managing applications / sessions in Jack (or Pipewire). Personally, I hate the new frontend for NSM, and vastly prefer the old FLTK interface. Luckily, it is still provided ;-) I'd say checkout Agordejo (the new frontend), as that's recommended, but if you prefer some simplicity -> nsm-legacy-gui is still available.

### WineASIO: 

https://github.com/wineasio/wineasio

Personally, I tend to avoid standalone applications (.exe) in Wine-NSPA. However, sometimes, I may still need to 
launch one and having the WineASIO driver installed and available is still a good thing. 

Why don't I use or recommend using Standalone Windows apps? 

Recent versions of Wine are a bit finicky with them. There can be some issues with locking/blocking and also due to gcc's 
stack smashing detector; I've bumped into issues running multiple standalone proaudio applications, with WineASIO. -- On 
top of this, you really want to be running Winelib applications, because threading is handled differently (--> read properly!).


### VSTs?:

I'm not going to give a list of recommendations for VST plugins; there are simply too many out there to list.

But if you are curious; I mostly use Native Instruments Komplete 13, (AAS) Applied Acoustics Systems and U-he plugins. 
These are my go-to plugins and cover almost of my needs.