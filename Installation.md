* Check for installation (all 64 bit)
** PCL 1.7.2 http://unanancyowen.com/?p=1255&lang=en
** EmguCV (> Version 3) https://sourceforge.net/projects/emgucv/
** TortoiseSVN

* Checkout from repository
** Link: svn://129.169.69.65/Gygax

* Add path variable
**"C:\Emgu\emgucv-windows-universal 3.0.0.2157\bin\x64\;C:\Program Files\OpenNI\Bin64;C:\Program Files\PCL 1.7.2\bin;C:\Program Files\PCL 1.7.2\3rdParty\FLANN\bin;C:\Program Files\PCL 1.7.2\3rdParty\VTK\bin;"

* Use cmake for setting up PCL properly
** Source code: [Gygax Project]/PclWrapper/PclWrapper
** Binaries: [Gygax Project]/PclWrapper
** Clear cmake cache
** Configure
** Generate

* Copy ifc engine files from NAS bos->Philipp->Gygax to debug folder

* HAVE FUN!


* Problems and fixes
** DllNotFoundException sharpdx_direct3d11_effects_x64.dll
*** https://github.com/helix-toolkit/helix-toolkit/issues/257
*** Download DirectX from the link
*** Unpack and install it
