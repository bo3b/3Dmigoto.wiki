###Game Fix Notes

1. Must delete the profile (320.49)  With the default, useless profile, it damages the image like nothing is being loaded.  An empty profile works fine.

1. Must use SLI.  ? Without SLI setup, I was getting haloing in SR3 and SR4, around stuff like furniture and the main character.  Seems unrelated to the main fix we make which is to stereoize all the textures, but maybe there are other shaders that only run in non-SLI.

1. Primary fix was done with auto-mode on migoto, where it auto-fixes any textures that need to be steroized as well.  This fixes some 1500 shaders.

1. Next significant fix is the lights.  Using Mike's example, I got a light working in the crib, where it shines on the wall.  

1. Moon/skybox are not quite clear yet, but best fix seems to be x += st.x * (-st.y).
