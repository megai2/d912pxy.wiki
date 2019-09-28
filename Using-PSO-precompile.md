Step 1.

Install d912pxy, run game, make sure all works fine.

Step 2.

Find and open d912pxy/config.ini, the config file.

Step 3.

Find **[sdb]** section in config file and set **use_pso_precompile** and **use_pso_key_cache config** values to 3
Save that changes to disk.

Step 4.

Run game, visit areas that you want to load-in without any delas/pop-ins/waits.
Or just run game for some period, like 3-4 hours.

If your game is not starting after that or bugged out, delete pck/latest.pck and start over, but visit less areas, as there is some sort of limit for PSO precompile amount.

Step 5.

Open config file again, set **use_pso_precompile** value to 2 and **use_pso_key_cache config** value to 1
Save that changes to disk.

Step 6.

Now, some shaders(that you saw on screen running game on step 4) will load on game starup,
cutting out pop-ins/delays/waits and increasing startup time & overall RAM/VRAM usage.

Again: If your game is not starting after that or bugged out, delete pck/latest.pck and start over, but visit less areas, as there is some sort of limit for PSO precompile amount.




