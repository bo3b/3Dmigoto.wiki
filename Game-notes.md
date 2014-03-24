### Assassins Creed 3

Working. Playable. Shader exceptions are all fixed, so _all_ shaders are available.<br>
When marking shaders during hunting, the shader will flicker instead of be skipped. <br>
Possibly fixable with 0.54 or above. <br>
Some warnings in HLSL code, and an Assert crash at level loading.

### Deus Ex:Human Revolution

Working and playable. <br>
Disable built in 3D render, and set `automatic_mode=1` in d3dx.ini to force 3D Vision on. <br>
Marking and hunting shaders is working.
Check with mike_ar69 who started a dx9 fix.

### Sleeping Dogs

Working, and playable. <br>
Disable built in 3D render, and set `automatic_mode=1` in d3dx.ini to force 3D Vision on. <br>
Unlocks convergence and separation.  Will need fixes.

### Bioshock Infinite

Mostly working, certainly playable. <br>
Some reports of broken shadows in different configurations. <br>
Some reports of crashing with SwapChain error, possibly aspect ratio related. <br>
Autofixes of 2500 shaders, manual fixes of 22 shaders. <br>

### Saint's Row the Third

Mostly working. Runs without crashing. Decompiles shaders without exceptions. <br>
Looks even worse than usual.<br>

### Saint's Row the Fourth

Pirateguybrush reports that it is working within the game, without crashes. <br>
Shader hunting is working.  Game is missing a lot of shaders and is not playable. <br>

### Anno 2070

Not working, crashes at launch while calling a missing routine in DX11.<br>
Still crashes with 0.54.

### Assassins Creed 4

Now working with bug fix past 0.54. Runs without crashing. <br>

### Thief 4

Volnaiska tested 0.53 and logs indicate it does not appear to load the d3d11.dll.<br>

### Arma 3

Tested with 0.53, loads and runs. <br>
Generates errors in HLSL shaders, so not usable at present.<br>

### AvP

Flugan reports it crashes at launch with 0.54. <br>

### Splinter Cell Blacklist

Mike reports that it gets Assert boxes, and thus won't run. <br>
Is attaching, and debug log has numerous shaders dumped, but not presently usable. <br>