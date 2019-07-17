Update or install stable GPU drivers first! 

  1. Set"enable_profiling=1" in config
  2. Run the game and reproduce the visual error
  3. Exit the game and clear shader cache by installer (Choose an action => 3, N, N)
  4. Set"enable_profiling=0" in config
  5. Run the game again and wait for the shaders to recompile (this will take 3-15 minutes depending on situation / hardware)
  6. If the error is not fixed post your issue [here](https://github.com/megai2/d912pxy/issues/15) with a description on how to reproduce the visual error(including in-game graphics settings), what to be expected originally with and a pair of screenshots(dx9 vs dx12). Also add d912pxy log.txt from run with that error reproduced to report.