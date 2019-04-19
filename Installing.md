
# Requirements

**Minimal**:
1. Windows 10 ([about wine](https://github.com/megai2/d912pxy/issues/25))
2. DirectX 12 capable GPU with at least feature level 11_0 support and shader model 5.1 support
3. 1GB VRAM
4. 6GB system RAM

**Proper work on minimal hardware specifications is NOT GUARANTIED!**

**Recommended**:
1. Windows 10
2. DirectX 12 capable GPU with feature level 11_1 support
3. 4GB VRAM
4. 16GB system RAM


Performance results are dependant on your hardware.
*Do not expect huge performance benefits if your system is already in overload on plain DX9*


# Installing

1. Disable all overlay software. [Compatible overlays](https://github.com/megai2/d912pxy/issues/38)
2. Delete all incompatible mods and mod files from the game's bin64 folder. Alternatively delete the entire bin64 folder and it will be recreated the next time you launch the game.
3. Recommended: Select Windowed/Windowed fullscreen resolution in game graphics settings.
3.1. Recommended: Disable Windows Defender due to false-triggers/intrusive checking/overprotection. (or whitelist d912pxy)
4. Download the latest release [from here](https://github.com/megai2/d912pxy/releases).
5. Unpack it into the game folder, so that the unpacked d912pxy folder is in the game's root folder (next to Gw2-64.exe). 
6. Run the install.exe within the unpacked d912pxy folder (if you do not see install.exe after unpacking, check your Windows Defender activity). Windows Defender might block the execution of the installer. In that case click the "show more" label and another button will appear in the bottom right, which will allow you to run it anyways. 
7. Use default installation parameters by pressing "Enter" until the program exits or choose custom install according to your preferences.

# Uninstalling

1. Run the install.exe within the d912pxy folder
2. Choose "Remove" by entering 2 during the fifth input prompt 
3. Manually remove the d912pxy folder 

# Working with Debug build

The common problem with debug build is absence of "Graphics tools" on system, that are removed somehow on system updates.

To fix this, install "Graphics tools" on your own or follow [manual](https://www.thewindowsclub.com/install-graphics-tools-in-windows-10)
