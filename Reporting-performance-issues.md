  1. Check that you not hit VRAM or RAM limits. If you hit it, do not report anything about performance.

     1.2. Check that your GPU works in high-power mode, there is reports on odd behaivour for some GPU's. 

     Use special programs/driver settings to force high-power behaivour.

     Or workaround this by running any program on background that GPU recognizes for high-power behaivour.

  2. Test performance only on clean d912pxy, without any chainload / overlay. I can't take care about other code.
  3. Check original DX9 first! If original setup have unnatural drop of performance in your suggested scanario, it may be dependent on game engine, not DX9 or DX12.
  4. **Be shure that there is nothing on your system eating your own precious computational power.** 
  
     4.1. Antiviruses - mostly working on a realtime, they eat ton of performance. 

     Solution: turn them off when you testing performance  
  
     4.2. Windows 10 bloatware - updates,updates of updates, installer of updates, installer of modules that install modules installing updates, collectors, inner background tasks, faulty self restarting apps that generates reports and all other things.
     Solution: Wait for a "quiet" time on your system or optimize it either by hand or by some tools.
  
     4.3. Other programs in background - commonly there is something running, like web browser. 

     Solution: turn this programms off when you testing performance.
  
  5. **Be shure that your hardware is healthy**
  
     5.1. Cooling systems are clean and effective.

     5.2. HDD/SSD are working without hitches.
  
     5.3. No other hardware related issues.
  
  6. Install Release_pp by installer (Use standart release? N => 2)
  7. Run game, try to repeat performance drop 2-3 times, better with a time markers from game start.
  8. Exit game properly, with no crash.
  9. Report [here](https://github.com/megai2/d912pxy/issues/67) with a logfile from P7logs and performance_graph.png from game root folder.