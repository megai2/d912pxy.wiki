
# Requirements

**Minimal**:
1. Windows 10 ([about wine](https://github.com/megai2/d912pxy/issues/25))
2. DirectX 12 capable GPU with at least feature level 11_0 support and shader model 5.1 support
3. 1GB VRAM
4. 6GB system RAM

**Proper work on minimal hardware specifications is NOT GUARANTEED!**

**Recommended**:
1. Windows 10
2. DirectX 12 capable GPU with feature level 11_1 support
3. 4GB VRAM
4. 16GB system RAM


Performance results are dependant on your hardware.
*Do not expect huge performance benefits if your system is already in overload on plain DX9*


# Installing

0. If you installing for Blade and Soul -> read this https://github.com/megai2/d912pxy/wiki/Installing-for-Blade-&-Soul
1. Disable all overlay software. [Compatible overlays](https://github.com/megai2/d912pxy/issues/38)
2. Delete all incompatible mods and mod files from the game's bin64 folder. Alternatively delete the entire bin64 folder and it will be recreated the next time you launch the game.
3. Recommended: Select Windowed/Windowed fullscreen resolution in game graphics settings.
4. Recommended: Disable Windows Defender due to false-triggers/intrusive checking/overprotection. (or whitelist d912pxy)
5. Download the latest release [from here](https://github.com/megai2/d912pxy/releases).
6. Unpack it into the game folder, so that the unpacked d912pxy folder is in the game's root folder (next to Gw2-64.exe). 
7. Run the install.exe within the unpacked d912pxy folder (if you do not see install.exe after unpacking, check your Windows Defender activity). Windows Defender might block the execution of the installer. In that case click the "show more" label and another button will appear in the bottom right, which will allow you to run it anyways. 
8. Use default installation parameters by pressing "Enter" until the program exits or choose custom install according to your preferences.
9. You should see d912pxy/log.txt file created after game run if you installed it correctly.
10. Optional: [Custom configure](https://github.com/megai2/d912pxy/wiki/Custom-configuration) d912pxy for your hardware and needs 

# Uninstalling

1. Run the install.exe within the d912pxy folder
2. Choose "Remove" by entering 2 during the fifth input prompt 
3. Manually remove the d912pxy folder 

# Updating

Follow install instructions or do clean install(Unistall->Install) if d912pxy is not working after update.

# Working with "dx_debug=1"

The common problem with debug runtime is absence of "Graphics tools" on system, that are removed somehow on system updates.

To fix this, install "Graphics tools" on your own or follow [manual](https://www.thewindowsclub.com/install-graphics-tools-in-windows-10)
