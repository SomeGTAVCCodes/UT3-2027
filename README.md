# UT3-2027
** important stuff you need to know for UT3 2027
*  a push for UT3's 20th anniversary to be good. You should contribute.

** Downloads :: See Releases Section **

In Short:
* ut3 online 
* ut3 ps3 is back
* some new content & tools
* info & support for physx on modern hardware.
* the usual rants 

[rants] - These explain why you need to read, ummm everything! 
* People are using AI to build stuff, which is going to cause issues.
* I have just seen the first negtaive effects of this hit UT3.

[PhysX]:: Fixing the most recent PhysX blunder by people.
* 32bit support dropped from RTX 40 series. 
//...Now people are using AI to pass thru and make translations layers and it has caused a conflict.
** unfortunately YOU CAN'T ALL USE THE SAME FUCKING .DLL people, 
* note: being a good coder, or paying for AI will not create good content ever!, you need a fucking brain that understadns the fuckgin world you live in and the cosequences of random actions!

** IF using modern hardware 
** && IF you patch your exe directly:: 
**  you can use the physx Dinput8 hook on the github project called "pxvk-2.0.0" || (https://github.com/Peter0x44/pxvk)
** IF your using the CHC Dinput8.dll for online patch, then you cannot use the physx patch! 
** So you need to use another one: (https://github.com/Arecsu/shatter).

** **__BUT it is better to patch your exe directly, and not use the dll hack.__**
* See below or use the included patched exe in UT3Tools.

* Shatter is written for mirrors edge:
* But mirrors edge binaries are compatible with UT3 
* https://github.com/Arecsu/shatter

[instructions]
* Take the PhysXCore.dll from M'Edge, and use that for UT3 
* Then use the Shatter physxloader.dll + uini, although the ini does nothing.
* // ...if should be ok, but i do not have modern hardware to test on


[Online]:: Fixing the online patch blunders by people.
* 1st you should ** Patch your exe directly. 
* I fucking warned you in 2024 DO NOT USE CHC's .dll method.
* ...OR ...
* patch it in memory on-the-fly using the UT3 Tools app, thus not requiring a dll, nor any edits to the exe.
* 2nd understand that this is not a server patch, because apparently CHC couldn't be bothered and neither can i, you will have to patch your server exe manually - see below!.

* // sigh:-
* // .. so first you lose your server and noone can be bothered to tell you how to fix it.
* // ... Now you lost PhysX so your usign ai to do stuff for you that breaks other stuff.
* // ... && Now you have a conflict with physx which means you cannto play online, as a result of AI nonsense and ignorance in genral, congratulations.
* Luckily, you can steal the info and fixes you need from here, for your websites and servers to profit from whilst completely ignoring the fact that i am the one yet again doing this

* You can see this new UT3 tools including "open spy patcher" app by TKBS here:
* https://www.youtube.com/watch?v=tSCYLLEid8A
* and here
* https://www.youtube.com/watch?v=e_WYucfI0gY

* You can do it yourself like this:
* You only need to know 3 important things
1. IF you already PATCHED  exe when EPIC took the servers, You need to UNDO that change/ overwrite it again
2. The so called garbled protocol thingy has never occured for me EVER, if this is happening, you probably fucked something else up
3. These are just string edits which shoudl be publcily available, nto locked behind soem stupid thing

** do this ** 
* Note: these are  Game 2.1 exe addresses, NOT the Dedicated Server exe addresses.
1. Offset: 0192AE70 (17 bytes) -> gpsp.openspy.net
2. Offset: 0192A738 (17 bytes) -> gpcm.openspy.net
3. Offset: 01927DB8 (25 bytes) -> %s.available.openspy.net
4. Offset: 0192E18C (20 bytes) -> %s.ms%d.openspy.net
5. Offset: 0173D338 (64 bytes) -> http://%s.sake.openspy.net/SakeStorageServer/StorageServer.asmx
6. Offset: 01927CA0 (64 bytes) -> http://%s.sake.openspy.net/SakeStorageServer/StorageServer.asmx
7. Offset: 0173D3E8 (77 bytes) -> http://%s.comp.pubsvs.openspy.net/CompetitionService/CompetitionService.asmx
8. Offset: 01927AD0 (77 bytes) -> http://%s.comp.pubsvs.openspy.net/CompetitionService/CompetitionService.asmx
9. Offset: 01929634 (22 bytes) -> %s.master.openspy.net
10. Offset: 01927E90 (38 bytes) -> http://openspy.net
11. Offset: 01927E28 (42 bytes) -> http://openspy.net
12. Offset: 01927F08 (42 bytes) -> http://openspy.net
13. Offset: 01927380 (64 bytes) -> http://%s.auth.pubsvs.openspy.net/AuthService/AuthService.asmx
14. Offset: 01747550 (257 bytes) -> afb5818995b3708d0656a5bdd20760aee76537907625f6d23f40bf17029e56808d36966c0804e1d797e310fedd8c06e6c4121d963863d765811fc9baeb2315c9a6eaeb125fad694d9ea4d4a928f223d9f4514533f18a5432dd0435c5c6ac8e276cf29489cb5ac880f16b0d7832ee927d4e27d622d6a450cd1560d7fa882c6c13

** same thing we did with epic servers
** Open UT3.exe in Hex Editor of choice and replace:
*	Query Error: ...xáÒ.%s.ms%d.gamespy.com.
* with orignally this 
*	Query Error: ...xáÒ.u3.epicgames.com....
* which is now this 
*	Query Error: ...xáÒ.gpcm.openspy.net.....\
*	or whaetevr the fuck it shoudl be

[gpcm fix]
* change 
*	"u3.epicgames.com"
* to 
*	"gpcm.openspy.net"
* Result:: Connection accepted.....Parse Error.....Parse Error.....Parse Error.....Parse Error.....gpcm.openspy.net.


* If your stuck you have several options;-
1. use the binary difference patch method i released a million years ago
2. use the pre-patched exe i have provided 
3. patch the exe directly yourself. - again if you can't do it with the instructions, then compare exe's with one that is done and learn how to do  it yourself.
4. use the UT3 Tools provided by TKBS to patch your exe in memory, preserving your original exe.

* DO NOT DO THIS:: 
1. DO NOT use the chc patch dll at your own risk, for no real benefit, and lpontetnailyl lose physx support in the future if you do not have 32bit physx supporting hardware.
2. DO NOT use the bullshit AI, GOOGLE AND STEAM files which provide you with an outdated and hacked / cracked exe /
