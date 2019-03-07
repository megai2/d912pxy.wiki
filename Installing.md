
# Requirements

**Minimal**:
1. Windows 10 ([about wine](https://github.com/megai2/d912pxy/issues/25))
2. DirectX12 capable GPU with at least feature level 11_0 support and shader model 5.1 support
3. 1Gb VRAM
4. 6Gb system RAM

**Proper work on minimal hardware specifications is NOT GUARANTIED!**

**Recommended**:
1. Windows 10
2. DirectX12 capable GPU with feature level 11_1 support
3. 4Gb VRAM
4. 16Gb system RAM


Performance results are depend on your hardware.
*Do not expect huge performance benefit if your system is in overload on plain DX9*


# Installing

1. Disable all overlay software. [Compatible overlays](https://github.com/megai2/d912pxy/issues/38)
2. Delete all not compatible mods and mod files from game bin64 folder or delete whole bin64 folder to redownload it on startup.
3. Recommended: Select Windowed/Windowed fullscreen resolution in game graphics settings.
4. Download latest release [from here](https://github.com/megai2/d912pxy/releases).
5. Unpack it into the game folder, so d912pxy folder is in game root folder. (Next to Gw2-64.exe)
6. Run d912pxy/install.exe (if you not see install.exe after unpacking, ask your windows defender about this)
7. Use default install by pressing "Enter" till programm exits or choose custom install according to programm output.

# Uninstalling

1. Run d912pxy/install.exe
2. Choose remove by entering 2
3. Remove d912pxy folder

# Working with Debug build

The common problem with debug build is absence of "Graphics tools" on system, that are removed somehow on system updates.

To fix this, install "Graphics tools" on your own or follow [manual](https://www.thewindowsclub.com/install-graphics-tools-in-windows-10)
