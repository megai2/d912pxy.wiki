
# System Requirements

**Minimum:**
1. **Windows 7 x64** with [the Platform update](https://www.microsoft.com/en-us/download/details.aspx?id=36805) or **Windows 10 x64** (update to the latest build) - No Windows 8 support folks
2. DirectX 12 capable GPU with at least feature level 11_0 support and shader model 5.1 support
3. 1GB VRAM
4. 6GB RAM
5. CPU with AVX support (since v2.0)

**Please note:** the minimum requirements listed above are just an estimate - it is not guaranteed that it will work with these specs.

**Recommended:**
1. Windows 10 x64 (update to the latest build)
2. DirectX 12 capable GPU with feature level 11_1 support
3. 4GB VRAM
4. 16GB RAM
5. CPU with AVX support (since v2.0)


Performance results are dependent on your hardware - do not expect significant performance increases if your system is already overloaded while using DX9!


# Installing

1. Disable all overlay software. [Compatible overlays](https://github.com/megai2/d912pxy/issues/38)
2. Delete all incompatible mods and mod files from the game's bin64 folder. Alternatively delete the entire bin64 folder (it will be recreated the next time you launch the game).
3. **Recommended:** Update your GPU drivers ([AMD](https://www.amd.com/en/support) | [NVIDIA](https://www.nvidia.com/Download/index.aspx)). 
4. **Recommended:** Update your Microsoft Visual C++ Redistributables [from here](https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads).
5. **Recommended:** Select "Windowed" or "Windowed Fullscreen" in the game's graphics settings.
6. **Recommended:** Disable Windows Defender (or whitelist d912pxy) due to false-triggers/intrusive checking/overprotection.
7. Download the latest release [from here](https://github.com/megai2/d912pxy/releases). Alternatively, install the [addon manager](https://github.com/fmmmlee/GW2-Addon-Manager), use it to download d912pxy, and skip to step 10.
8. Unpack it into the game folder, so that the unpacked d912pxy folder is in the game's root folder (next to the Gw2-64.exe file). 
    ```
    Guild Wars 2
     +-bin64\
     +-d912pxy\
     | Gw2-64.exe
    ```
8. Run the "install.exe" within the unpacked "d912pxy" folder (if "install.exe" is not present in the "d912pxy" folder after unpacking, check your Windows Defender activity). Windows Defender might block the execution of the installer. If so, click the "show more" label and another button will appear in the bottom right, which will allow you to proceed with the installation.
9. Use default installation parameters by pressing "Enter" continuously until the program exits or choose custom install to configure the installation according to your preferences.
10. You should see an overlay with usefull info ingame and "d912pxy/log.txt" file created after the game is run if installed correctly.
(Note: use Ctrl+Alt+N to toggle overlay visibility)
11. On clean/first install of tool you need to wait for shader compilation if you see black screen/long loading of objects.
12. Read info on [troubleshooting](https://github.com/megai2/d912pxy#troubleshooting) if you have problems.
13. Optional: Read additional information if you are installing this for Blade&Soul [here](https://github.com/megai2/d912pxy/wiki/Installing-for-Blade-&-Soul).
14. Optional: [Custom configure](https://github.com/megai2/d912pxy/wiki/Custom-configuration) d912pxy for your hardware and needs.

# Uninstalling

1. Run the "install.exe" within the "d912pxy" folder
2. Choose "Remove" by entering 2 during the fifth input prompt 
3. Manually delete the "d912pxy" folder afterwards to remove all remaining files entirely

# Updating

Follow install instructions or do a clean install (Uninstall->Install) if d912pxy is not working after an update.

# Working with "dx_debug=1"

The common problem with debug runtime is absence of "Graphics tools" on system that are removed somehow due to system updates.

To fix this, install "Graphics tools" on your own or follow a [manual](https://www.thewindowsclub.com/install-graphics-tools-in-windows-10).