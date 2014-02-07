Random notes as things pop up.

* If you get a crash at launch with a null pointer, you probably don't have the D3DCompiler_46_org.dll type files installed too.

* At launch, it can take a very long time to show anything, like 2 minutes. It is disassembling all the shaders during this time.  Use the caching mechanism with cache_shaders=1.