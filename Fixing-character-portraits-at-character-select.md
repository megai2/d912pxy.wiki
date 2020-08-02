## July 28th 2020 game update has broken character portraits across the entire game while using d912pxy, awaiting fix for depth buffer from ArenaNet

Open the config.ini file found in your d912pxy folder. The file gets generated automatically after starting the game for the first time with the addon installed.

Under the [sdb] section change the following lines to match with the text bellow
```
[sdb]
keep_pairs=1
load_pso_cache=1
save_pso_cache=1
```
Start the game and wait at the character select screen. Click on each character profile image and wait for each of your characters to fully render. Do not load into the game beyond the character select.

Once you have done the step above close the game and change the lines under the [sdb] section to match with the following ones
```
[sdb]
keep_pairs=1
load_pso_cache=1
save_pso_cache=0
```
Start the game, if character portraits still don't work repeat the steps above. 

NOTE: Changing graphic settings and/or the aspect of your characters will most likely break the character portraits again, just redo the steps above