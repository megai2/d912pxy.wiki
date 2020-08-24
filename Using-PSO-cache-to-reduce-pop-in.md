Install d912pxy and start the game to make sure everything works correctly.

Open the config.ini file found in your d912pxy folder. The file gets generated automatically after starting the game for the first time with the addon installed.

Under the [sdb] section change the following lines to match with the text bellow
```
[sdb]
keep_pairs=1
load_pso_cache=1
save_pso_cache=1
```
Start the game and visit areas that you want to load-in without having any pop-in/delays or just play the game normally for 3-4 hours.

Once you have done the step above close the game and change the lines under the [sdb] section to match with the following ones
```
[sdb]
keep_pairs=1
load_pso_cache=1
save_pso_cache=0
```

### Doing the steps above will increase startup time & overall RAM/VRAM usage.

NOTE: Changing graphic settings will most likely break things again, either revert the settings back to the ones you used when saving the PSO cache or just redo the steps above(preferably after deleting the latest.pck file).

If your game is not starting after that or it bugs out, delete the latest.pck file found in your d912pxy\pck\ folder and start over, but visit fewer areas.








