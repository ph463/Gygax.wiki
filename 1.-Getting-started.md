
***
### Check before installation (all 64 bit)
* PCL 1.7.2 http://unanancyowen.com/?p=1255&lang=en
* EmguCV (> Version 3) https://sourceforge.net/projects/emgucv/
* CMake https://cmake.org/

### Checkout repository
** Link: https://github.com/ph463/Gygax

### Check if these folders are included in path variable (can vary depending on your installation)
* "C:\Emgu\emgucv-windows-universal 3.0.0.2157\bin\x64\;"
* "C:\Program Files\OpenNI\Bin64;"
* "C:\Program Files\PCL 1.7.2\bin;"
* "C:\Program Files\PCL 1.7.2\3rdParty\FLANN\bin;"
* "C:\Program Files\PCL 1.7.2\3rdParty\VTK\bin;"

### Use cmake for setting up PCL
* Source code: [Gygax Project]/PclWrapper/PclWrapper
* Binaries: [Gygax Project]/PclWrapper
* Clear cmake cache
* Configure
* Generate

### Copy ifc engine files to debug folder


### Make sure all packages are downloaded using the Visual Studio Nuget Package Manager

### The PCL wrapper has to be built before the Gygax Visu can be started.
* In the solution expolrer, right-click on PclWrapper->Build