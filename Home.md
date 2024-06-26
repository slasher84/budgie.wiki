This is very much a work in progress.

## FAQ

### **Do I need to use Budgie all the time?**

Budgie is a mod and will now run everytime you run DCS, however it only affects the Mudhen. Performance detriment should be minimal.

### **Is Budgie Using DLL Injection?**

No, this approach was abandoned pretty much as the first Steam user appeared, if you start DCS and see the Budgie Icon there is no DLL Injection taking place. Budgie was only initially intended to be released to a few people on standalone (friends of mine and for my own use), I’ve reluctantly offered it for public release and I determined rather than attempting to implement DLL Injection with Steam Edition, the mod approach seemed a better fit.

### **Is Source Code going to be released?**

It’s under consideration, if an official fix arrives it will likely happen immediately. If you’re not comfortable using Budgie - don’t.

### **How Does Budgie work?**

It uses Microsoft Detours to redirect calls to the date/time function called by the Mudhen through Budgie, it checks the stack, if it sees Mudhen it gives the wrong date in response to make the radar work. Everything else gets the correct system date/time. As proof, check the Date and Time in the bottom right of the Mission Editor.

### **Does this pass Integrity Check for DCS Multiplayer?**

Budgie makes no permanent modifications to DCS World or its components including scripts, binaries or any assets. There have been no reports of the fix being blocked for integrity check. I have tested it on my own dedicated server with IC enforced and other people have joined popular MP servers with Budgie active with no issues. Budgie and TimeFix are not cheats and offer no advantage, they merely restore functionality that was disabled due to an apparent software bug on the 13th of June 2024.