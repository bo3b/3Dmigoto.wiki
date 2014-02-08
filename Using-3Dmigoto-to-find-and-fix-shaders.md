#####This is a work in progress, and there are probably better ways to use the tool.  It will also change as we figure out more and tune the tool for easier use. This is just to get started. This was tested using Bioshock Infinite.
There are a lot of options, this is a guide using the most obvious settings as found in the default download. This currently outputs the hlsl version of the shaders, instead of asm version, because asm version cannot be reassembled. This also outputs all of the shaders so they can be searched in ShaderCache.

1. Run the game once, clean, with no patching, no overrides.
1. Make sure the target game is already setup at preferred resolution. Changing resolutions can cause problems.
<br><br>
1. Use the latest version from the Releases page here, it is already tuned for hunting as opposed to playing.
1. Run game with 3Dmigoto installed.
1. With no caching it can take a couple of minutes to launch.

***

##### Check to be sure that it is working, by using the shader hunting mechanism.
* Launches will be slow because we are not using the caching. We aren't using caching because it can override .txt fixes and add confusion.
* Default input is with one XBox controller. You can change to a keyboard in the d3dx.ini file. 
* Right shoulder steps up through active Pixel Shaders. Left shoulder steps down.
* Right trigger steps up through active Vertex Shaders. Left trigger steps down.
* You should see a shader disappear, as they are skipped.
* If you see a target shader, press A to mark a Pixel Shader, and B to mark a Vertex Shader.
* Exit game.<br><br>

##### Fix the marked shader
* In the game executable directory find the d3d11_log.txt. Search in the log to find 'marked', and copy the shader hash number.
* Find the shader in question in the ShaderCache folder. Pasting hash into the Find box is easiest.
* Copy the version that ends with _replace.txt to the ShaderFixes folder. That version will now supersede the cache version.
* Edit the file to fix the shader. This is where you apply your superpower.
* Not a fix, but for a quick disable, you can set the output location to zero in a vertex shader. Like:`  o2 = 0;` Remember, this is HLSL not asm.
* Relaunch game.  Your shader should be automatically picked up from ShaderFixes.