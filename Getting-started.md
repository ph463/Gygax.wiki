
***
### Check before installation (all 64 bit)
* PCL 1.8.1 http://unanancyowen.com/?p=1255&lang=en (for beginners: all-in-one installer recommended)
* EmguCV (> Version 3) https://sourceforge.net/projects/emgucv/
* CMake https://cmake.org/

### Checkout repository
** Link: https://github.com/ph463/Gygax

### Check if these folders are included in the Path variable (can vary depending on your installation). **This is a very important step. Make sure they are added as they appear on your computer. Do not delete what is already in the Path variable!**

* "C:\Emgu\emgucv-windows-universal 3.1.0.2282\bin\x64;"
* "C:\Program Files\OpenNI2\Redist;"
* "C:\Program Files\PCL 1.8.0\bin;"
* "C:\Program Files\PCL 1.8.0\3rdParty\FLANN\bin;"
* "C:\Program Files\PCL 1.8.0\3rdParty\VTK\bin;"


### Use cmake for setting up PCL
* Source code: [Gygax Project]/PclWrapper/PclWrapper
* Binaries: [Gygax Project]/PclWrapper
* Clear cmake cache
* Configure
* Generate

### Copy ifc engine files to debug folder

### Make sure all packages are downloaded using the Visual Studio Nuget Package Manager

### The PCL wrapper has to be built before the Gygax Visu can be started.
* In the solution explorer, right-click on PclWrapper->Build