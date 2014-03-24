Updated 3-23-14

### Arma 3

Richie72 reports tested with 0.53, loads and runs. <br>
Generates errors in HLSL shaders, so not usable at present.<br>
Loads: Yes <br>
No Crash: Yes <br>
Hunting: No <br>

### Anno 2070

Not working, crashes at launch while calling a missing routine in DX11.<br>
Still crashes with 0.54. <br>
Loads: Yes <br>
No Crash: No <br>
Hunting: Unk <br>

### Assassins Creed 3

Working. Playable. Shader exceptions are all fixed, so _all_ shaders are available.<br>
When marking shaders during hunting, the shader will flicker instead of be skipped. <br>
Possibly fixable with 0.54 or above. <br>
Some warnings in HLSL code, and an Assert crash at level loading. <br>
Loads: Yes <br>
No Crash: Yes <br>
Hunting: Yes <br>

### Assassins Creed 4

Flugan reports it's now working with bug fix past 0.54. Runs but crashes sometimes. <br>
Loads: Yes <br>
No Crash: No <br>
Hunting: Unk <br>

### AvP

Flugan reports it crashes at launch with 0.54. <br>
Loads: Yes <br>
No Crash: No <br>
Hunting: No <br>

### Bioshock Infinite

Mostly working, certainly playable. <br>
Some reports of broken shadows in different configurations. <br>
Some reports of crashing with SwapChain error, possibly aspect ratio related. <br>
Autofixes of 2500 shaders, manual fixes of 22 shaders. <br>
Loads: Yes <br>
No Crash: Yes <br>
Hunting: Yes <br>

### Deus Ex:Human Revolution

Working and playable. <br>
Disable built in 3D render, and set `automatic_mode=1` in d3dx.ini to force 3D Vision on. <br>
Marking and hunting shaders is working.
Check with mike_ar69 who started a dx9 fix. <br>
Loads: Yes <br>
No Crash: Yes <br>
Hunting: Yes <br>

### Saint's Row the Third

Mostly working. Runs without crashing. Decompiles shaders without exceptions. <br>
Looks even worse than usual.<br>
Loads: Yes <br>
No Crash: Yes <br>
Hunting: Unk <br>

### Saint's Row the Fourth

Pirateguybrush reports that it is working within the game, without crashes. <br>
Shader hunting is working.  Game is missing a lot of shaders and is not playable. <br>
Loads: Yes <br>
No Crash: Yes <br>
Hunting: Yes <br>

### Sleeping Dogs

Working, and playable. <br>
Disable built in 3D render, and set `automatic_mode=1` in d3dx.ini to force 3D Vision on. <br>
Unlocks convergence and separation.  Will need fixes. <br>
Loads: Yes <br>
No Crash: Yes <br>
Hunting: Unk <br>

### Splinter Cell Blacklist

Mike_ar69 reports that it gets Assert boxes, and thus won't run. <br>
Is attaching, and debug log has numerous shaders dumped, but not presently usable. <br>
Loads: Yes <br>
No Crash: No <br>
Hunting: No <br>

### Strider

eqzitara reports that it won't dump/show shaders. <br>
Loads: Yes <br>
No Crash: Yes <br>
Hunting: No <br>

### Thief 4

Volnaiska tested 0.53 and logs indicate it does not appear to load the d3d11.dll.<br>
Loads: No <br>
No Crash: No <br>
Hunting: No <br>

### Titanfall

Flugan reports that the experimental x64 wrapper actually runs here and dumps shaders. <br>
But the hunting shaders is not working, so we can't yet track down crosshair.<br>
Loads: Yes <br>
No Crash: Yes <br>
Hunting: No <br>

<br>
