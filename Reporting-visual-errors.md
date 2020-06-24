Update or install stable GPU drivers first! 

  1. Set"enable_profiling=1" in config, delete d912pxy/pck/latest.pck
  2. Run the game and reproduce the visual error
  3. Exit the game, rename d912pxy/pck/latest.pck to d912pxy/pck/0_profiles_YYYYMMDD.pck
  4. Set"enable_profiling=0" in config
  5. Run the game again and wait for the shaders to recompile (this will take 3-15 minutes depending on situation / hardware)
  6. If the error is not fixed post your issue [here](https://github.com/megai2/d912pxy/issues/) with a description on how to reproduce the visual error(including in-game graphics settings), what to be expected originally with and a pair of screenshots(dx9 vs dx12). Also add d912pxy log.txt from run with that error reproduced to report.