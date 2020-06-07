## Outline
  Do not ask game support about these crashes!
  
  If your game crashes without d912pxy don't ask about this here because d912pxy does zero modification to the game data.
  
  Make sure that the game runs without d912pxy!

  Next read this one page fully **from start to the end**, _do not waste yours and mine time_.

## General troubleshooting

  Look again at [Installing](https://github.com/megai2/d912pxy/wiki/Installing) . Do you meet specified requirements?
  
  Update your driver and directx9.
  
  (nvidia driver https://www.nvidia.com/Download/index.aspx)

  (amd driver https://www.amd.com/support)

  (link to dx9 https://www.microsoft.com/en-us/download/details.aspx?id=34429)

  If you see something related to missing DLL file, or DLL can't be loaded, also try to install MSVC redistributable 
 
  (link to vc redist https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads)

  Be sure you are on latest release of d912pxy and that install is clean (delete d912pxy folder and install it again).

  Check that you have write access in game directory or run game as admin to bypass that.

## 3-rd party programms influence

  If you use some other overlay/addon/tool that hooks graphics API, please, try to run d912pxy without it first. **If crash occurs only with overlay/addon/tool, please add this info to your report!**

  List of programms that can cause problems:

```
MSI Afterburner
Riva Tuner Statistics Server
Logitech® GamePanel™ LCD 
Nahimic audio drivers/tools
Razer Synapse/other Razer tools
OBS/Other video grabbing programs
Asus GPU Tweak
Intrusive antiviruses
Windows DVR/Windows GameBar
Discord/TeamSpeak/Mumble overlay
Hamachi
ArcDPS
```
  If you not sure about some programm: disable it for a test.

## TDR problems

  If you have error message in log.txt that says 

```
[ error ] GPU command list | GPU cl execution took X ms time! Probably TDR crash 
```
  You need to adjust TdrDelay value in your registry to something like 10 instead of default 2
 [Read about this](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/tdr-registry-keys) or just use d912pxy/tdr_delay_10.reg (keep in mind that to restore default TdrDelay you need to run d912pxy/tdr_delay_default.reg)

## Actual crash

  If nothing above helped, **reboot your PC.**

  Then, if you are still crashing, make sure that config option enable_veh is set to 1, try to reproduce your problem and
post it [here](https://github.com/megai2/d912pxy/issues/) with 
  
    1. Log file form P7logs or d912pxy/log.txt
    2. Crash.dmp and d912pxy/crash.txt if you have it (d912pxy_crash.txt contains your Windows 'UserName', consider finding/replacing it prior to upload)
    3. Way to reproduce crash
    
  If you are asked to run debug version do this
 
   **0. Debug version writes ton of data, do not run it for a long time!**
   1. Install Release_d by installer (Use standart release? N => 3)
   2. Run the game and reproduce the error
   3. Send the log file or/and Crash.dmp to github