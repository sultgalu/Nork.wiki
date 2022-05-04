Welcome to the Nork wiki!

# Deferred Pipeline
Light calculations are usually the most expensive part of rendering a scene. They use complex vector operations and are implemented in the fragment shader, which runs per pixel.

The default way to render Meshes is to use a single shader program, and render the whole object with one draw call. This is called **forward rendering**.
The fragment shader runs on every pixel, and those pixels can be overriden by any of the next draws calls, for example if the next object is in front of the previous one (relative to the camera). In that case the depth test succeeds and the pixel is overriden by the new one.
 
If we have 10 fully opaque objects lined up in front of each other, the worst case scenario is that we draw them starting from the farthest one, and finish with the one that is closest to the camera. The result is that only the closest object is visible, but the light calculations were completed for the other 9 objects as well. You can optimize this by sorting all the obects by how far they are from the camera. The fragments however are only discarded by depth testing after the fragment shader has ran. Which means that the fragment shader still runs for all the objects.

Deferred shading solves this problem by deferring the light calculations to another, single draw call.
It defines two phases (and therefor two shaders):
1. Geometry pass
2. Light pass

## Geometry pass
Every object is goes through the geometry pass, just like in forward rendering. But instead of doing the light calculations, it stores the fragment data that is needed for those calculations (position, normal, diffuse color, specular volume etc..). Where do we store these attributes?

With forward rendering we have a target framebuffer with a color and a depth texture attached. The depth texture stores the fragment's depth value for depth testing, and the color texture stores the actual RGB color that is later displayed on the screen.
For a draw call, we can only have one target framebuffer, but we can attach more than one color texture to that framebuffer.
We can create separate textures for position, normal, diffuse, specular data, attach them to a framebuffer, and write to these textures from the fragment shader. We have to attach a depth texture as well, because we still need the depth testing.
These textures together are referred to as the **G-Buffer**.

After all the objects went through the geometry pass, we have all the data in separate textures needed to render the scene with all the visible objects, and do the light calculations.

## Light pass
The light pass shader contains all the complex light calculations from the forward pipeline's fragment shader.
The only difference is that it receives the input data differently, it reads them from the g-buffer.

With this approach, light calculations are only done for not-discarded, visible fragments, but in the cost of more GPU memory. We need to store those textures somewhere, and the required memory depends on how many textures maps we use, with how many channels, and what format. 
Nork currently uses 
* diffuse: RGB16F = 6 byte
* normal: RGB16F = 6 byte
* specular: RG16F = 4 byte
