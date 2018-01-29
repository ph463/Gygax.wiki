### DllNotFoundException sharpdx_direct3d11_effects_x64.dll, even though it is in place
* Download DirectX from https://github.com/helix-toolkit/helix-toolkit/issues/257
* Unpack and install it

### Failed to update binding redirects for : Error HRESULT E_FAIL has been returned from a call to a COM component. During NuGet Update/Installation
* Unload PclWrapper (right-click on project)
* Do the installation / update with NuGet
* Reload PclWrapper