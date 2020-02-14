### DllNotFoundException sharpdx_direct3d11_effects_x64.dll, even though it is in place
* Download DirectX from https://github.com/helix-toolkit/helix-toolkit/issues/257
* Unpack and install it

### Failed to update binding redirects for : Error HRESULT E_FAIL has been returned from a call to a COM component. During NuGet Update/Installation
* Unload PclWrapper (right-click on project)
* Do the installation / update with NuGet
* Reload PclWrapper

### "LNK1104 cannot open file 'libboost_zlib-vc141-mt-1_XX.lib'" in PclWrapper ("XX" stands for your boost version)
* Add the lib directory of 'libboost_zlib-vc141-mt-1_XX.lib' to PclWrapper -> Property Pages -> Linker -> General -> Additional Library Directories